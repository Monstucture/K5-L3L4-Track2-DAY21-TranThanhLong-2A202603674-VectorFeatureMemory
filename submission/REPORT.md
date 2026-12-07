# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: _Trần Thanh Long_ · MSSV: _2A202603674_ · Mã học viên (`--team`): _2A202603674_

Máy đo: CPU _Intel Ultra 9 275HX_, số lõi _24_, RAM _32_, hệ điều hành _Windows_, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): _compose.yaml_

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng, TLS & API Gateway (khứ hồi) | 15 | Chi phí truyền tin từ POS/Acquirer qua mạng thẻ, giải mã TLS và định tuyến |
| Kiểm tra thẻ, số dư & hạn mức (Core Banking) | 20 | Truy vấn giao dịch OLTP để xác thực trạng thái thẻ, số dư khả dụng và hạn mức ngày. |
| Bộ luật gian lận (Rule Engine & velocity) | 15 | Đánh giá các luật cứng (blacklist, giới hạn tần suất, vị trí địa lý bất thường). |
| Tra vector | ≤ 25 (p99) | Tìm k giao dịch tương tự gần nhất trong bộ nhớ vector để tạo đặc trưng cho mô hình rủi ro. |
| Chấm điểm ML & ra quyết định (Scoring) | 15 | Tổng hợp đặc trưng với kết quả truy hồi vector, chạy suy luận mô hình gian lận và quyết định duyệt/từ chối. |
| Ghi nhận audit/telemetry & dự phòng | 10 | Đẩy sự kiện bất đồng bộ, tuần tự hóa phản hồi và giữ biên an toàn cho hệ thống. |

Vì sao SLO đặt trên p99 chứ không phải trung bình: giá trị trung bình (mean) thì mình ko thấy trễ dài (tail latency) — 99% giao dịch nhanh có thể kéo mean xuống rất thấp trong khi 1% giao dịch chậm nhất (ở mức 2 000 TPS tương đương ~20 giao dịch/giây) bị timeout hoặc từ chối oan, làm giảm tỷ lệ phê duyệt và trải nghiệm khách hàng. Hơn nữa, luồng phê duyệt đi qua nhiều dịch vụ nối tiếp nhau nên xác suất một giao dịch dính đuôi trễ ở ít nhất một bước bị thổi phồng (hiệu ứng tail-at-scale), do đó từng thành phần phải được kiểm soát bằng p99.

**A2.** 
- p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng 2, `index=none`): `p50_ms = 8,02 ms` và `p99_ms = 15,211 ms`. Có cần ANN ở quy mô này không, và từ quy mô nào thì bắt buộc: ở quy mô ~70 000 dòng và tải đơn luồng (`conc=1`), exact search có `p99 = 15,211 ms < 25 ms` nên **chưa cần** dùng ANN để đạt SLO độ trễ. 
- Nếu, do exact search quét tuần tự toàn bảng ($O(N)$), nếu ngoại suy tuyến tính theo số dòng thì `p99` sẽ chạm ngưỡng 25 ms tại quy mô $N \approx 70.000 \times \frac{25}{15,211} \approx 115.000$ dòng. Vì vậy, từ quy mô **trên ~115 000–120 000 dòng** thì ANN trở nên **bắt buộc** để giữ `p99 ≤ 25 ms`.

**A3.** Trong `results/ramp.csv` (dòng 2–8, `pg-hnsw`, `ef_search=40`) và `results/ramp.png`: QPS tăng gần tuyến tính từ `612,0` (`conc=1`, `p99=3,09 ms`, `server_cores=0,66`) lên `1 444,3` (`conc=2`, `p99=2,51 ms`, `server_cores=1,35`) và đạt **đầu gối (knee) tại `conc=4–8`** với QPS bão hòa ở `2 059,7` (`conc=4`, `p99=4,16 ms`, `server_cores=1,92`) và lớn nhất `2 091,9` (`conc=8`, `p99=10,04 ms`, `server_cores=1,97`, chạm trần ~2 lõi CPU của container). Từ `conc=16` trở đi, QPS không tăng thêm (giảm nhẹ tại `conc=16`, `1 960,0` tại `conc=32` và `1 897,1` tại `conc=64`) trong khi hàng đợi tăng nhanh làm `p99` **vượt ngân sách 25 ms giữa `conc=16` (`22,92 ms`) và `conc=32` (`48,93 ms`)**, lên tới `140,82 ms` ở `conc=64` (dòng 8).

Kiểm `L=X*R` so với `conc`: `littles_L` khớp rất sát với `conc` trên toàn bộ dải đo, xác nhận hệ thống đạt trạng thái ổn định (steady state) và số đo nhất quán với định luật Little.

Số replica cho 2 000 TPS giờ cao điểm, kèm cách tính: mặc dù 1 container đạt đỉnh ở `conc=8` (`p99=10,04 ms`) và ở `conc=16` (`p99=22,92 ms` sát ngưỡng 25 ms), CPU lúc này đã bão hòa `~98,5%` (`1,97/2` lõi) nên không còn biên dự phòng cho burst tải hoặc tải ghi đồng thời. Giữ mức tải mục tiêu an toàn ~70% năng lực tại đầu gối (`2 059,7 QPS` ở `conc=4`, dòng 4) cho năng lực mỗi replica khoảng $2.060 \times 0,7 \approx 1.440\text{ QPS}$ (tương đương vùng hoạt động `conc=2`, `1 444,3 QPS`, `p99=2,51 ms`, `server_cores=1,35`). Do đó cần tối thiểu $\lceil 2.000 / 1.440 \rceil = \mathbf{2\text{ replica}}$ để đáp ứng 2 000 TPS có biên dự phòng p99, và khuyến nghị **3 replica (N+1)** trong production để vẫn gánh đủ 2 000 TPS dưới SLO khi 1 replica gặp sự cố hoặc bảo trì.

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (`results/sweep.csv`, `conc=8`, kèm `results/pareto.png`):

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | mặc định (`m=16, ef_construction=64`) | 45,3 | 371,1 | 839,4 | `ef_search=20` (dòng 4) | 0,9043 | 1 369,8 |
| `pg-halfvec` | mặc định (`halfvec`, `m=16, ef_construction=64`) | 68,6 | 185,6 | 891,8 | `ef_search=20` (dòng 24) | 0,9044 | 1 511,0 |
| `pg-vchordrq` | mặc định (IVF + RaBitQ) | 12,1 | 394,4 | 878,7 | `probes=10` (dòng 14) | 0,9078 | 838,6 |
| `qd-int8` | mặc định (HNSW + scalar int8) | 9,1 | 755,0 | 848,9 | `ef=64` (dòng 20)* | 0,9523 | 1 532,0 |
| `qd-binary` | mặc định (HNSW + binary) | 9,1 | 635,0 | 692,1 | không đạt (tối đa `ef=256`, dòng 33) | 0,6530 | 1 409,0 |

VectorChord so với HNSW (thời gian build và cái giá phải trả): `pg-vchordrq` build mất `12,1 s` (`results/sweep.csv`, dòng 11–17) so với `pg-hnsw` mất `45,3 s` (dòng 2–10), tức **nhanh hơn ~3,74×**. Đổi lại, tại điểm rẻ nhất đạt `recall ≥ 0,90`, `pg-vchordrq` (`probes=10`, dòng 14, `recall=0,9078`) chỉ đạt **`838,6 QPS`** và `p99 = 34,42 ms` (vượt ngân sách 25 ms), thấp hơn **~38,8%** về QPS so với `pg-hnsw` (`ef_search=20`, dòng 4, `recall=0,9043`, `1 369,8 QPS`, `p99 = 13,51 ms`), đồng thời dung lượng đĩa (`394,4 MB` vs `371,1 MB`) và RAM (`878,7 MB` vs `839,4 MB`) đều cao hơn nhẹ.

`halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: `pg-halfvec` dùng `185,6 MB` (`results/sweep.csv`, dòng 23–28) so với `371,1 MB` của `pg-hnsw` float32 (dòng 2–10), **giảm đúng ~50,0%** dung lượng index (2 byte/chiều thay vì 4 byte/chiều). Ở cùng `ef_search=20` và cùng mức `recall ≈ 0,904`, `pg-halfvec` đạt **`1 511,0 QPS`** (dòng 24, `p99=12,99 ms`) so với `1 369,8 QPS` của `pg-hnsw` (dòng 4, `p99=13,51 ms`), tăng **+10,3%** (tương tự ở `ef_search=40`: `1 147,1 QPS` dòng 25 so với `962,0–999,1 QPS` dòng 5, 9, 10). QPS tăng vì mỗi vector gọn một nửa giúp chứa được gấp đôi số vector trong CPU cache (L1/L2/L3) và `shared_buffers`, giảm áp lực băng thông bộ nhớ và cache miss khi duyệt đồ thị HNSW (đổi lại thời gian build tăng từ `45,3 s` lên `68,6 s`).

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: `pg-hnsw`, `ef_search=40`, `conc=8`, warm-cache tại `results/sweep.csv`, dòng 5, 9, 10): QPS **`999,1` / `962,0` / `965,5`** (trung bình `975,5 QPS`, chênh lệch cực đại `37,1 QPS` tức **~3,8%** hay ±1,9%; `p99` rất ổn định `17,99–18,15 ms`), recall **`0,9525` / `0,9525` / `0,9525`** (dao động `0` vì cùng một đồ thị đã build và cùng tập truy vấn) Khác biệt tối thiểu đáng tin giữa hai cấu hình: với nhiễu đo lặp lại warm-cache ~4%, chỉ nên coi chênh lệch QPS giữa hai cấu hình là **đáng tin khi ≥ 10–15%** (tối thiểu 2–3× biên độ dao động).

**B3.** Bảng PaySim (`results/fraud.csv`, dòng 2–16):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| `none` (dòng 2) | `exact` | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 15,211 |
| `hnsw` (`m=16, ef_c=64`, dòng 3) | `hnsw.ef_search=5` | 0,4899 | 0,5006 | 0,8915 | 0,9675 | 4,933 |
| `hnsw` (`m=16, ef_c=64`, dòng 4) | `hnsw.ef_search=10` | 0,9763 | 1,0000 | 0,8849 | 0,9784 | 4,908 |
| `hnsw` (`m=16, ef_c=64`, dòng 5) | `hnsw.ef_search=20` | 0,9810 | 1,0000 | 0,8853 | 0,9786 | 5,484 |
| `hnsw` (`m=16, ef_c=64`, dòng 6) | `hnsw.ef_search=40` | 0,9843 | 1,0000 | 0,8856 | 0,9787 | 5,044 |
| `hnsw` (`m=16, ef_c=64`, dòng 7) | `hnsw.ef_search=100` | 0,9875 | 1,0000 | 0,8891 | 0,9794 | 5,430 |
| `hnsw` (`m=4, ef_c=16`, dòng 8) | `hnsw.ef_search=5` | 0,4647 | 0,5006 | 0,8886 | 0,9661 | 7,789 |
| `hnsw` (`m=4, ef_c=16`, dòng 9) | `hnsw.ef_search=10` | 0,8812 | 1,0000 | 0,8805 | 0,9767 | 4,382 |
| `hnsw` (`m=4, ef_c=16`, dòng 10) | `hnsw.ef_search=20` | 0,8928 | 1,0000 | 0,8798 | 0,9765 | 4,250 |
| `hnsw` (`m=4, ef_c=16`, dòng 11) | `hnsw.ef_search=40` | 0,9040 | 1,0000 | 0,8822 | 0,9768 | 8,445 |
| `ivfflat` (`lists=265`, dòng 12) | `ivfflat.probes=1` | 0,8784 | 0,9993 | 0,8939 | 0,9781 | 4,024 |
| `ivfflat` (`lists=265`, dòng 13) | `ivfflat.probes=2` | 0,9795 | 0,9999 | 0,8924 | 0,9790 | 8,191 |
| `ivfflat` (`lists=265`, dòng 14) | `ivfflat.probes=4` | 0,9986 | 1,0000 | 0,8915 | 0,9796 | 5,053 |
| `ivfflat` (`lists=265`, dòng 15) | `ivfflat.probes=8` | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 8,508 |
| `ivfflat` (`lists=265`, dòng 16) | `ivfflat.probes=32` | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 20,124 |

- **B3a.** Cấu hình có `fill < 1`: rõ nhất là `hnsw.ef_search=5` trên cả `m=16` (`fill = 0,5006`, dòng 3) và `m=4` (`fill = 0,5006`, dòng 8) vì danh sách ứng viên tìm kiếm `ef_search = 5` nhỏ hơn `k = 10`, nên index chỉ trả về tối đa 5 dòng thay vì 10; 
- Ngoài ra `ivfflat.probes=1` (`fill = 0,9993`, dòng 12) và `probes=2` (`fill = 0,9999`, dòng 13) cũng thiếu nhẹ khi các danh sách đảo được quét chứa ít hơn `k` phần tử. Lỗi này **không phát sinh exception** (Postgres trả về ít dòng hơn `LIMIT k` một cách âm thầm). Trong production cần phát hiện bằng metric theo dõi tỷ lệ lấp đầy **`fill_rate = returned_rows / k`** (hoặc tỷ lệ truy vấn bị thiếu dòng `underfill_rate = count(returned_rows < k) / total_queries`), cảnh báo ngay khi `fill_rate < 0,99`.
- **B3b.** So với `exact` (`recall=1,0`, `catch@1%=0,8915`, dòng 2): ở **(i) `hnsw m=16, ef_search=5`** (dòng 3), `recall` giảm mạnh hơn một nửa (`1,0 → 0,4899`, giảm 0,5101) nhưng **`catch@1%` vẫn giữ nguyên `0,8915`** (chỉ `AUC` giảm `0,9796 → 0,9675`). Ngược lại, ở **(ii) `hnsw m=4`** (`ef_search=10..40`, dòng 9–11), `recall` cao hơn nhiều (`0,8812–0,9040`) nhưng **`catch@1%` lại giảm xuống `0,8798–0,8822`** (mất ~0,93–1,17 điểm %). Cơ chế: với (i), đồ thị `m=16` vẫn kết nối tốt nên 5 hàng xóm trả về chính là **top 5 hàng xóm gần nhất thật sự** — trong PaySim các ca gian lận tụ cụm dày nên chỉ 5 hàng xóm sát nhất đã đủ quyết định ngưỡng top 1% FPR; còn với (ii), bậc đồ thị `m=4` quá thưa khiến tìm kiếm dễ mắc kẹt ở cực trị cục bộ và bỏ sót chính các hàng xóm gần nhất dù trả về đủ 10 dòng, làm nhiễu điểm rủi ro.
- * **Kết luận cho hội đồng:** nên đặt SLO trên **cả `recall@k` (kèm `fill`) lẫn `catch@1%`** — `catch@1%` đo trực tiếp hiệu quả chống gian lận nhưng có độ trễ nhãn và che giấu lỗi kỹ thuật (`fill=0,5006`), còn `recall@k` và `fill` giám sát được tức thời để chặn sớm suy thoái index.
- **B3c.** Ở quy mô PaySim (~70 000 dòng), dù `exact` (`p99 = 15,211 ms`, dòng 2) đã nằm dưới ngân sách 25 ms, ANN vẫn giúp giảm `p99` xuống còn `~4,9–5,5 ms` (`hnsw m=16`, dòng 4–7) hoặc `~5,05 ms` (`ivfflat probes=4`, dòng 14, vẫn giữ nguyên `catch@1%=0,8915` và `AUC=0,9796`), tức nhanh hơn ~3× và tiết kiệm mạnh CPU cho tải đồng thời. Ở quy mô **100 triệu giao dịch** (lớn hơn ~1 400×), exact search quét tuyến tính $O(N)$ sẽ có độ trễ hàng chục giây (ngoại suy CPU đơn luồng đã $> 21\text{ s}$, chưa kể I/O đĩa vì không vừa RAM), hoàn toàn phá vỡ SLO 100 ms; chỉ ANN với độ phức tạp dưới tuyến tính ($O(\log N)$ hoặc IVF) kết hợp lượng tử hóa mới khả thi.
- **B3d.** Trong PaySim, tỷ lệ gian lận và phân bố hành vi gian lận tăng/dịch chuyển mạnh từ tuần đầu sang các tuần sau (concept drift). Nếu bộ nhớ vector chỉ giữ hồ sơ gian lận cũ ("già" đi) mà không nạp kịp các ca gian lận mới xác nhận, giao dịch gian lận theo kịch bản mới sẽ không tìm thấy hàng xóm gian lận tương ứng trong top-k, khiến `catch@1%` tụt dốc dù `recall@k` của index vẫn cao. Điều này liên hệ trực tiếp với luật độ tươi ở Phần D (**`insert_lag_p99_s ≤ 2 s`**): ca gian lận mới xác nhận phải được lập chỉ mục và truy vấn được gần như tức thời để chặn đứng các giao dịch ăn theo trong cùng đợt tấn công.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, dòng 2–22, `k=10`, `ef_search=40`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (~10%, `0,0978`, dòng 2) | `post-filter` | 0,389 | 0,3737 | 10,222 | 0 | `HNSW index scan` |
| 1 (~10%, `0,0978`, dòng 3) | `iterative-strict` | 1,000 | 0,9330 | 5,827 | 0 | `HNSW index scan` |
| 1 (~10%, `0,0978`, dòng 4) | `iterative-relaxed` | 1,000 | 0,9380 | 5,310 | 0 | `HNSW index scan` |
| 1 (~10%, `0,0978`, dòng 5) | `exact-btree` | 1,000 | 1,0000 | 46,382 | 0 | `btree bitmap + sort` |
| 1 (~10%, `0,0978`, dòng 6) | `rls` | 0,389 | 0,3737 | 4,430 | 0 | `HNSW index scan` |
| 1 (~10%, `0,0978`, dòng 7) | `rls-iterative` | 1,000 | 0,9330 | 5,580 | 0 | `HNSW index scan` |
| 1 (~10%, `0,0978`, dòng 8) | `qdrant` | 1,000 | 0,9933 | 3,776 | 0 | `qdrant filtered HNSW (17 605 điểm, ngưỡng ~2 560)` |
| 18 (~1%, `0,0104`, dòng 9) | `post-filter` | 0,044 | 0,0437 | 1,376 | 0 | `HNSW index scan` |
| 18 (~1%, `0,0104`, dòng 10) | `iterative-strict` | 1,000 | 0,9267 | 7,264 | 0 | `HNSW index scan` |
| 18 (~1%, `0,0104`, dòng 11) | `iterative-relaxed` | 1,000 | 0,9597 | 5,680 | 0 | `HNSW index scan` |
| 18 (~1%, `0,0104`, dòng 12) | `exact-btree` | 1,000 | 1,0000 | 2,410 | 0 | `btree bitmap + sort` |
| 18 (~1%, `0,0104`, dòng 13) | `rls` | 0,044 | 0,0437 | 2,866 | 0 | `HNSW index scan` |
| 18 (~1%, `0,0104`, dòng 14) | `rls-iterative` | 1,000 | 0,9267 | 8,155 | 0 | `HNSW index scan` |
| 18 (~1%, `0,0104`, dòng 15) | `qdrant` | 1,000 | 1,0000 | 2,639 | 0 | `qdrant payload-index scan (exact, 1 864 điểm)` |
| 95 (~0,2%, `0,002`, dòng 16) | `post-filter` | 1,000 | 1,0000 | 1,241 | 0 | `btree bitmap + sort` |
| 95 (~0,2%, `0,002`, dòng 17) | `iterative-strict` | 1,000 | 1,0000 | 1,187 | 0 | `btree bitmap + sort` |
| 95 (~0,2%, `0,002`, dòng 18) | `iterative-relaxed` | 1,000 | 1,0000 | 1,242 | 0 | `btree bitmap + sort` |
| 95 (~0,2%, `0,002`, dòng 19) | `exact-btree` | 1,000 | 1,0000 | 1,094 | 0 | `btree bitmap + sort` |
| 95 (~0,2%, `0,002`, dòng 20) | `rls` | 1,000 | 1,0000 | 4,127 | 0 | `btree bitmap + sort` |
| 95 (~0,2%, `0,002`, dòng 21) | `rls-iterative` | 1,000 | 1,0000 | 3,568 | 0 | `btree bitmap + sort` |
| 95 (~0,2%, `0,002`, dòng 22) | `qdrant` | 1,000 | 1,0000 | 2,060 | 0 | `qdrant payload-index scan (exact, 358 điểm)` |

- **C1.** Fill kỳ vọng tính theo $\frac{\text{ef\_search} \times \text{share}}{k}$ (`ef_search=40`, `k=10`) khớp rất sát với số đo của `post-filter` và `rls`:
  - Chi nhánh 1 (`share = 0,0978`): kỳ vọng `0,391` vs số đo **`0,389`** (`recall = 0,3737`, dòng 2 và 6).
  - Chi nhánh 18 (`share = 0,0104`): kỳ vọng `0,042` vs số đo **`0,044`** (`recall = 0,0437`, dòng 9 và 13).
  - Chi nhánh 95 (`share = 0,002`): nếu đi qua HNSW chỉ còn `0,008`, nhưng thực tế đạt `1,0` (dòng 16, 20) vì Postgres tự bỏ HNSW để dùng B-tree.
  - **Giao dịch viên ở chi nhánh 1% thấy gì:** trung bình chỉ nhận được **~0,44/10 kết quả** (hầu hết màn hình trống trơn dù chi nhánh có 1 864 giao dịch), làm mất tín hiệu phát hiện gian lận.
  - **Vì sao kiểm thử "0 dòng lạ" chưa đủ:** `post-filter` (dòng 9) và `rls` (dòng 13) đều có `foreign_rows = 0` và không báo lỗi dù hệ thống đang thiếu kết quả nặng (`fill = 0,044`). Kiểm thử phải kiểm tra đồng thời `foreign_rows = 0`, `fill = 1,0` và `recall ≥ 0,90`.
- **C2.** Ở chi nhánh nhỏ nhất (95, `0,2%`, 358 dòng), Postgres chọn **`btree bitmap + sort`** cho mọi chế độ (dòng 16–21): lấy hết 358 dòng của chi nhánh rồi tính khoảng cách chính xác, nên đạt `fill = 1,0`, `recall = 1,0` với `p99 = 1,094–4,127 ms`. Ngược lại, ở chi nhánh 10% (17 605 dòng), `exact-btree` tốn **`p99 = 46,382 ms`** (dòng 5) — gần gấp đôi ngân sách 25 ms (trong khi chi nhánh 1% chỉ tốn `2,410 ms`, dòng 12). **Luật chọn đường:** chi nhánh nhỏ (**≤ ~2 500–3 000 dòng**) dùng **exact-btree** (`recall = 1,0`, `p99 ~1–3 ms`); chi nhánh lớn hơn dùng **HNSW + iterative scan** (`p99 ≈ 5,3–8,2 ms`, `recall ≈ 0,93–0,96`).
- **C3.** So với `iterative-strict`, `iterative-relaxed` nhanh hơn và cho recall cao hơn ở cả chi nhánh 10% (`5,310 ms`, `recall = 0,9380` vs `5,827 ms`, `0,9330`, dòng 3–4) lẫn chi nhánh 1% (`5,680 ms`, `recall = 0,9597` vs `7,264 ms`, `0,9267`, dòng 10–11). Lý do là bản `relaxed` nới lỏng thứ tự khi mở rộng tìm kiếm, đổi lại câu SQL phải dùng `MATERIALIZED` CTE để **sắp xếp lại khoảng cách ở bước ngoài**. Nếu quên bước sắp xếp lại này, top-k trả về có thể bị sai thứ tự gần-xa, làm lệch điểm rủi ro.
- **C4.** Kết quả `leak` (`results/leak-20261207-174402.json`, cả 8 phép thử đều `pass: true`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| `analyst + SET LOCAL branch` | 1 864 | 0 | An toàn: chỉ thấy đúng dữ liệu chi nhánh 18. |
| `analyst, quên đặt branch` | 0 | 0 | An toàn (fail-closed): thiếu ngữ cảnh thì trả về 0 dòng. |
| `pool: request trước SET (session), request sau quên` | 17 605 | 17 605 | Lộ chéo chi nhánh do connection pool giữ lại biến session cũ. |
| `view của superuser (security_invoker=false)` | 180 000 | 178 136 | Lộ toàn ngân hàng vì view chạy bằng quyền chủ sở hữu (superuser). |
| `view security_invoker=true` | 1 864 | 0 | Đã sửa: view chạy bằng quyền người gọi (`analyst`). |
| `hàm SECURITY DEFINER (top-k)` | 10 | 8 | Lộ chéo trong top-k vì hàm chạy bằng quyền chủ sở hữu. |
| `hàm SECURITY INVOKER (top-k)` | 2 | 0 | Đã sửa: hàm chạy bằng quyền người gọi. |
| `role BYPASSRLS (etl_job)` | 180 000 | 178 136 | Dành riêng cho ETL, phải kiểm soát chặt và ghi audit. |

  Cách sửa và kiểm thử CI cho 4 đường lách (`docs/GUIDE.md` mục 2.4):
  1. **Connection pool giữ biến session:** *Sửa:* luôn dùng `SET LOCAL app.branch_id = ...` trong transaction và reset kết nối (`DISCARD ALL`) khi trả về pool. *CI test:* trên cùng 1 kết nối, chạy transaction 1 có `branch_id=1`, sang transaction 2 không đặt `branch_id` và kiểm tra `count(*) = 0`.
  2. **View mặc định (`security_invoker=false`):** *Sửa:* tạo view kèm `WITH (security_invoker = true)`. *CI test:* kiểm tra `pg_class` mọi view trên bảng có RLS đều bật `security_invoker=true`, và truy vấn bằng `analyst` (`branch_id=18`) phải có `0` dòng chi nhánh khác.
  3. **Hàm `SECURITY DEFINER`:** *Sửa:* dùng `SECURITY INVOKER`; nếu bắt buộc dùng `DEFINER` phải lọc theo `app.branch_id`. *CI test:* quét `pg_proc` chặn hàm `prosecdef = true` ngoài danh sách cho phép, và gọi hàm bằng `analyst` kiểm tra `foreign_rows = 0`.
  4. **Role `BYPASSRLS` / `SUPERUSER`:** *Sửa:* ứng dụng chỉ dùng role `analyst` (`NOBYPASSRLS`, `NOSUPERUSER`), tách riêng role ETL. *CI test:* truy vấn `pg_roles` kiểm tra danh sách role có `rolbypassrls` hoặc `rolsuper` chỉ khớp đúng danh sách ETL đã duyệt.
- **C5.** Ở chi nhánh 1 (`17 605` điểm > ngưỡng `~2 560`), Qdrant dùng **`filtered HNSW` (xấp xỉ)** (`recall = 0,9933`, `p99 = 3,776 ms`, dòng 8); ở chi nhánh 18 (`1 864` điểm, dòng 15) và 95 (`358` điểm, dòng 22), Qdrant tự chuyển sang **`payload-index scan` (exact)** (`recall = 1,0`, `p99 = 2,060–2,639 ms`) — giống hệt luật chọn đường theo kích thước ở C2.
  **Cách ép filter cho Qdrant & cái giá:** Vì Qdrant không có RLS, cần đặt một **API Gateway/Proxy** đứng trước Qdrant (chặn kết nối trực tiếp từ app), đọc `branch_id` từ JWT đã ký và tự chèn filter `branch_id` ở server (thiếu claim thì từ chối). *Cái giá:* mất lớp bảo vệ tại DB (lỗi ở proxy có thể làm lộ toàn bộ dữ liệu), thêm 1 bước mạng và công sức vận hành.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`, dòng 2) và `results/race-2A202603674-pg-halfvec-20261207-210418.json`: `pg-halfvec` (`ef_search=40`, `opt=""`) đạt **`2 129,8 QPS`**, `p99_ms = 20,97 ms` (≤ 25 ms), `recall = 0,9558` (≥ 0,90), `ghost_hits = 0`, `errors = 0`, `slo_met = True`.

`insert_lag_p99_s`: `0,221 s` · `erasure_lag_p99_s`: `0,182 s` · `write_ratio`: `0,996`

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. **Gọn hơn để chạy nhanh hơn (Phần B1):** `pg-halfvec` giảm một nửa dung lượng index so với `pg-hnsw` (`185,6 MB` vs `371,1 MB` ở `results/sweep.csv`, dòng 24 vs dòng 4), giúp index nằm gọn trong RAM để đạt QPS cao hơn (`1 147,1` vs `962,0–999,1 QPS` ở `ef_search=40`, dòng 25 vs dòng 5, 9, 10) và tránh được lỗi từng gặp trên `qd-int8` (`errors=8` ở `ef=128`, dòng 21).
2. **Giữ khoảng an toàn cho recall (Phần B2):** Vì kết quả đo có dao động tự nhiên giữa các lần chạy (~3,8% QPS ở Phần B2), chọn `ef_search=40` (`recall = 0,9558`) thay vì `ef_search=20` (`recall = 0,9044`, dòng 24) để tránh sát mép ngưỡng `0,90` khi chấm trên máy khác.
3. **Đủ nhanh ở 16 client giờ cao điểm (Phần A1 & A3):** Ở `conc=16` (sau đầu gối `conc=4–8` tại Phần A3), `pg-hnsw` chạm `p99 = 22,92 ms` (`results/ramp.csv`, dòng 6), còn `pg-halfvec` dù chạy kèm ghi/xóa vẫn giữ được `p99 = 20,97 ms` (dưới trần `25 ms` của Phần A1) với `2 129,8 QPS`.
4. **Cập nhật mới kịp và xóa sạch (Phần B3d):** Để nhận diện kịp các kiểu gian lận mới như đã nêu ở Phần B3d, hệ thống ghi kịp `99,6%` yêu cầu (`insert_lag_p99_s = 0,221 s` < `2 s`) và xóa sạch dữ liệu cũ (`ghost_hits = 0`, `erasure_lag_p99_s = 0,182 s`).
5. **Dùng luôn bảo mật chi nhánh sẵn có (Phần C2–C4):** Vì chạy ngay trong Postgres, `pg-halfvec` dùng lại được cơ chế **`RLS + iterative_scan`** đã kiểm chứng ở Phần C (`foreign_rows = 0`, `fill = 1,0`, `p99 = 5,58–8,16 ms` ở `results/branch.csv`, dòng 7, 14 và đạt cả 8 bài test trong `results/leak-20261207-174402.json`).

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn: **pgvector (`pg-halfvec`) trong Postgres sẵn có** (`submission/race-config.json`: `engine=pg-halfvec`, `opt=""`, `set="ef_search=40"`).

1. **Số đo chính:** Cấu hình chọn đạt **`p99 = 20,97 ms`** (≤ 25 ms) và **`2 129,8 QPS`** khi đua (`recall = 0,9558`, `ghost_hits = 0`, `results/leaderboard.csv` dòng 2). Tại ngưỡng `recall ≥ 0,90`, đạt **`1 511,0 QPS`** (`ef_search=20`, `results/sweep.csv` dòng 24). Trên PaySim (`hnsw ef_search=40`), **`catch@1% = 0,8856`** (`results/fraud.csv` dòng 10). Tại chi nhánh 1%, `rls-iterative` đạt **`fill = 1,000`** (`p99 = 8,155 ms`, `results/branch.csv` dòng 14).
2. **Cô lập chi nhánh:** Dùng **RLS** của Postgres (`SET LOCAL app.branch_id` + `iterative_scan`). Đã vượt qua cả **8 bài test rò rỉ** trong `results/leak-20261207-174402.json` (`pass: true`). 
3. **Dữ liệu nhạy cảm & quyền xoá:**
   - **Pháp lý:** Theo **NĐ 356/2025** (Điều 4 khoản 1 điểm k, khoản 2), lịch sử giao dịch là **dữ liệu nhạy cảm** cần phân quyền chặt. Theo **Luật 91/2025/QH15** (Điều 4 khoản 1 điểm d; Điều 14 khoản 1, 3, 5) và **NĐ 356** (Điều 5 khoản 4), phải phản hồi yêu cầu xoá trong 02 ngày làm việc và hoàn tất trong **20 ngày** bằng biện pháp an toàn.
   - **Thực thi:** Hệ thống xoá theo `customer_id` qua bảng lineage với **`erasure_lag_p99_s = 0,182 s`** (`ghost_hits = 0`) — nút thắt nằm ở **quy trình duyệt**, không phải kỹ thuật. Khi `DELETE`, Postgres ẩn ngay dòng bị xoá khỏi truy vấn, nhưng dữ liệu chỉ mất khỏi đĩa sau **`VACUUM`**; cần kết hợp **mã hoá đĩa + huỷ khoá bản sao lưu** để chặn khôi phục trái phép (Luật 91 Điều 14 khoản 3).
   - **Ngoại lệ giữ hồ sơ:** Nếu giữ lại để phòng, chống tội phạm/rửa tiền (**Luật 91 Điều 14 khoản 2 & Điều 19 khoản 1 điểm b**), phải thông báo khách hàng (Điều 14 khoản 5) và **tách vector khỏi bộ nhớ online** sang kho lưu trữ cách ly hoặc khử nhận dạng (Điều 2 khoản 1).
4. **Vận hành theo TT 09/2020/TT-NHNN**
   - **Cấp độ & mã hoá:** Hệ thống phê duyệt thẻ chạy 24/7 nên tối thiểu ở **cấp độ 3** (Điều 5 khoản 4 điểm c), hoặc **cấp độ 4** nếu từ 10 triệu khách hàng (khoản 5 điểm b). Vector xếp vào **thông tin cá nhân và bí mật** (Điều 4 khoản 3–4), bắt buộc **mã hoá khi lưu/truyền** và có chống thất thoát DLP (Điều 8 khoản 3–4).
   - **Vận hành & phân quyền:** Sao lưu tự động mỗi 24h, cất ngoài site và diễn tập hàng năm (Điều 22; dự phòng thay thế trong 4h theo Điều 49–52); lưu log tập trung **3 tháng online + 1 năm sao lưu** và cấm admin tự sửa log (Điều 26); tách tài khoản app (`analyst`) khỏi tài khoản ETL và gắn trách nhiệm cá nhân (Điều 28, 30).
   - **So với Qdrant:** Dùng thêm Qdrant sẽ phải làm lại toàn bộ hồ sơ tuân thủ trên cho một hệ thống mới và tự xây proxy ép filter `branch_id`; chọn **pgvector** tận dụng luôn hạ tầng Postgres sẵn có.
5. **Rollback:** Theo **TT 09 Điều 41**, có thể đổi nhanh tham số `ef_search` ở tầng ứng dụng trong **vài giây**, hoặc giữ song song index cũ để hoán đổi lại trong **< 1 phút** mà không gián đoạn giao dịch.
6. **Giới hạn bằng chứng:** (i) PaySim là dữ liệu mô phỏng; (ii) Cohere 100K chỉ là proxy độ khó; (iii) đo **closed-loop** thường đánh giá thấp đuôi trễ `p99` so với tải thực tế; (iv) 100K vector (~191 MB) nằm gọn trong RAM, nhẹ hơn nhiều so với quy mô thật.

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: Công cụ đã dùng: **Antigravity (Gemini)** hỗ trợ thiết lập môi trường Python 3.12, chẩn đoán lỗi kết nối `localhost` IPv6 trên Windows (`PGHOSTADDR=127.0.0.1`), giải thích lỗi `faiss-ivfpq` trên Windows, hướng dẫn quy trình các mốc CP1–CP5 và kiểm tra đối chiếu cấu trúc báo cáo. Toàn bộ lệnh đo (`fraud`, `ramp`, `sweep`, `plot`, `branch`, `leak`, `churn`, `race`), các con số trong `results/` và nội dung phân tích/quyết định trong `REPORT.md` đều do tôi tự chạy, tự đối chiếu từng dòng CSV/JSON và tự kiểm tra lại. AI cũng giúp rà soát lỗi trong báo cáo với tổng hợp thông tin để dối chiếu
