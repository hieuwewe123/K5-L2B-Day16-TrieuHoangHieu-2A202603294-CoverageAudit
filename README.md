# Day 16 · Đề D · Tìm lỗ hổng độ phủ do ảnh gần trùng

**Nhóm:** `2A202603271` · **Track:** D · **Trạng thái:** completed

- Notebook chạy lại được (Colab): [`day16_D_coverage_audit.ipynb`](day16_D_coverage_audit.ipynb). Mở trên Colab: *File → Open notebook → GitHub* rồi dán link repo, hoặc dùng bản trong Drive của nhóm.
- Bài nộp: [`submission.json`](submission.json), [`data_manifest.csv`](data_manifest.csv), [`evidence/quota.csv`](evidence/quota.csv), [`evidence/observations.csv`](evidence/observations.csv), [`evidence/pairs.csv`](evidence/pairs.csv)
- Minh chứng bổ sung: [`evidence/coverage_before_after.csv`](evidence/coverage_before_after.csv), [`evidence/ablation_thresholds.csv`](evidence/ablation_thresholds.csv), [`evidence/sample_metadata.csv`](evidence/sample_metadata.csv)

## Tóm tắt kết quả

| | Trước gộp (đếm ảnh) | Sau gộp (đếm cảnh đã xác minh) |
|---|---|---|
| Tổng | **103 ảnh** | **7 cảnh** (7 chuyến KITTI) |
| Ô đạt chỉ tiêu (≥ 2) | 4/8 (cả 4 ô ban ngày) | **2/8** (`city_day`, `residential_day`) |
| Thiếu | 8 lượt cảnh-ô (chỉ các ô đêm) | **10 lượt cảnh-ô** |

| Ô (`road_type_time`) | Chỉ tiêu | Số ảnh | Cụm pHash | Cụm CLIP | Cảnh xác minh | Thiếu |
|---|---|---|---|---|---|---|
| city_day | 2 | 35 | 30 | 6 | 3 | 0 |
| residential_day | 2 | 19 | 15 | **1** | 2 | 0 |
| road_day | 2 | **30** | 26 | 1 | **1** | **1** |
| campus_day | 2 | **19** | **1** | 1 | **1** | **1** |
| city_night | 2 | 0 | 0 | 0 | 0 | 2 |
| residential_night | 2 | 0 | 0 | 0 | 0 | 2 |
| road_night | 2 | 0 | 0 | 0 | 0 | 2 |
| campus_night | 2 | 0 | 0 | 0 | 0 | 2 |

Nguồn: [`evidence/coverage_before_after.csv`](evidence/coverage_before_after.csv). Kết luận chính:
- `road_day` có 30 ảnh và `campus_day` có 19 ảnh, nên báo cáo đếm theo ảnh coi là "đủ", nhưng thực tế mỗi ô chỉ có **1 chuyến**. Cả 4 ô ban đêm hoàn toàn trống.
- Không phương pháp gộp tự động nào cho đúng số cảnh. pHash **đếm thừa** khi xe chạy (road có 26 cụm cho 1 chuyến), nhưng cho đúng 1 cụm ở campus vì xe đứng yên (0.01 m/s). CLIP **đếm thiếu** ở residential: 2 chuyến khác nhau bị gộp thành 1 cụm. Nếu dùng số cụm CLIP thay cho số cảnh, ô `residential_day` sẽ bị báo nhầm là thiếu.

## Vấn đề và nghiên cứu

**Phạm vi.** Đội thu thập báo "đã đủ ảnh" cho mọi loại đường. Nhóm kiểm tra lại bằng cách gộp các khung hình gần trùng và đếm theo **cảnh** (= một chuyến/phiên thu), trên 2 trục độ phủ: **loại đường** (`city`, `residential`, `road`, `campus`) × **thời điểm** (`day`, `night`), với chỉ tiêu ≥ 2 cảnh độc lập cho mỗi ô.

**Giả thuyết (chốt trước khi đo).**
1. Đếm theo ảnh sẽ báo đủ ở mọi ô ban ngày; đếm theo cảnh sẽ lộ ra các ô thiếu.
2. pHash chỉ gộp được các khung gần như đứng yên; CLIP gộp mạnh hơn nhưng có thể gộp nhầm các chuyến khác nhau, nên **số cụm không phải số cảnh** và chỉ dùng làm ước lượng.

**Tài liệu đã đọc.**
- KITTI raw data và bài báo dữ liệu IJRR: Geiger et al., *Vision meets Robotics: The KITTI Dataset*, IJRR 2013 [R13]. Dữ liệu ghi ở 10 Hz, nên các khung liên tiếp gần trùng; có ID chuyến, timestamp và GPS/IMU (oxts).
- OpenAI CLIP [R06]: Radford et al., 2021, *Learning Transferable Visual Models From Natural Language Supervision*. Embedding ảnh dùng cho tìm ảnh tương tự.
- ImageHash (pHash dựa trên DCT, Zauner 2010, *Implementation and Benchmarking of Perceptual Image Hash Functions*): khoảng cách Hamming giữa 2 hash 64-bit.
- FiftyOne Similarity Search [R10]: quy trình embedding → láng giềng gần → kiểm bằng mắt.
- Slide Day 16, trang 57: đếm `scene_id.nunique()` theo ô và giữ cả các ô trống.

**Vì sao chọn phương pháp này.** pHash rẻ, không cần GPU và có ngưỡng dễ giải thích. CLIP bắt được các khung cùng đoạn đường dù xe đang chạy. Cả hai được so với **ID chuyến (metadata)**, là căn cứ xác minh cảnh. Đề bài gợi ý đúng 3 nhóm tín hiệu này (pHash, embedding, ID chuyến).

## Dữ liệu và quyền sử dụng

- **Nguồn:** KITTI raw, bản *synced+rectified*, camera màu trái `image_02`, gồm 7 chuyến:

| Chuyến (`group_id`) | Loại đường (danh mục KITTI) | Số khung gốc | Số ảnh lấy (1 khung/giây) |
|---|---|---|---|
| 2011_09_26_drive_0001 | city | 108 | 11 |
| 2011_09_26_drive_0002 | city | 77 | 8 |
| 2011_09_26_drive_0005 | city | 154 | 16 |
| 2011_09_26_drive_0020 | residential | 86 | 9 |
| 2011_09_26_drive_0079 | residential | 100 | 10 |
| 2011_09_26_drive_0015 | road | 297 | 30 |
| 2011_09_28_drive_0016 | campus | 186 | 19 |

- **Lý do chọn:** mỗi chuyến là một chuỗi khung 10 Hz liên tiếp, đúng bài toán "nhiều khung từ cùng chuyến xe". Có sẵn ID chuyến, loại đường, timestamp và tốc độ (oxts) để xác minh. Ảnh chỉ được tải đúng các PNG cần dùng qua HTTP range (`remotezip`), không tải LiDAR.
- **Cách chia:** không có train/test. Toàn bộ 103 ảnh có `role=pool`; hai cách đếm được so trên cùng tập ảnh và cùng 8 ô.
- **Giới hạn dữ liệu:** KITTI chỉ có ban ngày, trời quang, ở Karlsruhe (timestamp 2011-09-26 và 2011-09-28, giờ ban ngày). Vì vậy không đo được trục thời tiết, và các ô đêm chắc chắn trống.
- **Quyền:** KITTI © KIT & Toyota Technological Institute, giấy phép **CC BY-NC-SA 3.0** (https://www.cvlibs.net/datasets/kitti/). Mục đích sử dụng là lab học tập phi thương mại, nên `rights_status=allowed`. Ảnh gốc PNG **không được commit** (`data/` nằm trong `.gitignore`); manifest ghi SHA-256 để tải lại đúng file. Hình minh họa thu nhỏ trong notebook được chia sẻ phi thương mại, có ghi công, đúng điều kiện của giấy phép (`share_allowed=yes`). Trang KITTI yêu cầu đăng ký tài khoản trước khi tải, nên các thành viên cần đăng ký để tuân thủ điều khoản.
- **Mô hình:** `openai/clip-vit-base-patch32` (giấy phép MIT), chỉ dùng để suy luận, không fine-tune.

## Cài đặt và chạy lại

1. Mở `day16_D_coverage_audit.ipynb` trên Colab (CPU là đủ), chọn *Runtime → Run all*. Toàn bộ mất khoảng 3–5 phút, chủ yếu để tải 103 ảnh (~80 MB) và CLIP (~600 MB).
2. Local: `python -m venv .venv`, sau đó `pip install numpy pandas pillow matplotlib scikit-learn imagehash remotezip torch transformers`, rồi chạy notebook.
3. Ô cuối cùng ghi bài nộp vào `day16_D/` và đóng gói `day16_D_submission.zip`.

- **Phiên bản đã chạy trên Colab:** Python 3.13.18, torch 2.14.1+cpu, transformers 5.22.1, scikit-learn 1.6.1, imagehash 4.3.2, pandas 2.2.3.
- **Cấu hình chốt trước khi đo:** `STRIDE=10` (1 khung/giây), `PHASH_MAX_HAMMING=10`, `CLIP_MIN_COS=0.90`, gộp theo single-linkage (thành phần liên thông), `QUOTA_TARGET=2`, `SEED=16` (pipeline tất định, seed chỉ dùng cho PCA).
- **Bước demo chạy lại:** chạy ô *8. quét ngưỡng* (vài giây, không cần tải lại) hoặc ô *6. Ma trận trước/sau*.

## Đối chứng và kết quả

- **Đối chứng (baseline):** đếm ảnh trước khi gộp, coi mỗi ảnh là một mẫu.
- **Đề xuất:** gộp ảnh gần trùng bằng pHash và CLIP, sau đó đếm **cảnh đã xác minh** (= `drive_id`, đối chiếu đường dẫn nguồn + timestamp + xem ảnh).
- **Điều kiện so sánh:** cùng 103 ảnh, cùng 8 ô, cùng chỉ tiêu.
- **Đơn vị đếm:** cảnh (chuyến) trong mỗi ô. Một cảnh trong KITTI chỉ thuộc đúng một ô, nên tổng thiếu = tổng theo ô.

**Kết quả độ phủ** (xem bảng ở đầu trang): trước gộp có 4/8 ô đạt, sau gộp chỉ còn 2/8. Tổng thiếu là 10 lượt cảnh-ô trên tổng chỉ tiêu 16.

**Gộp ảnh so với cảnh xác minh**, tính theo cặp ảnh trên toàn bộ C(103,2) = 5 253 cặp, trong đó 890 cặp cùng chuyến:

| Phương pháp | Số cụm | Precision (cặp cùng cụm là cùng chuyến) | Recall (cặp cùng chuyến bị gộp) |
|---|---|---|---|
| Mỗi ảnh = 1 cảnh (baseline) | 103 | – (0 cặp gộp) | 0/890 = 0.000 |
| pHash, Hamming ≤ 10 | 72 | 186/186 = 1.000 | 186/890 = 0.209 |
| CLIP, cos ≥ 0.90 | **8** | **808/1005 = 0.804** | 808/890 = 0.908 |
| Theo `drive_id` (xác minh) | 7 | 890/890 | 890/890 |

**Kiểm cặp bằng mắt** ([`evidence/pairs.csv`](evidence/pairs.csv), 114 cặp; quy tắc ở notebook mục 7):

| Loại cặp | Số cặp | `grouped=true` | `near_duplicate=true` |
|---|---|---|---|
| Liền kề cùng chuyến (cách 1 s) | 96 | 91 | 96 |
| Khác chuyến, bị nối trực tiếp (cos ≥ 0.90 hoặc Hamming ≤ 10) | 13 | 13 | 0 |
| 5 cặp khác chuyến giống nhất nhưng chưa nối trực tiếp | 5 | 5 (gộp qua chuỗi) | 0 |

Tổng cộng có **18 cặp gộp sai** (`grouped=true, near_duplicate=false`) và **5 cặp bỏ sót**.

**Thử thách bổ sung: quét ngưỡng** ([`evidence/ablation_thresholds.csv`](evidence/ablation_thresholds.csv)):

| pHash (Hamming ≤) | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 20 |
|---|---|---|---|---|---|---|---|---|
| Số cụm | 84 | 82 | 79 | 72 | 61 | 41 | 33 | 12 |
| Precision | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0.809 | 0.680 | 0.193 |
| Recall | 0.174 | 0.196 | 0.199 | 0.209 | 0.245 | 0.428 | 0.639 | 0.852 |

| CLIP (cos ≥) | 0.80 | 0.85 | 0.88 | 0.90 | 0.92 | 0.94 | 0.96 |
|---|---|---|---|---|---|---|---|
| Số cụm | 1 | 1 | 3 | 8 | 14 | 23 | 40 |
| Precision | 0.169 | 0.169 | 0.458 | 0.804 | 0.989 | 1.000 | 1.000 |
| Recall | 1.000 | 1.000 | 1.000 | 0.908 | 0.872 | 0.806 | 0.580 |

Không có ngưỡng nào cho ra *đúng 7 cụm* với precision bằng 1, nên số cụm không thể thay cho số cảnh. Bảng quét chỉ dùng để phân tích độ nhạy. Ngưỡng báo cáo vẫn giữ đúng như đã chốt trước khi đo.

## Phân tích lỗi và bước tiếp theo

- **Ca gộp sai (CLIP):** `kitti-040` (drive_0020, f50) và `kitti-044` (drive_0079, f0) có cos = 0.924. Cả hai đều là đường khu dân cư với hàng cây, xe đỗ bên phải, nhưng là **hai con phố khác nhau** (nhà, xe và thời điểm khác nhau). CLIP mã hóa *ngữ nghĩa cảnh* ("phố dân cư có cây") chứ không phải *vị trí*. Thêm vào đó, gộp single-linkage nối chuỗi A~B~C, nên các cặp có cos < 0.90 vẫn rơi vào cùng cụm (5 cặp `cross_hard`). Kết quả là CLIP cho 8 cụm, *trông giống* 7 cảnh, nhưng các cụm trộn nhiều chuyến khác nhau.
- **Ca gộp đúng (pHash):** `kitti-091`/`kitti-092` (drive_0016 campus, f70 và f80, tốc độ 0.01 m/s) có Hamming = 0. Xe đứng yên nên ảnh gần như y hệt.
- **Ca bỏ sót (CLIP):** 5 cặp liền kề cùng chuyến không được gộp, đều thuộc drive_0005 (city). Ví dụ `kitti-024`/`kitti-025` (f50→f60, cos = 0.865): xe rẽ ở giao lộ nên góc nhìn đổi hẳn. `kitti-029`/`kitti-030` (f100→f110, cos = 0.869): xe tải chiếm một phần lớn khung hình. Ngưỡng cố định không tính đến việc xe rẽ hay bị che khuất. pHash bỏ sót tới 79% số cặp cùng chuyến.
- **Giới hạn của chính cách xác minh:** `drive_0001` kết thúc lúc 13:02:36 và `drive_0002` bắt đầu lúc 13:02:44 (cách nhau 8 s), nên rất có thể là **cùng một hành trình** bị KITTI cắt thành hai đoạn. Nếu gộp hai đoạn này, `city_day` còn 2 cảnh, vẫn đạt chỉ tiêu nhưng không còn dư. Việc kiểm tra bằng GPS (oxts lat/lon) là bước tiếp theo.
- **Giới hạn chung:** "cảnh = chuyến" có thể đếm thiếu nếu một chuyến dài đi qua nhiều kiểu đường, hoặc đếm thừa nếu hai chuyến quay lại cùng một con phố (KITTI có GPS để kiểm tra điều này, nhóm chưa làm). Nhãn loại đường lấy theo danh mục KITTI cho cả chuyến, không gán theo từng khung.
- **Kế hoạch thu bù** (10 chuyến):

| Ô | Thiếu | Đề xuất |
|---|---|---|
| road_day | 1 | +1 chuyến đường liên tỉnh ban ngày, khác tuyến với drive_0015 |
| campus_day | 1 | +1 chuyến khuôn viên ban ngày, khác ngày hoặc khác tuyến |
| city_night | 2 | 2 chuyến đêm nội đô (đèn đường, đèn pha ngược chiều) |
| residential_night | 2 | 2 chuyến đêm khu dân cư (thiếu sáng, có người đi bộ) |
| road_night | 2 | 2 chuyến đêm đường liên tỉnh |
| campus_night | 2 | 2 chuyến đêm khuôn viên |

  Quy tắc thu: gán `scene_id` = ID chuyến ngay khi thu, và lấy 1 khung/giây. Báo cáo độ phủ theo cảnh, không theo ảnh. Bước tiếp theo: thêm trục thời tiết (cần nguồn khác như BDD100K, có nhãn `weather`/`timeofday`), dùng GPS để tách đoạn trong một chuyến, và thử DINOv3 hoặc average-linkage thay cho single-linkage.

## Demo và đóng góp

| Thành viên | Phần việc |
|---|---|
| Thành viên 1 *(điền tên)* | Chọn dữ liệu KITTI, kiểm giấy phép, manifest, định nghĩa ô và chỉ tiêu, xác minh cảnh bằng timestamp và ảnh |
| Thành viên 2 *(điền tên)* | Code pHash/CLIP, kiểm cặp bằng mắt, ma trận trước/sau, quét ngưỡng, notebook Colab |

**Bước demo:** chạy lại ô *6. Ma trận trước/sau* và ô *8. Quét ngưỡng*, sau đó giải thích ca gộp sai `kitti-040`/`kitti-044` (ảnh ở notebook mục 7c).

Công cụ: notebook được viết với sự hỗ trợ của coding agent (Claude Code). Cả nhóm đã đọc lại và giải thích được từng bước.

---
*Dữ liệu: KITTI Vision Benchmark Suite, © Geiger, Lenz, Stiller, Urtasun (KIT & TTI-C), CC BY-NC-SA 3.0. Ảnh gốc PNG không được phân phối lại trong repo này; hình minh họa trong notebook được dùng phi thương mại và có ghi công.*
