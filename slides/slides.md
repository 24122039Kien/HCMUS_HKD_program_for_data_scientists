# Dàn ý slide thuyết trình: Suicide Rates Overview 1985–2016

**Thời lượng:** 15 phút trình bày và 10 phút hỏi đáp (mục 5 của đề). Mỗi thành viên tự trình bày câu hỏi mình phụ trách; không đi qua code từng dòng.

**Quy ước của file:**
- Mỗi slide gồm bốn phần: người trình bày, nội dung đặt trên slide, hình minh họa, và ý chính khi nói. Ý chính chỉ là gợi ý; mỗi thành viên tự diễn đạt bằng lời của mình.
- Hình lấy từ `data/processed/` (do các notebook sinh ra khi chạy).
- Mọi con số lấy từ output của `01_collection_exploration.ipynb`, `02_analysis.ipynb` và `03_ml_question.ipynb` trên nhánh `main` (commit `69ea05c`). Nếu notebook được chạy lại và số thay đổi, cần cập nhật theo.

**Phân bổ thời gian:**

| Phần | Slide | Người trình bày | Thời gian |
|---|---|---|---|
| Mở đầu và dữ liệu | 1–7 | TV1 (Huy), TV2, TV3 mỗi người 1 slide EDA | 0:00–2:30 |
| Q1, Q2 | 8–15 | TV1 (Huy) | 2:30–6:00 |
| Q3, Q4 | 16–22 | TV2 (Đăng) | 6:00–9:15 |
| Q5, Q6 | 23–32 | TV3 (Kiên) | 9:15–13:45 |
| Tổng kết | 33–35 | TV1 (Huy) | 13:45–15:00 |
| Dự phòng cho hỏi đáp | 36–38 | Người phụ trách câu tương ứng | Chỉ mở khi được hỏi |

---

## PHẦN MỞ ĐẦU VÀ DỮ LIỆU

### Slide 1. Trang tiêu đề
- **Trình bày:** TV1 · 20 giây
- **Trên slide:**
  - Tiêu đề: *Tỷ lệ tự tử toàn cầu 1985–2015: đọc đúng con số trước khi kết luận*
  - Môn CSC17104, Lập trình cho Khoa học Dữ liệu, Khoa CNTT, ĐH KHTN, ĐHQG-HCM
  - Thành viên: Phan Nguyễn Gia Huy (24122035), Phạm Hoàng Hải Đăng (24122030), Nguyễn Đỗ Bảo Kiên (24122039)
- **Ý chính khi nói:** Thông điệp xuyên suốt là cùng một bộ dữ liệu có thể cho kết luận khác nhau tùy cách chọn mẫu, cách gộp và cách đánh giá.

### Slide 2. Bộ dữ liệu
- **Trình bày:** TV1 · 30 giây
- **Trên slide:**
  - Nguồn: Kaggle *Suicide Rates Overview 1985 to 2016* (Russell Yates, 2018), tổng hợp từ WHO, World Bank, UNDP
  - **27,820 dòng × 12 cột**, **101 quốc gia**, 1985–2016
  - Đơn vị quan sát: quốc gia × năm × giới × nhóm tuổi (6 nhóm, từ 5-14 đến 75+)
  - Khóa `(country, year, sex, age)` duy nhất, 0 dòng trùng
  - Dữ liệu bổ sung (D1): bảng phân vùng và nhóm thu nhập của World Bank (`country_region.csv`, CC BY 4.0)
- **Hình:** sơ đồ một dòng dữ liệu mẫu (vẽ tay hoặc bảng 3 dòng).

### Slide 3. Sáu câu hỏi nghiên cứu
- **Trình bày:** TV1 · 30 giây
- **Trên slide:** bảng

| Câu | Nội dung | Phụ trách | Tiêu chí |
|---|---|---|---|
| Q1 | Xu hướng toàn cầu có bị phóng đại do thay đổi tập nước báo cáo? | Huy | D2, D3, D6 |
| Q2 | Chênh lệch nam–nữ thay đổi thế nào theo tuổi? | Huy | D3, D4, D5 |
| Q3 | Biến động GDP có đi kèm biến động tỷ lệ trong cùng một nước? | Đăng | D2, D3, D4, D6 |
| Q4 | Già hóa dân số che khuất bao nhiêu phần mức giảm? | Đăng | D2, D3, D4, D6 |
| Q5 | Thiếu HDI có làm lệch ước lượng tỷ lệ không? | Kiên | D1–D6 |
| Q6 | Dự báo tỷ lệ năm t+1 có tốt hơn "giữ nguyên năm trước"? | Kiên | ML |

- **Ý chính khi nói:** Cả bài phủ đủ 6 tiêu chí D1–D6 và có 1 câu Machine Learning.

### Slide 4. Ba quy ước xuyên suốt cả bài
- **Trình bày:** TV1 · 30 giây
- **Trên slide:**
  1. **Tỷ lệ gộp:** $100{,}000 \times \sum \text{số ca} / \sum \text{dân số}$, không lấy trung bình cột `suicides/100k pop`.
  2. **Bỏ năm 2016:** chỉ có 16 nước, nước nào cũng thiếu nhóm 5-14 nên tỷ lệ năm này bị đẩy lên giả tạo.
  3. **Bỏ cột `generation`:** suy ra hoàn toàn từ `year` và `age` (191 tổ hợp, mỗi tổ hợp một nhãn).
- **Ý chính khi nói:** Lấy trung bình cột coi đảo vài chục nghìn dân nặng ngang nước Mỹ, nên phải dùng tỷ lệ gộp theo dân số.

### Slide 5. EDA (1/3): chất lượng dữ liệu
- **Trình bày:** TV1 · 20 giây
- **Trên slide:**
  - Cột GDP có khoảng trắng thừa trong tên (`' gdp_for_year ($) '`) và lưu dạng chuỗi; đã chuẩn hóa sang `int64`
  - Không có ca âm, dân số bằng 0; sai số làm tròn của cột tỷ lệ có sẵn tối đa 0.005
  - **31 quốc gia** có dữ liệu từ 30 năm trở lên, đủ để dựng mẫu cố định cho Q1

### Slide 6. EDA (2/3): phân phối lệch và ngoại lai dân số nhỏ
- **Trình bày:** TV2 · 25 giây
- **Trên slide:**
  - Mọi biến số đều lệch phải mạnh (skewness của `suicides_no` 10.35, của tỷ lệ 2.96)
  - Nước dân số nhỏ nhất: San Marino (khoảng 26 nghìn dân), Saint Kitts and Nevis, Dominica, Kiribati…; chỉ 1–2 ca cũng đẩy tỷ lệ lên rất cao
  - Tương quan GDP/người với tỷ lệ ở cấp nước–năm rất yếu: Pearson +0.060, Spearman +0.188, nên Q3 phải so trong cùng một nước
- **Hình:** `tv2_fig2_outlier_population.png`, `tv2_fig3_correlation.png`

### Slide 7. EDA (3/3): tuổi, giới và HDI
- **Trình bày:** TV3 · 30 giây
- **Trên slide:**
  - Tỷ lệ tăng đều theo tuổi: 0.62 (5-14) → 24.52 (75+) ca/100k
  - Nam 20.71 so với nữ 5.94 ca/100k (gấp khoảng 3.5 lần)
  - Bẫy số ca: nhóm 35-54 chiếm 36.34% số ca chỉ vì đông dân (28.01% dân số); tính theo tỷ lệ thì 75+ mới cao nhất
  - `HDI for year` thiếu **69.94%** (19,456 / 27,820 dòng), không phải thiếu ngẫu nhiên, Q5 sẽ phân tích kỹ
- **Ý chính khi nói:** Đây là ví dụ thứ nhất cho thấy chọn sai thước đo (số ca thay vì tỷ lệ) dẫn đến kết luận sai.

---

## Q1 và Q2 (TV1: Huy)

### Slide 8. Q1: câu hỏi và cách làm
- **Trình bày:** TV1 · 30 giây
- **Trên slide:**
  - Câu hỏi: tỷ lệ tự tử toàn cầu 1990–2015 giảm thật hay chỉ do tập nước báo cáo thay đổi?
  - Hai cách tính:
    - **All Available:** mọi nước có số liệu ở từng năm
    - **Fixed Balanced Cohort:** **34 nước** có đủ cả 26 năm
  - Kiểm tra độ vững (D6): **Relaxed Cohort** gồm 50 nước có ít nhất 90% số năm

### Slide 9. Q1: hai đường xu hướng
- **Trình bày:** TV1 · 40 giây
- **Trên slide:**
  - Cả hai đường đạt đỉnh quanh **1995** (khoảng 15.3 ca/100k)
  - All Available: **13.18 → 11.47** (**−12.96%**)
  - Mẫu cố định 34 nước: **12.86 → 12.07** (**−6.18%**)
  - Mức giảm trên số liệu thô **lớn gấp hơn 2 lần** mức giảm trên mẫu cố định
- **Hình:** `tv1_q1_fig1_trend_comparison.png`

### Slide 10. Q1: vì sao khác nhau (thiên lệch chọn mẫu)
- **Trình bày:** TV1 · 30 giây
- **Trên slide:**
  - Số nước báo cáo thay đổi theo năm (77–89 nước trong giai đoạn 1995–2014)
  - Các nước tham gia về sau, nhiều nước ở Mỹ Latinh (Brazil, Colombia, Panama…), có tỷ lệ nền thấp (khoảng 3–6 ca/100k)
  - Thêm nước tỷ lệ thấp vào mẫu số làm loãng tỷ lệ chung, tạo ra mức giảm ảo
- **Hình:** `tv1_q1_fig2_bias_and_counts.png`

### Slide 11. Q1: độ vững và hàm ý
- **Trình bày:** TV1 · 30 giây
- **Trên slide:**
  - Relaxed Cohort 50 nước: **−8.81%**, vẫn chậm hơn rõ so với −12.96%
  - Hàm ý: khi theo dõi mục tiêu giảm tỷ lệ tự tử, cần cố định tập nước so sánh
  - Giới hạn: mẫu 34 nước chủ yếu là nước phát triển, không có châu Phi
- **Hình:** `tv1_q1_fig3_robustness.png`

### Slide 12. Q2: câu hỏi và cách làm
- **Trình bày:** TV1 · 30 giây
- **Trên slide:**
  - Câu hỏi: chênh lệch tỷ lệ nam và nữ thay đổi thế nào theo nhóm tuổi?
  - Ghép cặp nam–nữ cùng nước, năm, tuổi: **12,324 cặp, 99 nước** (thiết kế ghép cặp, D4)
  - Khoảng tin cậy 95% bằng **cluster bootstrap** 1,000 lần, lấy lại theo nước (D5)

### Slide 13. Q2: chênh lệch tuyệt đối tăng theo tuổi
- **Trình bày:** TV1 · 40 giây
- **Trên slide:** bảng

| Nhóm tuổi | Nam − Nữ (ca/100k) | KTC 95% |
|---|---|---|
| 5-14 | 0.32 | [0.20, 0.44] |
| 15-24 | 9.43 | [7.95, 11.06] |
| 35-54 | 18.62 | [15.41, 22.04] |
| 75+ | **28.35** | [23.85, 32.97] |

  - Cả 6 khoảng tin cậy đều nằm hoàn toàn trên 0
- **Hình:** `tv1_q2_fig1_forest_diff.png`

### Slide 14. Q2: nghịch lý tuyệt đối và tương đối
- **Trình bày:** TV1 · 40 giây
- **Trên slide:**
  - **Hiệu số** lớn nhất ở **75+**: nam 44.09 so với nữ 12.67
  - **Tỷ số** lớn nhất ở **25-34**: trung vị **4.19 lần**, tỷ số gộp **4.41 lần** (nam 21.83 so với nữ 4.95); nhóm 75+ chỉ 3.48 lần
  - Kết luận "nhóm nào chênh lệch giới nặng nhất" phụ thuộc vào thước đo
- **Hình:** `tv1_q2_fig2_ratio_boxplot.png`

### Slide 15. Q2: hàm ý
- **Trình bày:** TV1 · 20 giây
- **Trên slide:**
  - Nam 25–34 tuổi: rủi ro bất cân xứng cao nhất so với nữ cùng tuổi
  - Người 75+: gánh nặng tuyệt đối lớn nhất
  - Cần hai hướng can thiệp khác nhau cho hai nhóm này

---

## Q3 và Q4 (TV2: Đăng)

### Slide 16. Q3: câu hỏi và cách làm
- **Trình bày:** TV2 · 30 giây
- **Trên slide:**
  - Câu hỏi: trong cùng một nước, năm GDP/người tăng mạnh có đi kèm tỷ lệ tự tử giảm?
  - **Sai phân bậc nhất** theo năm lịch: so %ΔGDP với ΔTỷ lệ giữa hai năm liền kề, nhờ đó loại bỏ đặc thù cố định của từng nước
  - **2,148 cặp năm liền kề, 96 nước**; ghép theo khóa năm lịch, không dùng `.shift()`

### Slide 17. Q3: kết quả chính và theo nhóm thu nhập
- **Trình bày:** TV2 · 45 giây
- **Trên slide:**
  - Toàn mẫu: Pearson **r = −0.0289**, Spearman **ρ = −0.0544**
  - Mỗi +10% GDP đi kèm **−0.0449 ca/100k**, gần như không đáng kể so với mức nền khoảng 12–14
  - Theo nhóm GDP (D4):

| Nhóm | Số cặp | Độ dốc / +10% GDP |
|---|---|---|
| Thấp | 655 | −0.0236 |
| Trung bình | 735 | **−0.1007** (nhạy nhất) |
| Cao | 758 | −0.0056 |

- **Hình:** biểu đồ hệ số Q3 (slide 4 trong `slides.pdf` hiện tại)

### Slide 18. Q3: độ vững và hàm ý
- **Trình bày:** TV2 · 30 giây
- **Trên slide:**
  - Độ trễ 2 năm (2,028 cặp, 94 nước): r = −0.0737, độ dốc −0.0771
  - Bỏ các năm sốc |%ΔGDP| > 20% (còn 1,828 cặp): r = −0.0129, gần 0
  - Tín hiệu yếu chủ yếu đến từ vài năm khủng hoảng cực đoan
  - Giới hạn: GDP danh nghĩa theo USD hiện hành, chịu ảnh hưởng của tỷ giá và lạm phát

### Slide 19. Q4: câu hỏi và cách làm
- **Trình bày:** TV2 · 30 giây
- **Trên slide:**
  - Câu hỏi: già hóa dân số che khuất bao nhiêu phần mức giảm tỷ lệ tự tử?
  - So hai giai đoạn 1995–2000 và 2010–2015 trên **49 nước** có đủ 12 năm (7,056 dòng)
  - Tỷ lệ chuẩn hóa theo tuổi (ASR) dùng trọng số WHO, quy đổi về dân số từ 5 tuổi
  - Phân rã **Kitagawa**: tách phần do cơ cấu tuổi và phần do tỷ lệ theo tuổi

### Slide 20. Q4: tỷ lệ thô và tỷ lệ chuẩn hóa
- **Trình bày:** TV2 · 30 giây
- **Trên slide:**
  - Tỷ lệ thô: **14.515 → 12.428** (**−2.087**)
  - WHO ASR: **13.858 → 11.252** (**−2.607**), giảm nhanh hơn khoảng 25%
- **Hình:** đồ thị Thô / WHO / Mẫu (slide 5 trong `slides.pdf` hiện tại)

### Slide 21. Q4: phân rã Kitagawa
- **Trình bày:** TV2 · 40 giây
- **Trên slide:**
  - Rủi ro theo từng tuổi: **−2.896**
  - Cơ cấu tuổi (già hóa): **+0.809**
  - Tổng: +0.809 − 2.896 = **−2.087**, tức già hóa triệt tiêu **38.75%** mức giảm thực chất
  - Tỷ trọng nhóm 55+ tăng **4.61 điểm phần trăm** (55-74: 16.70% → 19.62%; 75+: 4.79% → 6.48%)
- **Hình:** biểu đồ cột phân rã (slide 6 trong `slides.pdf` hiện tại)

### Slide 22. Q4: độ vững và hàm ý
- **Trình bày:** TV2 · 25 giây
- **Trên slide:**
  - Đổi sang trọng số lấy từ chính mẫu: **14.654 → 11.843** (−2.810), vẫn giảm mạnh hơn tỷ lệ thô
  - Ví dụ già hóa nhanh: Nhật Bản (tỷ trọng 55+ tăng 10.264 điểm %), Singapore (tăng 9.154 điểm %)
  - Hàm ý: báo cáo quốc gia nên công bố ASR song song với tỷ lệ thô
  - Giới hạn: gộp hai giới; chỉ có 49 nước đủ dữ liệu

---

## Q5 và Q6 (TV3: Kiên)

### Slide 23. Q5: câu hỏi và hai nguồn thiếu
- **Trình bày:** TV3 · 40 giây
- **Trên slide:**
  - Câu hỏi: nếu chỉ giữ các dòng có HDI (complete-case), ước lượng tỷ lệ tự tử bị lệch bao nhiêu, ở nhóm nào?
  - Nguồn thiếu theo **năm**: HDI chỉ có ở 10 năm (1985, 1990, 1995, 2000, 2005, 2010–2014), chiếm **66.46%** số dòng
  - Nguồn thiếu theo **nước**: trong 10 năm đó còn **76/773** cặp nước–năm thiếu, chiếm **3.30%** số dòng
  - Phạm vi chính: 10 năm có HDI (**9,276 dòng**), nhờ đó tách được nguồn thiếu theo năm
- **Hình:** `tv3_q5_fig1_hdi_matrix.png` (cột không có ô xanh là thiếu theo năm, hàng không có ô xanh là nước không bao giờ có HDI)

### Slide 24. Q5: thiếu ở đâu (D1, ghép World Bank)
- **Trình bày:** TV3 · 30 giây
- **Trên slide:**
  - Ghép bảng World Bank: 11 tên nước không khớp đã được chuẩn hóa; số dòng giữ nguyên **27,660** (phép ghép nhiều–một)
  - Tỷ lệ cặp nước–năm thiếu HDI cao nhất ở **Đông Á & Thái Bình Dương (21.2%)** và **Mỹ Latinh & Caribe (15.6%)**
  - **9 nước không bao giờ có HDI**, trong đó có **Nga** và **Hàn Quốc**
- **Hình:** `tv3_q5_fig2_missing_by_region.png`

### Slide 25. Q5: mức lệch của complete-case
- **Trình bày:** TV3 · 45 giây
- **Trên slide:**
  - Tỷ lệ gộp: mọi dòng **12.68** → complete-case **11.13**, tức **Bias% = −12.24%**
  - KTC 95% (cluster bootstrap theo nước): **[−29.07%, +0.18%]**
  - Nhóm thiếu HDI có tỷ lệ gộp **25.93**, gấp hơn 2 lần nhóm có HDI (11.13)
  - Theo tuổi: lệch nhiều nhất ở **25-34 (−15.58%)** và 35-54 (−12.93%)
  - Theo khu vực: **Châu Âu & Trung Á −17.02%**; Bắc Mỹ, Nam Á, Trung Đông & Bắc Phi 0.00%
  - Theo giới: nam −13.29%, nữ −9.52%
- **Hình:** `tv3_q5_fig3_bias_by_age.png`

### Slide 26. Q5: kiểm định ở cấp nước–năm
- **Trình bày:** TV3 · 30 giây
- **Trên slide:**
  - Mann-Whitney U: **p = 0.4306**; Kolmogorov-Smirnov: **p = 0.2639**
  - Trung vị: thiếu HDI 8.53 (76 cặp), có HDI 10.35 (697 cặp)
  - Hai kết quả không mâu thuẫn: kiểm định coi mỗi cặp nước–năm nặng như nhau, còn Bias% tính theo dân số
  - p lớn không có nghĩa là thiếu hoàn toàn ngẫu nhiên
- **Ý chính khi nói:** Đây là chỗ thầy dễ hỏi nhất; giải thích bằng ví dụ "đấu cặp" và vai trò của Nga.

### Slide 27. Q5: độ lệch đến từ đâu (D6)
- **Trình bày:** TV3 · 40 giây
- **Trên slide:** bảng

| Cách tính | Số nước | Bias% |
|---|---|---|
| Chính (tỷ lệ gộp) | 99 | **−12.24%** |
| Bỏ riêng Nga | 98 | **−2.91%** |
| Bỏ 9 nước không bao giờ có HDI | 90 | **−0.03%** |
| Chỉ nước có độ phủ HDI > 80% | 78 | −0.02% |
| Trung vị nước–năm | 99 | **+2.88%** (đổi dấu) |

  - Riêng Nga chiếm khoảng 76% độ lệch
- **Hình:** `tv3_q5_fig4_robustness.png`

### Slide 28. Q5: hàm ý
- **Trình bày:** TV3 · 25 giây
- **Trên slide:**
  - Xóa dòng thiếu HDI có xu hướng đánh giá thấp tỷ lệ, rõ nhất ở Châu Âu & Trung Á và nhóm 25-34
  - Nên ghép chuỗi HDI đầy đủ từ UNDP và báo cáo song song cả hai cách; nếu không có thì dùng GDP/người thay thế (tương quan với HDI r = 0.913, thang log)
  - Điểm bất ngờ: chỉ đổi từ tỷ lệ gộp sang trung vị mà Bias% đổi dấu

### Slide 29. Q6: bài toán và thiết kế chống rò rỉ
- **Trình bày:** TV3 · 40 giây
- **Trên slide:**
  - Bài toán: dự báo tỷ lệ năm **t+1** của từng nhóm (nước, giới, tuổi) từ thông tin đến hết năm t
  - Mẫu phải có t−1, t, t+1 liền nhau; ghép theo năm vì chuỗi đứt quãng **684 lần ở 39 nước**
  - Chia theo năm đích: train 1990–2010 (**18,108 mẫu, 92 nước**), test 2011–2015 (**4,428 mẫu, 85 nước**)
  - Đặc trưng: `country`, `sex`, `age`, `rate_t`, `rate_prev`, `delta_rate`, `log_population_t`, `log_gdp_per_capita_t`
  - Bỏ HDI (train chỉ 15.8% mẫu có HDI, test 95.7%) và `generation`
  - `OneHotEncoder(handle_unknown='ignore')`, vì Nicaragua và Turkey chỉ có trong test

### Slide 30. Q6: baseline và chọn mô hình
- **Trình bày:** TV3 · 40 giây
- **Trên slide:**
  - Baseline **persistence**: dự báo năm sau bằng năm nay; r(rate_t, rate_t+1) = **0.930** trên train
  - CV 5 fold theo thời gian (`TimeSeriesSplit` trên danh sách năm đích)

| Cấu hình | MAE CV | Số fold thắng baseline |
|---|---|---|
| Random Forest, dự báo mức thay đổi | **2.712** | 5/5 |
| Ridge, dự báo mức thay đổi | 2.716 | 5/5 |
| Random Forest, dự báo mức tỷ lệ | 2.771 | 4/5 |
| Ridge, dự báo mức tỷ lệ | 2.812 | 4/5 |
| Persistence | 2.867 | — |

### Slide 31. Q6: kết quả trên tập test
- **Trình bày:** TV3 · 40 giây
- **Trên slide:**

| | MAE | RMSE |
|---|---|---|
| Persistence | 2.213 | 5.844 |
| Random Forest (mức thay đổi) | **2.065** | **4.848** |
| Cải thiện | **6.68%** | **17.04%** |

  - Mô hình được đánh giá trên tập test đúng một lần, sau khi đã chọn xong cấu hình bằng CV
- **Hình:** `tv3_q6_fig1_actual_vs_pred.png`

### Slide 32. Q6: mô hình đúng ở đâu, sai ở đâu
- **Trình bày:** TV3 · 45 giây
- **Trên slide:**
  - Tỷ lệ cao (> 30, n = 437): MAE **6.916 → 5.705 (+17.52%)**
  - Tỷ lệ trung bình (5–30, n = 1,864): 2.488 → 2.215 (+10.96%)
  - Tỷ lệ thấp (< 5, n = 2,127): 1.005 → 1.185 (**−17.91%**, kém hơn baseline)
  - Sai số lớn nhất ở nhóm dân số rất nhỏ: Suriname (nam 75+) 187.06 → 18.28; Saint Vincent (nam 75+) 0 → 69.44 chỉ vì thêm 1 ca
  - Permutation importance: `rate_t` áp đảo (+11.18 MAE khi bị xáo trộn), `delta_rate` +0.47; GDP gần như không đóng góp (+0.009)
- **Hình:** `tv3_q6_fig2_error_breakdown.png`, `tv3_q6_fig3_permutation_importance.png`
- **Ý chính khi nói:** Mô hình hữu ích cho nhóm tỷ lệ cao; với nhóm tỷ lệ thấp nên giữ persistence. Permutation importance không phải quan hệ nhân quả.

---

## TỔNG KẾT (TV1: Huy)

### Slide 33. Năm phát hiện chính
- **Trình bày:** TV1 · 40 giây
- **Trên slide:**
  1. **Q1:** số liệu thô phóng đại mức giảm hơn 2 lần (−12.96% so với −6.18%)
  2. **Q2:** chênh lệch giới lớn nhất ở 75+ theo hiệu số, nhưng ở 25-34 theo tỷ số
  3. **Q3:** biến động GDP hằng năm gần như không đi kèm biến động tỷ lệ (r = −0.0289)
  4. **Q4:** già hóa dân số che khuất 38.75% mức giảm thực chất
  5. **Q5–Q6:** bỏ dòng thiếu HDI làm tỷ lệ thấp đi 12.24%, chủ yếu do Nga; mô hình chỉ hơn persistence 6.68% MAE
- **Ý chính khi nói:** Câu chuyện chung là phải chọn đúng mẫu, đúng cách gộp và đúng mốc so sánh trước khi kết luận.

### Slide 34. Giới hạn và hướng mở rộng
- **Trình bày:** TV1 · 30 giây
- **Trên slide:**
  - Giới hạn: thiếu châu Phi và nhiều nước thu nhập thấp; GDP danh nghĩa; dữ liệu chỉ đến 2015; không có biến cá nhân
  - Mở rộng: GDP theo sức mua (PPP), chuỗi HDI đầy đủ, mô hình panel fixed-effects, dữ liệu sau 2015, dự báo nhiều bước

### Slide 35. Cảm ơn và hỏi đáp
- **Trình bày:** TV1 · 5 giây
- **Trên slide:** Repo GitHub, cách chạy (`environment.yml`, chạy notebook 01 → 02 → 03), `LLM_USAGE.md`

---

## SLIDE DỰ PHÒNG CHO HỎI ĐÁP (không trình bày, chỉ mở khi được hỏi)

### Slide 36. Dự phòng Q5: vì sao bỏ Nga thì tỷ lệ giảm mạnh
- **Trình bày:** TV3
- **Trên slide:**
  - Trong 10 năm có HDI, Nga chiếm 7.1% dân số nhưng 16.0% số ca
  - Bỏ Nga: tỷ lệ gộp 12.68 → 11.46; trung vị nước–năm chỉ 10.06 → 9.84
  - Hai số 7.1%/16.0% và trung vị 9.84 được kiểm tra ngoài notebook

### Slide 37. Dự phòng Q6: vì sao dự báo mức thay đổi tốt hơn
- **Trình bày:** TV3
- **Trên slide:**
  - Mức tỷ lệ đã có sẵn trong `rate_t`; mô hình chỉ cần học phần thay đổi nhỏ quanh 0
  - Ridge dự báo mức thay đổi chọn `alpha = 10000` (điều chuẩn rất mạnh), cho thấy phần lớn biến động hằng năm là nhiễu
  - Random Forest tốt nhất: `max_depth=None`, `max_features=0.3`, `min_samples_leaf=20`

### Slide 38. Dự phòng chung: kiểm soát chất lượng
- **Trình bày:** bất kỳ thành viên nào
- **Trên slide:**
  - Mọi bước lọc hoặc ghép đều in số dòng trước và sau (`check_row_count`)
  - Notebook chạy lại từ đầu bằng *Restart & Run All* trong môi trường `environment.yml`
  - Việc sử dụng AI được ghi trong `LLM_USAGE.md` theo từng thành viên
