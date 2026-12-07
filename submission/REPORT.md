# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: _Trần Thanh Long_ · MSSV: _2A202603674_ · Mã học viên (`--team`): _T121_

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

Bảng Phần C (`results/branch.csv`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: _(điền)_
- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh: _(điền)_
- **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài: _(điền)_
- **C4.** Kết quả `leak` (`results/leak-*.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4: _(điền)_
- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó: _(điền)_

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: _(điền)_

`insert_lag_p99_s`: _(điền)_ · `erasure_lag_p99_s`: _(điền)_ · `write_ratio`: _(điền)_

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. _(điền)_
2. _(điền)_
3. _(điền)_
4. _(điền)_
5. _(điền)_

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): _(điền)_

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%): _(điền)_
2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại): _(điền)_
3. **Dữ liệu nhạy cảm và quyền xoá** (dẫn đúng điều, khoản; cơ chế xoá theo `customer_id`; `erasure_lag_p99_s` so với thời hạn; VACUUM và optimizer; khi nào được giữ lại hồ sơ và vector nằm ở đâu): _(điền)_
4. **Vận hành theo TT 09/2020** (cấp độ hệ thống, loại thông tin và mã hoá khi lưu, sao lưu và khôi phục, log, tài khoản dịch vụ; thêm một hệ thống thì phải làm thêm gì): _(điền)_
5. **Rollback** (cách quay lại và thời gian): _(điền)_
6. **Giới hạn của bằng chứng**: _(điền)_

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: _(điền)_
