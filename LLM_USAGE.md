# NHẬT KÝ SỬ DỤNG CÔNG CỤ AI / LLM (LLM_USAGE.md)
## MÔN HỌC: CSC17104 – LẬP TRÌNH CHO KHOA HỌC DỮ LIỆU
**Đề tài:** Phân tích và Dự báo Tỷ lệ Tự tử Toàn cầu (Suicide Rates Overview 1985–2016)  
**Nhóm:** 3 thành viên

---

## 1. CAM KẾT LIÊM CHÍNH HỌC THUẬT (ACADEMIC INTEGRITY)
Nhóm cam kết tuân thủ đúng quy định tại **Mục 6** của đề cương đồ án:
- Chỉ sử dụng các công cụ LLM (ChatGPT, Claude, Gemini, Copilot...) như một **gia sư (tutor)** hỗ trợ: giải thích khái niệm, gỡ lỗi cú pháp thư viện, tối ưu hóa code và gợi ý phương pháp thống kê.
- Tuyệt đối **không sử dụng LLM để viết thay** phần phân tích insight, rút ra kết luận định lượng, hoặc viết phần phản tư cá nhân (*Individual Reflection*).
- Mọi lần trao đổi quan trọng đều được ghi nhận trung thực và minh bạch theo từng thành viên bên dưới.

---

## 2. NHẬT KÝ SỬ DỤNG AI THEO TỪNG THÀNH VIÊN

### 2.1. Thành viên 1: Phan Nguyễn Gia Huy - 24122035
*Phụ trách: Quản trị Git, Mục 3.1 Data Collection, EDA thời gian/không gian, Q1 & Q2, `src/utils.py`*

| STT | Ngày | Công cụ AI | Yêu cầu / Câu hỏi đã gửi (Prompt) | Kết quả nhận được & Cách áp dụng, chỉnh sửa |
| :---: | :---: | :---: | :--- | :--- |
| **01** | 03/11 | Antigravity (Claude / Gemini) | *"Theo yêu cầu của đồ án thì bảng phân chia công việc này đã hoàn chỉnh chưa; lập kế hoạch chi tiết đồ án bám sát file nội dung đồ án?"* | Nhận đánh giá bảng phân công ban đầu, khung kế hoạch 4 giai đoạn (`KE_HOACH_NHOM_SUICIDE_RATES.md`); nhóm chốt danh sách 6 câu hỏi và phân công 3 thành viên. |
| **02** | 05/11 | Antigravity (Claude / Gemini) | *"D1 đến D6 là gì, mỗi câu hỏi có thỏa ít nhất 2 tiêu chí không; thiết kế cấu trúc repo GitHub, thư mục `src/` và cách lưu nhật ký `LLM_USAGE.md` cho 3 người?"* | Hiểu rõ 6 tiêu chí D1–D6 và 6 tiêu chí ML; phát hiện bộ câu hỏi thiếu D1 (bổ sung vào Q5 qua `country_region.csv`), khởi tạo Git repo (`environment.yml`, `.gitignore`, tách `LLM_USAGE.md` thành 3 bảng). |
| **03** | 06/11 | Antigravity (Claude / Gemini) | *"Code EDA là gì; thành viên 2 và 3 sẽ làm gì và viết vào đâu trong notebook `01` để không bị đè code khi làm song song?"* | Nắm được quy trình EDA 12 cột trong `01_collection_exploration.ipynb`, quy ước phân chia nhánh và vùng cell riêng cho từng thành viên trong Giai đoạn 1. |
| **04** | 07/11 | Antigravity (Claude / Gemini) | *"Kiểm tra tính đầy đủ Mục 3.1 (License, Declare existing work), kiểm tra khóa `(country, year, sex, age)` và hoàn thiện EDA không gian–thời gian?"* | Tự kiểm tra 0 dòng trùng khóa chính, phát hiện năm 2016 chỉ còn 16 nước và thiếu nhóm tuổi `5-14`; hoàn thiện Mục 3.1 (`CC BY 4.0`, ghi công Kaggle) và Mục 3.2.2 trên nhánh `feature/eda-huy`. |
| **05** | 09/11 *(chiều)* | Antigravity (Claude / Gemini) | *"Kiểm tra xung đột nhánh của Kiên và Đăng trước khi merge vào `01_collection_exploration.ipynb`, thiết kế `src/utils.py`?"* | Kiểm tra diff 2 nhánh, ghép sạch phần EDA TV2 (`feature/eda-dang`) và TV3, hoàn thiện tóm tắt 3.2 và tự xây dựng `check_row_count`, `calculate_aggregated_rate`, `calculate_asr` trong `src/utils.py`. |
| **06** | 09/11 *(tối)* | Antigravity (Claude / Gemini) | *"Giải thích ý nghĩa cột `population` (dân số cả nước hay từng phân nhóm), sửa lỗi gạch đỏ `display` và nguyên nhân chạy `Run All` bị chậm sau khi merge?"* | Hiểu rõ `population` là dân số riêng của từng phân nhóm `(country, year, sex, age)`, bổ sung `from IPython.display import display` và xử lý lỗi treo/chậm khi chạy toàn bộ notebook `01`. |
| **07** | 14–22/11 | Antigravity (Claude / Gemini) | *"Giải thích bản chất thống kê của Selection Bias, thiết kế Fixed Balanced Cohort (34 nước liên tục) vs Relaxed Cohort (D6) cho Q1 và thuật toán Cluster Bootstrap cho Q2."* | Hiểu sự khác biệt giữa mẫu gộp (`-12.96%`) và `Strict Cohort` 34 nước (`-6.18%`), kiểm chứng ngưỡng 50 nước (`-8.81%`); hoàn thiện `cluster_bootstrap_ci` (`99` cụm × `1,000` lần) trong `src/utils.py`. |
| **08** | 23/11 *(sáng)* | Antigravity (Claude / Gemini) | *"Mục `3.2.5` là báo cáo với giảng viên hay trao đổi nội bộ; có nên xóa notebook riêng trung gian của TV2 trước khi push `main` và chốt nhiệm vụ TV1 Giai đoạn 2?"* | Chỉnh toàn bộ nhãn nội bộ `TV1/TV2/TV3` ở `01` sang văn phong báo cáo chính thức, dọn notebook trung gian và chốt checklist Q1–Q2. |
| **09** | 23/11 *(tối)* | Antigravity (Claude / Gemini) | *"Triển khai hoàn chỉnh code, biểu đồ và nhận xét Q1 (Fixed vs All Available) và Q2 (chênh lệch giới), đồng bộ tên nhánh trước khi tổng hợp?"* | Hoàn thiện 3 biểu đồ Q1, 2 biểu đồ Q2 và đẩy nhánh `feature/analysis-huy` với tên contributor chuẩn. |
| **10** | 25/11 *(chiều)* | Antigravity (Claude / Gemini) | *"Hỗ trợ viết script đối chiếu toàn bộ con số nhận xét Markdown với kết quả chạy code thực tế trong `01_collection_exploration.ipynb` và `02_analysis.ipynb`."* | Phát hiện và tự sửa các sai lệch số liệu (cập nhật HDI thiếu `69.94%`, độ phủ `77–89` nước/năm, `31` nước `≥ 30` năm, xử lý lỗi lệch index gây `NaN` bảng tổng hợp ở `01` và mốc `1990–2015` ở Q1/Q2). |
| **11** | 25/11 *(tối)* | Antigravity (Claude / Gemini) | *"Giải thích Nghịch lý Simpson, cách tính `rate_all / n_all`, công thức `diff_pct` so với năm gốc `1990` và lý do hiệu số Q1 mang dấu âm?"* | Hiểu rõ cách tỷ lệ gộp `SUM(suicides_no)/SUM(population)*100k` tránh Simpson's Paradox và ý nghĩa từng cột so sánh trên bảng chuỗi thời gian Q1. |
| **12** | 26/11 *(sáng)* | Antigravity (Claude / Gemini) | *"Giải thích cơ chế lấy mẫu lại `99` cụm quốc gia × `1,000` lần của Cluster Bootstrap, cách đọc Boxplot Q2, lý giải nghịch lý tuyệt đối vs tương đối và sửa chữ đè Hình 2.1?"* | Nắm vững lý do bootstrap theo cụm quốc gia phải giữ nguyên toàn bộ chuỗi năm của từng nước, sửa `legend`/`xlim` Hình 2.1 và diễn đạt lại nghịch lý `75+` vs `25–34`. |
| **13** | 26/11 *(tối)* | Antigravity (Claude / Gemini) | *"Rà soát nhánh `feature/q3-q4` của TV2, tích hợp riêng Q3–Q4 vào `02_analysis.ipynb` không dính file nháp, chuẩn hóa cấu trúc 4 bước Q1–Q4 và biên tập văn phong học thuật."* | Tích hợp sạch Q3–Q4 + `src/economy_age.py` + `slides.pdf`, đồng bộ cấu trúc 4 bước và loại bỏ văn phong cá nhân ("em") sang giọng văn báo cáo khoa học. |
| **14** | 27/11 | Antigravity (Claude / Gemini) | *"Tìm nguyên nhân `Run All` notebook `01` bị chậm, sửa lỗi hiển thị LaTeX/dtype cột `' gdp_for_year ($) '` và dựng khung chuẩn cho Mục 3.5."* | Sửa kiểu `' gdp_for_year ($) '` (`str -> int64`), thêm `%matplotlib inline`, sửa tương quan GDP (`+0.060`/`+0.188`) và công thức `\times` ở `01`; chạy kiểm chứng 30/30 cell `01` và dựng khung Mục 3.5. |
| **15** | 28/11 | Antigravity (Claude / Gemini) | *"Kiểm tra và ghép nhánh `feat/kien/q5-q6`, chạy kiểm chứng `32/32` cell `02_analysis.ipynb`, đối chiếu Thảo luận Q5–Q6 và hoàn thiện Mục 3.5 (trừ phần của TV2)."* | Ghép sạch Q5–Q6, đồng bộ `**Câu hỏi:**` Q1–Q6, tổng hợp Mục `3.5.1–3.5.3` và `3.5.4a/c` (làm rõ giới hạn chồng lấn năm sinh cột `generation`), bổ sung thông tin TV2 vào `README.md` và ẩn file hướng dẫn cục bộ bằng `.git/info/exclude`. |
| **16** | 29/11 | Antigravity (Claude / Gemini) | *"Cập nhật email TV3 vào `README.md`, đồng bộ lệnh `save_figure` (`300 dpi`) cho Q1–Q2 vào `data/processed/` và rà soát toàn bộ nhật ký làm việc thực tế cho `LLM_USAGE.md`."* | Bổ sung lưu 5 biểu đồ `tv1_q1_*` và `tv1_q2_*`, chạy kiểm chứng lại toàn bộ `32/32` cell `02_analysis.ipynb` không lỗi và cập nhật đầy đủ nhật ký theo đúng lịch sử làm việc thật từ `03/11` đến `29/11`. |

---

### 2.2. Thành viên 2: Phạm Hoàng Hải Đăng - 24122030
*Phụ trách: EDA nhóm cột số & kinh tế, Chuẩn hóa đồ thị `src/visualization.py`, Q3 & Q4, Mục 3.5 & `slides.pdf`*

| STT | Ngày | Công cụ AI | Yêu cầu / Câu hỏi đã gửi (Prompt) | Kết quả nhận được & Cách áp dụng, chỉnh sửa |
| :---: | :---: | :---: | :--- | :--- |
| **01** | *[Điền]* | *[Tên AI]* | *[Ví dụ: Cách xử lý chuỗi có dấu phẩy ở cột GDP sang số nguyên]* | *[Ví dụ: Dùng str.replace(',', '').astype(int), áp dụng vào EDA cột số]* |
| **02** | *[Điền]* | *[Tên AI]* | *[Ví dụ: Công thức tính Tỷ lệ chuẩn hóa tuổi trực tiếp (ASR) theo dân số chuẩn WHO]* | *[Ví dụ: Hiểu công thức toán học, tự lập trình hàm calculate_asr trong src/utils.py]* |
| **03** | *[Điền]* | *[Tên AI]* | *[Ví dụ: Cách thiết lập Seaborn style chuẩn học thuật cho đồ thị]* | *[Ví dụ: Đưa cấu hình font chữ, DPI vào src/visualization.py]* |

---

### 2.3. Thành viên 3: Nguyễn Đỗ Bảo Kiên - 24122039
*Phụ trách: EDA nhân khẩu học & thiếu HDI, Q5, Machine Learning Pipeline Q6, `LLM_USAGE.md` & Mock Defense*

| STT | Ngày | Công cụ AI | Yêu cầu / Câu hỏi đã gửi (Prompt) | Kết quả nhận được & Cách áp dụng, chỉnh sửa |
| :---: | :---: | :---: | :--- | :--- |
| **01** | 08/11 | Claude Code (Claude Opus 5.5) | *"Hãy đọc toàn bộ đề bài, kế hoạch phân công và repo hiện tại của đồ án; tóm tắt yêu cầu và tiến độ, đồng thời kiểm tra sơ bộ trên dữ liệu thật để chỉ ra các điểm chưa nhất quán trước khi tôi bắt đầu phần việc của TV3."*  | AI tóm tắt yêu cầu đề bài, kế hoạch nhóm và tiến độ repo, đồng thời chạy kiểm tra trên dữ liệu thật. Phát hiện: HDI thiếu 69.94% (README và kế hoạch đang ghi ~69.6%); năm 2016 thiếu nhóm tuổi 5-14; `generation` suy ra được từ (`year`, `age`); cell 13–14 của mục 3.2.2 có bảng bị NaN và số liệu nhận xét không khớp output. Em dùng kết quả này để chuẩn bị phần EDA của mình và báo lại cho nhóm khi review chéo. |
| **02** | 08/11 | Claude Code (Claude Opus 5.5) | *"Thực hiện phần EDA của TV3 theo kế hoạch nhóm: (1) kiểm tra nhãn, độ cân bằng của `sex`, `age` và tính đủ 12 phân nhóm mỗi (country, year); (2) kiểm tra `generation` có phải biến dư thừa so với (`year`, `age`); (3) phân tích mức độ và cơ chế thiếu của `HDI for year`; (4) đếm số cặp năm liên tiếp $(t, t+1)$ đủ điều kiện cho Q6. Viết vào mục 3.2.4 của notebook và chạy lại để kiểm chứng số liệu."* | AI viết code và phần nhận xét của mục 3.2.4 (5 phần a–e, 5 biểu đồ), chạy lại toàn bộ notebook trong môi trường conda để kiểm chứng, và đối chiếu mọi con số trong nhận xét với output. Phần này được đưa vào notebook trên nhánh `feature/eda-kien`; các cell của TV1 giữ nguyên. AI soạn kèm file ghi chú giải thích từng bước và câu tự kiểm tra (không đưa vào repo), em dùng để ôn và tự giải thích được code khi vấn đáp. |
| **03** | 08/11 | Claude Code (Claude Opus 5.5) | *"`git push` bị GitHub từ chối với lỗi GH007 do commit chứa email cá nhân đang đặt ở chế độ riêng tư. Giải thích nguyên nhân và đề xuất cách khắc phục mà không làm lộ email."* | AI giải thích nguyên nhân và đưa 2 phương án. Em chọn dùng email noreply của GitHub cho repo này; AI ký lại 2 commit bằng email noreply rồi push nhánh `feature/eda-kien` thành công. |
| **04** | 23/11 | Claude Code (Claude Opus 5.5) | *"Hiện tại việc của tôi đang còn những sprints nào vậy?"* | AI đối chiếu kế hoạch nhóm, `Docs/report01.md` và lịch sử Git, liệt kê các việc giai đoạn 2–3 và 4 của TV3 còn thiếu (Q5, Q6, Individual Reflection, `LLM_USAGE.md`, mock defense). Em dùng danh sách này để sắp thứ tự làm việc. |
| **05** | 23/11 | Claude Code (Claude Opus 5.5) | *"Làm hết tất cả những gì có trong giai đoạn 2-3 của Kiên đi!"* (phần Q5) | AI tải bảng vùng và nhóm thu nhập của World Bank qua API công khai (CC BY 4.0) thành `data/raw/country_region.csv`, rồi viết **toàn bộ code và phần mô tả phương pháp** của Q5 trong `notebooks/02_analysis.ipynb`: ghép bảng và báo 11 tên nước không khớp (D1), ma trận thiếu HDI theo năm (D2), cờ thiếu và Bias% (D3), phân tầng theo tuổi, giới, giai đoạn, khu vực (D4), kiểm định Mann-Whitney U, Kolmogorov-Smirnov và cluster bootstrap 1,000 lần (D5), 4 phép kiểm tra độ vững (D6), cùng 4 biểu đồ. AI chạy lại notebook trong môi trường conda để kiểm chứng số liệu; các cell của TV1, TV2 giữ nguyên. AI **không viết** phần kết quả và thảo luận; ô đó để trống cho em tự viết. |
| **06** | 23/11 | Claude Code (Claude Opus 5.5) | *"Làm hết tất cả những gì có trong giai đoạn 2-3 của Kiên đi!"* (phần Q6) | AI viết **toàn bộ code và phần mô tả phương pháp** của Q6 trong `notebooks/03_ml_question.ipynb`: dựng mẫu (t−1, t, t+1) bằng merge theo năm, chia train/test theo năm đích, baseline persistence, CV theo thời gian (5 fold trên danh sách năm), tinh chỉnh Ridge và Random Forest với 2 cách đặt biến đích (mức tỷ lệ và mức thay đổi), đánh giá test một lần, phân tích lỗi, permutation importance, cùng 3 biểu đồ. Việc thêm cách "dự báo mức thay đổi" là đề xuất của AI sau khi thử trên CV của tập train. AI **không viết** phần trả lời và thảo luận kết quả; ô đó để trống cho em tự viết. AI soạn kèm file ghi chú giải thích code và câu tự kiểm tra (không đưa vào repo) để em ôn vấn đáp. |
| **07** | 25/11 | Claude Code (Claude Opus 5.5) | *"Còn phần việc nào nữa vậy? Nếu đã xong thì rà soát lại xem đã làm đúng và đủ hết chưa! Nếu thỏa thì viết file report riêng cho tôi để tôi đọc!"* | AI đối chiếu Q5, Q6 với yêu cầu đề (D1–D6, 6 yêu cầu ML, mục 3.4–3.5), chạy thử bản ghép với nhánh của Huy (3 notebook chạy không lỗi), liệt kê các việc còn thiếu và soạn `Docs/report03.md`. Theo yêu cầu của em, AI cũng đổi tên nhánh thành `feat/kien/q5-q6` theo quy tắc đặt tên của nhóm và bỏ dòng `Co-Authored-By` trong các commit của nhánh. Em dùng danh sách việc còn thiếu để tự viết phần thảo luận và phản tư. |
| **08** | 27/11 | Claude Code (Claude Opus 5.5) | *"Từ KIÊN_Q5_Q6_REVIEW_GUIDE.md hãy làm lại phần của tui đi!"* | AI sắp lại markdown và thứ tự cell của Q5, Q6 theo khung 4 bước của Q1–Q2 (tiêu đề câu hỏi, Tiền xử lý, Phân tích, Trực quan hóa, Thảo luận): tách code vẽ hình khỏi code tính toán, thêm `check_row_count` cho bước lọc 10 năm có HDI, chuyển `%matplotlib inline` lên ô import, đổi các câu dùng "em" sang văn phong khách quan. AI chạy lại 2 notebook và kiểm tra số liệu không đổi. Mục 4 (thảo luận a–d) chỉ có khung, em tự viết nội dung. |


---
*Bảng nhật ký này được các thành viên cập nhật liên tục và độc lập trong suốt quá trình làm đồ án.*
