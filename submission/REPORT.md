# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: _Trần Thanh Long_ · MSSV: _2A202603674_ · Mã học viên (`--team`): _T121_

Máy đo: CPU _Intel Ultra 9 275HX_, số lõi _24_, RAM _32_, hệ điều hành _Windows_, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): _compose.yaml_

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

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

**A3.** Trong `results/ramp.csv` (dòng 2–8, `pg-hnsw`, `ef_search=40`) và `results/ramp.png`: QPS tăng gần tuyến tính từ `612,0` (`conc=1`, `p99=3,09 ms`, `server_cores=0,66`) lên `1 444,3` (`conc=2`, `p99=2,51 ms`, `server_cores=1,35`) và đạt **đầu gối (knee) tại `conc=4–8`** với QPS bão hòa ở `2 059,7` (`conc=4`, `p99=4,16 ms`, `server_cores=1,92`) và lớn nhất `2 091,9` (`conc=8`, `p99=10,04 ms`, `server_cores=1,97`, dòng 5 — chạm trần ~2 lõi CPU của container). Từ `conc=16` trở đi, QPS không tăng thêm (giảm nhẹ tại `conc=16`, `1 960,0` tại `conc=32` và `1 897,1` tại `conc=64`) trong khi hàng đợi tăng nhanh làm `p99` **vượt ngân sách 25 ms giữa `conc=16` (`22,92 ms`) và `conc=32` (`48,93 ms`)**, lên tới `140,82 ms` ở `conc=64` (dòng 8).

Kiểm `L=X*R` so với `conc`: `littles_L` khớp rất sát với `conc` trên toàn bộ dải đo, xác nhận hệ thống đạt trạng thái ổn định (steady state) và số đo nhất quán với định luật Little.

Số replica cho 2 000 TPS giờ cao điểm, kèm cách tính: mặc dù 1 container đạt đỉnh ở `conc=8` (`p99=10,04 ms`) và ở `conc=16` (`p99=22,92 ms`, dòng 6 sát ngưỡng 25 ms), CPU lúc này đã bão hòa `~98,5%` (`1,97/2` lõi) nên không còn biên dự phòng cho burst tải hoặc tải ghi đồng thời. Giữ mức tải mục tiêu an toàn ~70% năng lực tại đầu gối (`2 059,7 QPS` ở `conc=4`, dòng 4) cho năng lực mỗi replica khoảng $2.060 \times 0,7 \approx 1.440\text{ QPS}$ (tương đương vùng hoạt động `conc=2`, `1 444,3 QPS`, `p99=2,51 ms`, `server_cores=1,35`, dòng 3). Do đó cần tối thiểu $\lceil 2.000 / 1.440 \rceil = \mathbf{2\text{ replica}}$ để đáp ứng 2 000 TPS có biên dự phòng p99, và khuyến nghị **3 replica (N+1)** trong production để vẫn gánh đủ 2 000 TPS dưới SLO khi 1 replica gặp sự cố hoặc bảo trì.

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

VectorChord so với HNSW (thời gian build và cái giá phải trả): _(điền)_. `halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: _(điền)_

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: _(điền)_): QPS _(điền)_, recall _(điền)_. Khác biệt tối thiểu đáng tin giữa hai cấu hình: _(điền)_

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện: _(điền)_
- **B3b.** Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế: _(điền)_
- **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: _(điền)_
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: _(điền)_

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
