# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyen Ngoc Bach · MSSV: 202604108 · Mã học viên (`--team`): 2A202604108

Máy đo: CPU 11th Gen Intel(R) Core(TM) i7-11800H @ 2.30GHz, số lõi 4, RAM 11 GB, hệ điều hành Ubuntu 24.04 (WSL2), compose dùng: `compose.small.yaml`.

Quy ước: số đo trong báo cáo được dẫn tới dòng tương ứng trong `results/`; các con số ở A1 là ngân sách thiết kế (không phải số đo). `pareto.png` và `ramp.png` được nộp kèm trong `results/`.

## Phần A: ngân sách SLO

**A1.** Tôi chia ngân sách end-to-end 100 ms như sau:

| Bước trong luồng phê duyệt | Ngân sách (ms) | Lý do |
|---|---:|---|
| Mạng vào, gateway, xác thực | 15 | Chừa thời gian truyền, TLS và kiểm tra request. |
| Đọc đặc trưng và luật nghiệp vụ | 15 | Lấy dữ liệu nóng và chạy các luật chặn nhanh. |
| Chấm mô hình gian lận | 15 | Suy luận mô hình phải nằm trên đường đồng bộ. |
| Tra vector | ≤ 25 (p99) | Đây là bước thử nghiệm của lab; giới hạn đuôi để cả luồng còn dư ngân sách. |
| Ghi quyết định/audit và trả kết quả | 15 | Bảo đảm quyết định có dấu vết trước khi phản hồi. |
| Dự phòng dao động giữa dịch vụ | 15 | Hấp thụ jitter, GC và tranh chấp tài nguyên. |

Tổng là 100 ms. SLO đặt trên p99 vì trung bình có thể che một đuôi chậm; trong luồng phê duyệt, 1% giao dịch chậm vẫn trực tiếp làm khách hàng chờ hoặc timeout. p99 cũng là tiêu chí thật mà `race` dùng: tối đa 25 ms (`results/race-2A202604108-pg-vchordrq-20261207-103700.json:184`).

**A2.** Exact search trên PaySim có p50 = **11,975 ms** và p99 = **20,602 ms** (`results/fraud.csv:2`), nên ở khoảng 70 nghìn dòng của bài lab chưa cần ANN để đạt riêng ngân sách 25 ms. Nếu giả sử thời gian exact tăng tuyến tính theo số dòng, ngưỡng chạm ngân sách là khoảng `70.000 × 25 / 20,602 ≈ 85.000` dòng; từ quy mô đó ANN bắt đầu cần thiết trên máy này. Đây chỉ là ngoại suy thô: ở 100 triệu dòng, cùng phép tính cho khoảng 29,4 giây, chưa kể dữ liệu không còn nằm gọn trong cache.

**A3.** Đầu gối nằm **giữa 8 và 16 client**: ở 8 client đạt 1.434,6 QPS, p99 14,65 ms; lên 16 client QPS giảm còn 1.190,8 trong khi p99 tăng lên 33,96 ms (`results/ramp.csv:5-6`). Little khớp: tại 8 client, `X × R = 1.434,6 × 5,58/1000 = 8,00`, gần `conc=8` và đúng cột `littles_L=8,01` (`results/ramp.csv:5`); các dòng 16, 32, 64 cũng lần lượt cho 16,02; 32,07; 64,31 (`results/ramp.csv:6-8`). Để phục vụ 2.000 TPS mà vẫn dùng điểm đo có p99 ≤ 25 ms, cần `ceil(2.000/1.434,6) = 2` replica như máy này; mỗi replica chịu khoảng 1.000 TPS, dưới điểm đầu gối. Con số này chưa gồm headroom khi hỏng một replica.

## Phần B: index và đánh đổi

**B1.** Điểm được chọn là giá trị `--set` rẻ nhất trong sweep có recall ≥ 0,90:

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | mặc định (`build` rỗng) | 68,4 | 371,1 | 940,6 | `ef_search=20` | 0,9062 | 2.169,5 |
| `pg-vchordrq` | mặc định (`build` rỗng) | 12,8 | 394,4 | 957,1 | `probes=10` | 0,9027 | 1.113,4 |
| `qd-int8` | mặc định (`build` rỗng) | 14,1 | 755,0 | 827,2 | `ef=32` | 0,9049 | 2.582,1 |

Nguồn lần lượt: `results/sweep.csv:3`, `results/sweep.csv:11`, `results/sweep.csv:16`; đường Pareto ở `results/pareto.png`. VectorChord build nhanh hơn HNSW `68,4/12,8 = 5,34` lần, nhưng tại điểm recall vừa vượt 0,90, QPS thấp hơn 1.113,4 so với 2.169,5, p99 cao hơn 20,69 so với 9,79 ms, và index lớn hơn 394,4 so với 371,1 MB (`results/sweep.csv:3,11`).

`halfvec` có index 185,6 MB (`results/leaderboard.csv:3`), giảm khoảng **50,0%** so với HNSW float32 371,1 MB (`results/sweep.csv:3`). Vector nhỏ hơn làm giảm băng thông bộ nhớ và tăng số vector vừa cache, nên QPS có thể tăng; tuy nhiên sweep không có dòng `pg-halfvec`, vì vậy báo cáo không khẳng định mức tăng QPS từ một phép đo B1 tương đương.

**B2.** Ba lần cùng cấu hình `qd-int8`, `ef=32` cho QPS **2.582,1; 2.046,4; 2.193,6**, còn recall đều **0,9049** (`results/sweep.csv:16,20-21`). Biên độ QPS là 535,7 QPS, tương đương 26,2% so với giá trị thấp nhất. Vì vậy, với dữ liệu hiện có, chênh lệch giữa hai cấu hình chỉ đáng tin khi lớn hơn khoảng **536 QPS (xấp xỉ 26%)**, hoặc phải chạy lặp thêm và so phân phối; chênh lệch nhỏ hơn có thể chỉ là run-to-run spread.

**B3.** Các dòng đại diện cần cho so sánh PaySim:

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none | exact | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 20,602 |
| HNSW m=16 | `ef_search=5` | 0,4760 | 0,5005 | 0,8588 | 0,9610 | 0,628 |
| HNSW m=16 | `ef_search=10` | 0,9452 | 1,0000 | 0,8681 | 0,9746 | 0,637 |
| HNSW m=16 | `ef_search=40` | 0,9559 | 1,0000 | 0,8778 | 0,9774 | 0,710 |
| HNSW m=4 | `ef_search=10` | 0,8672 | 1,0000 | 0,8542 | 0,9745 | 0,580 |
| HNSW m=4 | `ef_search=40` | 0,8942 | 1,0000 | 0,8714 | 0,9772 | 0,725 |
| IVFFlat, lists=265 | `probes=1` | 0,8781 | 1,0000 | 0,8891 | 0,9786 | 0,707 |
| IVFFlat, lists=265 | `probes=2` | 0,9778 | 1,0000 | 0,8895 | 0,9792 | 0,866 |

Nguồn: `results/fraud.csv:2-4,6,9,11-13`.

- **B3a.** HNSW m=16, `ef_search=5` có `fill=0,5005` (`results/fraud.csv:3`): search effort chỉ cho tối đa khoảng 5 ứng viên trong khi `k=10`, nên truy vấn trả ít hơn k. Đây không phải exception. Production phải theo dõi phân phối `returned_rows/k` (fill), đặc biệt p1/min và tỷ lệ request có `fill<1`, thay vì chỉ theo dõi error rate.
- **B3b.** So với exact, m=16/`ef=5` làm recall giảm 52,40 điểm phần trăm nhưng catch@1% chỉ giảm 3,27 điểm (`results/fraud.csv:2-3`). Với m=4/`ef=40`, recall giảm 10,58 điểm và catch giảm 2,01 điểm so với exact (`results/fraud.csv:2,11`); nếu giữ cùng `ef=40`, giảm m từ 16 xuống 4 làm recall giảm 6,17 điểm nhưng catch chỉ giảm 0,64 điểm (`results/fraud.csv:6,11`). Recall coi mọi hàng xóm exact như nhau, còn catch phụ thuộc việc các hàng xóm gian lận quyết định score có còn được giữ lại; vì vậy giảm recall không chuyển một-một thành giảm metric nghiệp vụ.
- **B3c.** Exact đã đạt p99 20,602 ms, dưới 25 ms (`results/fraud.csv:2`), nên ở tập này ANN chủ yếu mua headroom và throughput; ví dụ IVFFlat `probes=2` cho p99 0,866 ms với catch 0,8895 (`results/fraud.csv:13`). Ở 100 triệu giao dịch, ngoại suy tuyến tính của exact khoảng 29,4 giây nên ANN trở thành bắt buộc, nhưng phải chốt cấu hình bằng catch/AUC chứ không chỉ recall.
- **B3d.** `results/` không có phép đo tách theo tuần, nên chưa thể định lượng độ trôi. Nếu tỷ lệ/kiểu gian lận đổi theo tuần, bộ nhớ hàng xóm già đi có thể làm catch giảm dù recall so với chính tập cũ vẫn cao. Do đó cần metric catch theo cửa sổ thời gian và luật độ tươi; race đặt `insert_lag_p99_s ≤ 2,0` giây (`results/race-2A202604108-pg-vchordrq-20261207-103700.json:185`) để dữ liệu mới sớm tham gia tìm kiếm, nhưng luật này không thay thế việc phát hiện drift/retrain.

## Phần C: lọc theo chi nhánh và RLS

**Bảng Phần C.** Cả 21 phép đo đều có `foreign_rows=0`:

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%) | post-filter | 0,392 | 0,3753 | 0,813 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-strict | 1,000 | 0,9490 | 1,254 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-relaxed | 1,000 | 0,9607 | 1,147 | 0 | HNSW index scan |
| 1 (9,78%) | exact-btree | 1,000 | 1,0000 | 10,394 | 0 | btree bitmap + sort |
| 1 (9,78%) | rls | 0,392 | 0,3753 | 1,923 | 0 | HNSW index scan |
| 1 (9,78%) | rls-iterative | 1,000 | 0,9490 | 3,240 | 0 | HNSW index scan |
| 1 (9,78%) | qdrant | 1,000 | 0,9933 | 3,681 | 0 | filtered HNSW (17.605 điểm) |
| 18 (1,04%) | post-filter | 0,047 | 0,0457 | 2,093 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-strict | 1,000 | 0,9307 | 12,391 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-relaxed | 1,000 | 0,9663 | 5,588 | 0 | HNSW index scan |
| 18 (1,04%) | exact-btree | 1,000 | 1,0000 | 2,012 | 0 | btree bitmap + sort |
| 18 (1,04%) | rls | 0,047 | 0,0457 | 1,779 | 0 | HNSW index scan |
| 18 (1,04%) | rls-iterative | 1,000 | 0,9307 | 15,086 | 0 | HNSW index scan |
| 18 (1,04%) | qdrant | 1,000 | 1,0000 | 2,923 | 0 | payload-index exact (1.864 điểm) |
| 95 (0,20%) | post-filter | 1,000 | 1,0000 | 3,215 | 0 | btree bitmap + sort |
| 95 (0,20%) | iterative-strict | 1,000 | 1,0000 | 0,779 | 0 | btree bitmap + sort |
| 95 (0,20%) | iterative-relaxed | 1,000 | 1,0000 | 0,850 | 0 | btree bitmap + sort |
| 95 (0,20%) | exact-btree | 1,000 | 1,0000 | 1,147 | 0 | btree bitmap + sort |
| 95 (0,20%) | rls | 1,000 | 1,0000 | 3,910 | 0 | btree bitmap + sort |
| 95 (0,20%) | rls-iterative | 1,000 | 1,0000 | 1,727 | 0 | btree bitmap + sort |
| 95 (0,20%) | qdrant | 1,000 | 1,0000 | 1,834 | 0 | payload-index exact (358 điểm) |

Nguồn theo đúng thứ tự bảng: `results/branch.csv:2-22`.

- **C1.** Với `ef_search=40`, kỳ vọng số ứng viên đúng chi nhánh là `40×share`: chi nhánh 9,78% cho 3,912 ứng viên, tức fill khoảng 0,3912, gần số đo 0,392 (`results/branch.csv:2`); chi nhánh 1,04% cho 0,416 ứng viên, fill khoảng 0,0416, gần 0,047 (`results/branch.csv:9`). Ở chi nhánh 0,20%, planner đổi sang btree exact nên fill là 1 thay vì kỳ vọng HNSW 0,008 (`results/branch.csv:16`). “0 dòng lạ” chỉ chứng minh tính bí mật; post-filter và RLS vẫn có thể trả thiếu nghiêm trọng, như fill 0,047 và recall 0,0457 (`results/branch.csv:9,13`).
- **C2.** Ở chi nhánh nhỏ nhất, planner chọn `btree bitmap + sort`, vì quét chính xác 358 hàng rẻ và do đó recall=1 (`results/branch.csv:16-22`). Tại chi nhánh khoảng 10%, exact-btree có p99 10,394 ms (`results/branch.csv:5`). Luật đề xuất: chi nhánh rất nhỏ dùng btree + exact; chi nhánh vừa/lớn dùng ANN iterative để đủ k; chỉ dùng post-filter khi `ef_search×share` dư đáng kể so với k và có giám sát fill.
- **C3.** Tại chi nhánh 1,04%, relaxed đạt recall 0,9663, p99 5,588 ms, tốt hơn strict 0,9307 và 12,391 ms trong lần đo này (`results/branch.csv:10-11`); ở chi nhánh 9,78% cũng là 0,9607/1,147 so với 0,9490/1,254 (`results/branch.csv:3-4`). Strict giữ thứ tự khoảng cách; relaxed được phép phát ứng viên lệch thứ tự để quét nhanh hơn. Vì vậy phải materialize rồi `ORDER BY distance` bên ngoài; nếu quên, top-k trả về có thể không được sắp theo khoảng cách và kết quả đầu không còn là hàng xóm gần nhất.
- **C4.** Kết quả tám phép thử:

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + `SET LOCAL branch` | 1.864 | 0 | đường an toàn |
| analyst quên đặt branch | 0 | 0 | fail-closed |
| pool: request sau quên đặt lại context | 17.605 | 17.605 | rò context session trước |
| view của superuser, invoker=false | 180.000 | 178.136 | owner bỏ qua RLS |
| view `security_invoker=true` | 1.864 | 0 | sửa view thành công |
| hàm `SECURITY DEFINER` top-k | 10 | 8 | hàm dùng quyền owner, bị rò |
| hàm `SECURITY INVOKER` top-k | 2 | 0 | dùng quyền caller, không rò |
| role `BYPASSRLS` (`etl_job`) | 180.000 | 178.136 | quyền đặc biệt đúng thiết kế nhưng phải audit |

Nguồn: `results/leak-20261207-093453.json:3-64`. Trường `pass=true` ở các ca rò nghĩa là lab đã phát hiện đúng rò dự kiến, không có nghĩa đường đó an toàn.

  Bốn cách sửa và kiểm thử CI: (1) pool dùng transaction + `SET LOCAL`, reset context khi trả connection; CI tái sử dụng cùng connection cho branch A rồi B và assert không có row A. (2) view dùng `security_invoker=true`, owner không phải superuser/BYPASSRLS; CI query view dưới role từng branch và assert `foreign_rows=0`. (3) hàm dùng `SECURITY INVOKER` hoặc tự kiểm branch bằng role thường; CI gọi top-k dưới analyst và assert mọi `branch_id` đúng context. (4) không cấp `BYPASSRLS` cho role ứng dụng, chỉ allowlist ETL và audit; CI kiểm `pg_roles.rolbypassrls=false` cho toàn bộ application roles và fail nếu xuất hiện role ngoài allowlist.
- **C5.** Qdrant cần payload index trên `branch_id` được tạo trước khi nạp; filter được áp trong lúc duyệt filterable HNSW. Khi số điểm khớp dưới `full_scan_threshold≈2.560`, nó chuyển sang payload-index scan exact: 1.864 và 358 điểm đều recall=1 (`results/branch.csv:15,22`); với 17.605 điểm nó dùng filtered HNSW, recall=0,9933 (`results/branch.csv:8`). Cái giá là tài nguyên cho payload index và phải vận hành, phân quyền, sao lưu, audit thêm một hệ thống riêng.

## Phần D: cuộc đua giờ cao điểm

Không có dòng nào đạt đủ SLO (`slo_met=False` ở `results/leaderboard.csv:2-4`). Cấu hình được chọn để giảng viên replay là dòng `pg-vchordrq`, `probes=10`: **1.279,7 QPS, p99 31,93 ms, recall 0,907, 0 ghost, write_ratio 0,996, RAM 959,8 MB, index 394,4 MB; trượt duy nhất điều kiện p99** (`results/leaderboard.csv:2`; các check ở `results/race-2A202604108-pg-vchordrq-20261207-103700.json:169-186`).

`insert_lag_p99_s`: **0,931 s** · `erasure_lag_p99_s`: **0,938 s** · `write_ratio`: **0,996** (`results/leaderboard.csv:2`).

Năm câu giải thích:

1. Exact PaySim có p99 20,602 ms dưới ngân sách 25 ms, nên ANN chưa bắt buộc ở quy mô PaySim (`results/fraud.csv:2`).
2. Race chạy 16 client, tức sau đầu gối 8–16; ramp đã cho p99 tăng từ 14,65 lên 33,96 ms (`results/ramp.csv:5-6`), phù hợp việc race VChord trượt p99 ở 31,93 ms (`results/leaderboard.csv:2`).
3. `probes=10` là điểm VChord rẻ nhất vượt recall 0,90 trong sweep (0,9027, 1.113,4 QPS), còn race sau churn giữ recall 0,907 và đạt 1.279,7 QPS (`results/sweep.csv:11`; `results/leaderboard.csv:2`).
4. Không thể dùng post-filter đơn thuần cho tenant nhỏ: ở branch 1,04%, fill chỉ 0,047 và recall 0,0457; iterative đưa fill về 1 (`results/branch.csv:9-11`).
5. Qdrant có QPS cao nhất 2.128,2 và p99 20,34 ms nhưng vẫn `slo_met=False` vì `no_errors=false` và `fresh=false`, với insert lag 2,891 s vượt mức 2 s (`results/leaderboard.csv:4`; `results/race-2A202604108-qd-int8-20261207-161648.json:175-192`).

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Lựa chọn: pgvector/VectorChord trong Postgres sẵn có, triển khai canary và chưa phê duyệt production cho đến khi p99 đạt SLO.**

1. **Số đo.** VChord `probes=10` đạt recall 0,9027, 1.113,4 QPS và p99 20,69 ms ở sweep 8 client (`results/sweep.csv:11`), nhưng dưới race 16 client đạt 1.279,7 QPS, recall 0,907 và p99 31,93 ms nên chưa đạt SLO (`results/leaderboard.csv:2`). PaySim chưa đo trực tiếp VChord; số tham khảo cùng họ IVF là IVFFlat `probes=2`, catch@1%=0,8895 (`results/fraud.csv:13`) và không được coi là số của VChord. Với lọc branch khoảng 1%, post-filter chỉ fill 0,047, còn iterative/exact/Qdrant đạt fill 1 (`results/branch.csv:9-15`).
2. **Cô lập chi nhánh.** Dùng RLS fail-closed, `FORCE ROW LEVEL SECURITY`, application role `NOBYPASSRLS`, transaction + `SET LOCAL`, view/hàm `SECURITY INVOKER`, và iterative scan hoặc exact theo kích thước branch. Lab đã bắt được rò pool 17.605 dòng, view owner 178.136 dòng lạ, hàm definer 8/10 dòng lạ và BYPASSRLS 178.136 dòng lạ (`results/leak-20261207-093453.json:19-64`). Rủi ro còn lại là superuser, sai cấu hình role/pool, SQL relaxed quên sort, và RLS an toàn nhưng trả thiếu nếu chỉ post-filter.
3. **Dữ liệu nhạy cảm và quyền xoá.** Vector suy ra từ lịch sử giao dịch được xử lý như dữ liệu nhạy cảm theo NĐ 356/2025 Điều 4 khoản 1 điểm k và khoản 2. Chủ thể có quyền yêu cầu xoá theo Luật 91/2025 Điều 4 khoản 1 điểm d; Điều 14 khoản 1, 3, 5 quy định trường hợp xoá, xoá an toàn/chống khôi phục trái phép và thông báo nếu không xoá được; ngoại lệ Điều 14 khoản 2 dẫn Điều 19 gồm phòng chống tội phạm. NĐ 356 Điều 5 khoản 4 đặt hạn 20 ngày. Hệ thống xoá theo `customer_id` qua lineage; race đo erasure p99 0,938 s và 0 ghost (`results/leaderboard.csv:2`), nên nút thắt so với 20 ngày nằm ở quy trình phê duyệt hơn là lệnh kỹ thuật. `VACUUM` chỉ thu hồi dead tuples theo vòng đời MVCC; lần churn VChord đo maintenance 0,28 s (`results/churn-pg-vchordrq-20261207-095029.json:98`), nhưng backup/replica cũng cần chính sách hết hạn an toàn. Nếu luật chuyên ngành buộc giữ hồ sơ, phải cách ly vector khỏi serving, hạn chế quyền và ghi nhận căn cứ thay vì giả vờ đã xoá.
4. **Vận hành theo TT 09/2020.** Tôi xếp luồng 24/7 này tối thiểu cấp độ 3 theo Điều 5 khoản 4 điểm c; nếu phục vụ từ 10 triệu khách thì cấp 4 theo khoản 5 điểm b. Vector gắn lịch sử giao dịch là thông tin cá nhân theo Điều 4 khoản 3; ngân hàng nên phân loại thêm là thông tin bí mật nội bộ để áp mã hoá/bảo vệ khi lưu theo Điều 8 khoản 3. Thực hiện backup tự động trong 24 giờ, bản sao ngoài site vào ngày làm việc kế tiếp và thử restore hằng năm (Điều 22); log truy cập/cấu hình/lỗi/hiệu năng, tập trung 3 tháng và backup 1 năm, admin không tự xoá log (Điều 26); service account có người chịu trách nhiệm, quyền tối thiểu, admin qua máy trung gian (Điều 28, 30). Giữ trong Postgres tái sử dụng các kiểm soát này; nếu thêm Qdrant phải đưa nó vào cùng phân cấp, IAM, mã hoá, backup/restore, logging, DR và kiểm thử an toàn/thay đổi theo Điều 37, 41, 42.
5. **Rollback.** Giữ query exact/index cũ trong giai đoạn canary và feature flag để chuyển đường đọc lại ngay khi catch giảm; không drop index cũ trước khi hết cửa sổ quan sát. Thời gian đổi route chưa được `results/` đo. Nếu buộc rebuild trên 100K, mốc đã đo là VChord 12,8 s và HNSW 68,4 s (`results/sweep.csv:11,3`), chưa gồm restore dữ liệu hay kiểm tra production.
6. **Giới hạn bằng chứng.** PaySim là dữ liệu mô phỏng; Cohere chỉ là proxy; 100K vector nằm gọn trong RAM; benchmark closed-loop có coordinated omission nên có thể đánh giá thấp đuôi của luồng open-loop thật. Chưa đo drift theo tuần, failover, backup restore, mã hoá, multi-node, và chưa có race nào đạt đủ SLO (`results/leaderboard.csv:2-4`).

## Ghi chú dùng AI

Đã dùng OpenAI Codex để ánh xạ các ô trống sang `results/*.csv`/`*.json`, tính tỷ lệ, soạn bảng và rà các mâu thuẫn (đặc biệt `slo_met=False`). Hỗ trợ viết làm mượt báo cáo
