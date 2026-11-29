# NỘI DUNG CHI TIẾT SLIDE THUYẾT TRÌNH (38 SLIDE)
## Đề tài: Phân tích và Dự báo Tỷ lệ Tự tử Toàn cầu (1985–2016)
**Môn học:** CSC17104 – Lập trình cho Khoa học Dữ liệu (FIT-HCMUS)  
**Nhóm thực hiện:** Phan Nguyễn Gia Huy (TV1) · Phạm Hoàng Hải Đăng (TV2) · Nguyễn Đỗ Bảo Kiên (TV3)  
**Thời lượng:** 15 phút trình bày (chia theo câu hỏi phụ trách, xem bảng dưới) + 10 phút hỏi đáp | **Tổng số:** 35 slide chính + 3 slide dự phòng (**38 slide ≤ 40**)

---

## BẢNG PHÂN BỔ THỜI GIAN & ÁNH XẠ HÌNH ẢNH TỪ REPO

| Phần | Slide | Người trình bày | Thời gian | Ảnh sử dụng từ `data/processed/` |
| :--- | :---: | :---: | :---: | :--- |
| Mở đầu & EDA | 1–7 | TV1 (1–5), TV2 (6), TV3 (7) | 0:00 – 2:30 | `tv2_fig1_distribution.png`, `tv2_fig2_outlier_population.png`, `tv2_fig3_correlation.png` |
| Q1 & Q2 | 8–15 | TV1 (Huy) | 2:30 – 6:00 | `tv1_q1_fig1_trend_comparison.png`, `tv1_q1_fig2_bias_and_counts.png`, `tv1_q1_fig3_robustness.png`, `tv1_q2_fig1_forest_diff.png`, `tv1_q2_fig2_ratio_boxplot.png` |
| Q3 & Q4 | 16–22 | TV2 (Đăng) | 6:00 – 9:15 | `tv2_q3_gdp.png`, `tv2_q3_crisis.png`, `tv2_q4_asr.png`, `tv2_q4_age.png` |
| Q5 & Q6 | 23–32 | TV3 (Kiên) | 9:15 – 13:45 | `tv3_q5_fig1_hdi_matrix.png`, `tv3_q5_fig2_missing_by_region.png`, `tv3_q5_fig3_bias_by_age.png`, `tv3_q5_fig4_robustness.png`, `tv3_q6_fig1_actual_vs_pred.png`, `tv3_q6_fig2_error_breakdown.png`, `tv3_q6_fig3_permutation_importance.png` |
| Tổng kết | 33–35 | TV1 (Huy) | 13:45 – 15:00 | *(Bảng/Infographic tổng hợp)* |
| Dự phòng Q&A | 36–38 | Phụ trách câu hỏi | Khi được hỏi | *(Bảng số liệu kiểm chứng)* |

> **Lưu ý thiết kế chung:** Không dán code lên slide. Font tối thiểu 18pt cho nội dung, 28–32pt cho tiêu đề; dùng bảng màu thống nhất từ `src/visualization.py`; luôn ghi rõ cỡ mẫu $n$ và đơn vị (ca/100k dân) trên mỗi biểu đồ.

---

# PHẦN 1: MỞ ĐẦU & KHÁM PHÁ DỮ LIỆU (SLIDE 1–7 · 2 PHÚT 30 GIÂY)

### Slide 1. Trang tiêu đề
- **Người trình bày:** TV1 (Huy) · *20 giây*
- **Bố cục:** Nền tối giản học thuật, tiêu đề lớn ở giữa, thông tin môn học & nhóm ở dưới.
- **Nội dung trên slide:**
  - **Tiêu đề:** TỶ LỆ TỰ TỬ TOÀN CẦU 1985–2015: ĐỌC ĐÚNG CON SỐ TRƯỚC KHI KẾT LUẬN
  - **Phụ đề:** Phân tích dịch tễ học, kiểm soát biến gây nhiễu và dự báo chuỗi thời gian
  - **Môn học:** CSC17104 – Lập trình cho Khoa học Dữ liệu | Khoa CNTT, ĐH KHTN – ĐHQG-HCM
  - **Thành viên:** Phan Nguyễn Gia Huy (24122035) · Phạm Hoàng Hải Đăng (24122030) · Nguyễn Đỗ Bảo Kiên (24122039)
- **Hình ảnh:** Không cần ảnh từ repo (có thể chèn logo HCMUS / icon tối giản).
- **Gợi ý lời nói:** Chào thầy và các bạn. Thông điệp xuyên suốt bài báo cáo hôm nay của nhóm là: *cùng một bộ dữ liệu toàn cầu về tự tử, nhưng cách chọn mẫu, cách gộp số liệu và cách đánh giá có thể làm thay đổi hoàn toàn kết luận chính sách*.

---

### Slide 2. Tổng quan bộ dữ liệu & nguồn bổ sung
- **Người trình bày:** TV1 (Huy) · *30 giây*
- **Bố cục:** Trái: 4 thẻ thông số (KPI cards); Phải: Bảng minh họa 3 dòng dữ liệu mẫu.
- **Nội dung trên slide:**
  - **Nguồn chính:** Kaggle *Suicide Rates Overview 1985 to 2016* (Russell Yates, 2018), tổng hợp từ **WHO, World Bank, UNDP** (giấy phép World Bank / CC BY 4.0).
  - **Quy mô:** **27,820 dòng × 12 cột** | **101 quốc gia** | **1985–2016**.
  - **Đơn vị 1 dòng:** 1 nhóm `(country, year, sex, age)` — khóa chính duy nhất, **0 dòng trùng lặp**.
  - **Dữ liệu ngoài ghép thêm (Tiêu chí D1):** `data/raw/country_region.csv` từ World Bank API (phân vùng địa lý & nhóm thu nhập, CC BY 4.0).
- **Hình ảnh:** Bảng tự vẽ 3 dòng mẫu (`country | year | sex | age | suicides_no | population | gdp_per_capita | HDI`).
- **Gợi ý lời nói:** Dữ liệu gốc có gần 28 nghìn dòng của 101 nước trong 32 năm, mỗi dòng là một phân nhóm quốc gia–năm–giới–tuổi. Nhóm còn ghép thêm bảng phân vùng địa lý của World Bank để đánh giá độ lệch theo khu vực ở Q5.

---

### Slide 3. Lộ trình 6 câu hỏi nghiên cứu
- **Người trình bày:** TV1 (Huy) · *30 giây*
- **Bố cục:** Bảng tóm tắt 6 dòng full-width, tô màu nhẹ theo 3 thành viên.
- **Nội dung trên slide:**

| Mã | Câu hỏi trọng tâm | Phụ trách | Tiêu chí |
| :---: | :--- | :---: | :---: |
| **Q1** | Xu hướng giảm toàn cầu 1990–2015 có bị phóng đại do đổi tập nước báo cáo? | Huy | D2, D3, D6 |
| **Q2** | Chênh lệch tỷ lệ Nam–Nữ thay đổi thế nào theo 6 nhóm tuổi? | Huy | D3, D4, D5 |
| **Q3** | Trong cùng một nước, biến động GDP có đi kèm biến động tỷ lệ tự tử? | Đăng | D2, D3, D4, D6 |
| **Q4** | Già hóa dân số che lấp bao nhiêu phần mức giảm tỷ lệ thực chất? | Đăng | D2, D3, D4, D6 |
| **Q5** | Xóa dòng thiếu HDI (*complete-case*) làm lệch ước lượng tỷ lệ bao nhiêu? | Kiên | D1–D6 |
| **Q6** | Mô hình Học máy dự báo năm $t+1$ có thắng được mốc "giữ nguyên năm trước"? | Kiên | ML (6/6) |

- **Hình ảnh:** Không cần ảnh từ repo (dùng bảng trực tiếp).
- **Gợi ý lời nói:** Cả 6 câu hỏi bao phủ trọn vẹn 6 tiêu chí chiều sâu D1–D6 và 1 bài toán Machine Learning dự báo chuỗi thời gian chống rò rỉ dữ liệu.

---

### Slide 4. Ba quy ước xử lý xuyên suốt đồ án
- **Người trình bày:** TV1 (Huy) · *30 giây*
- **Bố cục:** 3 cột đứng (3 nguyên tắc vàng), mỗi cột 1 tiêu đề + 1 câu giải thích ngắn.
- **Nội dung trên slide:**
  1. **Tính tỷ lệ gộp theo dân số:** Luôn dùng $100{,}000 \times \frac{\sum \text{suicides}}{\sum \text{population}}$, **tuyệt đối không** lấy trung bình cộng cột `suicides/100k pop` (tránh Simpson's Paradox).
  2. **Loại bỏ năm 2016:** Chỉ có **16 quốc gia** báo cáo và **100% thiếu nhóm 5–14 tuổi**, đẩy tỷ lệ chung năm 2016 tăng giả tạo.
  3. **Loại bỏ cột `generation`:** Suy ra tất định 100% từ `(year, age)` (191 tổ hợp → mỗi tổ hợp đúng 1 nhãn), gây dư thừa thông tin.
- **Hình ảnh:** Không cần ảnh từ repo (dùng 3 khung Callout nổi bật).
- **Gợi ý lời nói:** Trước khi vào từng câu hỏi, nhóm chốt 3 quy ước bắt buộc để tránh bẫy thống kê: tính tỷ lệ có trọng số dân số, bỏ năm 2016 thiếu dữ liệu trầm trọng, và bỏ cột `generation` dư thừa.

---

### Slide 5. EDA (1/3): Chất lượng dữ liệu & độ phủ thời gian
- **Người trình bày:** TV1 (Huy) · *20 giây*
- **Bố cục:** 2 khối trái–phải: Trái là bảng kiểm tra chất lượng; Phải là con số độ phủ thời gian.
- **Nội dung trên slide:**
  - **Lỗi định dạng đã xử lý:** Cột `' gdp_for_year ($) '` dính khoảng trắng thừa và lưu dạng chuỗi có dấu phẩy → chuẩn hóa thành `gdp_for_year` (`int64`).
  - **Kiểm tra hợp lý (Sanity checks):** 0 ca tự tử âm, 0 dòng dân số bằng 0, GDP nhất quán 100% trong cùng `country-year`, sai số làm tròn cột tỷ lệ gốc tối đa chỉ `0.005`.
  - **Độ phủ chuỗi thời gian:** Giai đoạn 1995–2014 ổn định nhất (**77–89 nước/năm**); có **31 quốc gia** đạt $\ge 30$ năm dữ liệu, đủ cơ sở dựng mẫu cố định cho Q1.
- **Hình ảnh:** Không bắt buộc (hoặc chèn `data/processed/tv2_fig1_distribution.png` cỡ nhỏ minh họa 5 cột số).
- **Gợi ý lời nói:** Dữ liệu không có ca âm hay dân số bằng 0, nhưng có lỗi khoảng trắng và kiểu chuỗi ở cột GDP. Độ phủ quốc gia biến động mạnh qua các năm, là động lực trực tiếp cho Q1.

---

### Slide 6. EDA (2/3): Phân phối lệch phải & ngoại lai từ quốc gia dân số nhỏ
- **Người trình bày:** TV2 (Đăng) · *25 giây*
- **Bố cục:** Trái: 3 gạch đầu dòng súc tích; Phải: 2 biểu đồ xếp dọc hoặc ngang.
- **Nội dung trên slide:**
  - **Phân phối lệch phải cực mạnh:** Skewness `suicides_no` = **10.35**, `suicides/100k` = **2.96** do chênh lệch quy mô dân số khổng lồ giữa các nước.
  - **Ngoại lai mẫu số nhỏ (không phải lỗi nhập):** Các nước siêu nhỏ như **San Marino (~26k dân), Saint Kitts and Nevis, Dominica, Kiribati** chỉ cần 1–2 ca cũng đẩy tỷ lệ lên rất cao.
  - **Tương quan thô GDP ↔ Tỷ lệ rất yếu:** Cấp `country-year` chỉ đạt Pearson **+0.060**, Spearman **+0.188** → Q3 phải dùng sai phân trong nội bộ từng quốc gia để khử đặc thù cố định.
- **Hình ảnh (từ repo):**
  - Chính: `data/processed/tv2_fig2_outlier_population.png` (Scatter dân số log vs tỷ lệ / 100k)
  - Phụ (cạnh bên): `data/processed/tv2_fig3_correlation.png` (Heatmap Pearson & Spearman)
- **Gợi ý lời nói:** Ở nhóm biến số và kinh tế, các điểm ngoại lai tỷ lệ cao không phải lỗi nhập liệu mà do mẫu số dân số quá nhỏ. Đồng thời tương quan ngang giữa GDP và tỷ lệ tự tử rất nhiễu, nên ở Q3 tôi sẽ tách riêng biến động trong cùng một quốc gia.

---

### Slide 7. EDA (3/3): Tỷ lệ theo tuổi, giới tính & mức độ thiếu HDI
- **Người trình bày:** TV3 (Kiên) · *30 giây*
- **Bố cục:** Trái: 4 phát hiện định lượng; Phải: 1 khung nhấn mạnh "Bẫy số ca vs tỷ lệ".
- **Nội dung trên slide:**
  - **Tỷ lệ tăng đơn điệu theo tuổi:** Từ **0.62** (`5–14`) vọt lên **24.52 ca/100k** (`75+`).
  - **Khoảng cách giới tính lớn:** Nam **20.71** vs Nữ **5.94 ca/100k** (gấp **~3.5 lần**).
  - **Bẫy số ca tuyệt đối:** Nhóm `35–54` chiếm **36.34%** tổng số ca chỉ vì đông dân (**28.01%** dân số); tính đúng theo tỷ lệ thì nhóm `75+` mới có rủi ro cao nhất.
  - **Khuyết thiếu nghiêm trọng ở HDI:** `HDI for year` thiếu **69.94%** (**19,456 / 27,820 dòng**) và không thiếu ngẫu nhiên → Q5 sẽ phân tích sâu.
- **Hình ảnh:** *(Có thể dùng biểu đồ mini tự vẽ so sánh % số ca vs tỷ lệ theo nhóm tuổi, hoặc dẫn thẳng sang Q1).*
- **Gợi ý lời nói:** Đây là ví dụ đầu tiên cho thấy chọn sai thước đo sẽ dẫn tới kết luận sai: nhìn số ca tưởng nhóm 35–54 nguy hiểm nhất, nhưng theo tỷ lệ thì người trên 75 tuổi mới là nhóm rủi ro cao nhất.

---

# PHẦN 2: CÂU HỎI 1 & CÂU HỎI 2 (SLIDE 8–15 · TV1: HUY · 3 PHÚT 30 GIÂY)

### Slide 8. Q1 – Đặt vấn đề & Thiết kế Cohort (D2, D3, D6)
- **Người trình bày:** TV1 (Huy) · *30 giây*
- **Bố cục:** 1 hộp câu hỏi ở trên; 3 thẻ so sánh 3 tập mẫu ở dưới.
- **Nội dung trên slide:**
  - **Câu hỏi:** Tỷ lệ tự tử toàn cầu 1990–2015 thực sự giảm nhanh, hay bị phóng đại do tập nước nộp báo cáo thay đổi theo thời gian?
  - **Đối chiếu 2 cách tính chính:**
    - `All Available`: Toàn bộ quốc gia có dữ liệu ở từng năm (**62–89 nước/năm**).
    - `Fixed Balanced Cohort`: Cố định đúng **34 quốc gia** có đủ 100% cả **26 năm** (1990–2015).
  - **Kiểm tra độ vững (D6):** `Relaxed Cohort` gồm **50 quốc gia** có $\ge 90\%$ số năm.
- **Hình ảnh:** Sơ đồ khối ngắn so sánh `All Available` vs `Fixed Cohort (34)` vs `Relaxed Cohort (50)`.
- **Gợi ý lời nói:** Để kiểm chứng xem xu hướng giảm toàn cầu có bị thiên lệch chọn mẫu hay không, tôi cố định đúng 34 nước có đủ cả 26 năm liên tục và đối chiếu với mẫu gộp toàn bộ.

---

### Slide 9. Q1 – Kết quả: Số liệu thô phóng đại mức giảm hơn gấp đôi
- **Người trình bày:** TV1 (Huy) · *40 giây*
- **Bố cục:** Trái (65%): Biểu đồ; Phải (35%): 3 con số nổi bật.
- **Nội dung trên slide:**
  - Cả hai đường đều đạt đỉnh quanh **1995 (~15.3 ca/100k)** (cú sốc hậu Xô viết ở Đông Âu).
  - **All Available:** **13.18 → 11.47 ca/100k** (**−12.96%**).
  - **Fixed Cohort (34 nước):** **12.86 → 12.07 ca/100k** (**−6.18%**).
  - **Điểm nhấn:** Mức giảm trên mẫu gộp **phóng đại hơn gấp đôi** tốc độ giảm thực chất.
- **Hình ảnh (từ repo):** `data/processed/tv1_q1_fig1_trend_comparison.png`
- **Gợi ý lời nói:** Nhìn vào đồ thị, mẫu đầy đủ giảm gần 13%, nhưng khi giữ nguyên đúng 34 nước thì mức giảm chỉ còn 6.18% — tức số liệu thô đã tạo ra ảo ảnh giảm nhanh hơn gấp đôi.

---

### Slide 10. Q1 – Cơ chế gây thiên lệch chọn mẫu (Selection Bias)
- **Người trình bày:** TV1 (Huy) · *30 giây*
- **Bố cục:** Trái (65%): Biểu đồ; Phải (35%): Giải thích 3 bước ngắn.
- **Nội dung trên slide:**
  - Số quốc gia báo cáo biến động mạnh theo thời gian (**77–89 nước/năm** giai đoạn 1995–2014).
  - Các nước gia nhập báo cáo sau năm 2000 (nhiều nước Mỹ Latinh như **Brazil, Colombia, Panama...**) có tỷ lệ nền rất thấp (**3–6 ca/100k**).
  - Thêm dân số của nhóm tỷ lệ thấp vào mẫu số làm **loãng tỷ lệ chung**, kéo đường xu hướng đi xuống giả tạo.
- **Hình ảnh (từ repo):** `data/processed/tv1_q1_fig2_bias_and_counts.png`
- **Gợi ý lời nói:** Nguyên nhân rất rõ: sau năm 2000, làn sóng các nước có tỷ lệ tự tử nền thấp tham gia báo cáo cho WHO đã làm loãng mẫu số, tạo ra mức giảm ảo.

---

### Slide 11. Q1 – Kiểm tra độ vững (D6) & Hàm ý chính sách
- **Người trình bày:** TV1 (Huy) · *30 giây*
- **Bố cục:** Trái (60%): Biểu đồ độ vững; Phải (40%): Hàm ý & giới hạn.
- **Nội dung trên slide:**
  - **Kiểm tra độ vững:** Nới lỏng ngưỡng lên `Relaxed Cohort` (**50 nước**): mức giảm là **−8.81%**, vẫn chậm hơn rõ rệt so với **−12.96%** của mẫu gộp.
  - **Hàm ý cho WHO / Bộ Y tế:** Khi theo dõi tiến độ mục tiêu giảm tự tử toàn cầu, **bắt buộc cố định tập quốc gia so sánh** thay vì gộp mọi báo cáo sẵn có.
  - **Giới hạn:** Tập 34 nước cố định thiên về các nước phát triển, gần như vắng mặt châu Phi.
- **Hình ảnh (từ repo):** `data/processed/tv1_q1_fig3_robustness.png`
- **Gợi ý lời nói:** Ngay cả khi nới lỏng lên 50 nước, kết luận vẫn giữ vững. Bài học cho công tác giám sát dịch tễ là phải dùng Cohort cố định.

---

### Slide 12. Q2 – Thiết kế ghép cặp Nam–Nữ & Cluster Bootstrap (D3, D4, D5)
- **Người trình bày:** TV1 (Huy) · *30 giây*
- **Bố cục:** Sơ đồ luồng 3 bước ngang: Ghép cặp → 2 thước đo → Bootstrap CI.
- **Nội dung trên slide:**
  - **Câu hỏi:** Chênh lệch tỷ lệ tử vong giữa Nam và Nữ biến động như thế nào qua 6 nhóm tuổi?
  - **Khống chế biến gây nhiễu (D4):** Thiết kế ghép cặp hoàn hảo theo từng đơn vị `(country, year, age)` → **12,324 cặp từ 99 quốc gia**, loại bỏ khác biệt giữa các nước và năm.
  - **Đo lường hai chiều (D3):** Hiệu số tuyệt đối ($\text{Nam} - \text{Nữ}$) và Tỷ số tương đối ($\text{Nam} / \text{Nữ}$).
  - **Định lượng bất định (D5):** **Non-parametric Cluster Bootstrap 1,000 lần** lấy mẫu lại theo cụm quốc gia để tính **KTC 95%**.
- **Hình ảnh:** Không cần ảnh từ repo (sơ đồ 3 bước trực quan).
- **Gợi ý lời nói:** Chuyển sang Q2, tôi ghép cặp Nam–Nữ trong đúng cùng một nước, cùng năm và cùng độ tuổi, rồi dùng Cluster Bootstrap theo cụm quốc gia để tính khoảng tin cậy 95% không bị lạc quan giả tạo.

---

### Slide 13. Q2 – Chênh lệch tuyệt đối tăng vọt theo độ tuổi
- **Người trình bày:** TV1 (Huy) · *40 giây*
- **Bố cục:** Trái (58%): Forest plot; Phải (42%): Bảng 4 mốc tuổi tiêu biểu.
- **Nội dung trên slide:**

| Nhóm tuổi | Nam − Nữ (ca/100k) | KTC 95% (Bootstrap) |
| :---: | :---: | :---: |
| `5–14` | 0.32 | `[0.20, 0.44]` |
| `15–24` | 9.43 | `[7.95, 11.06]` |
| `35–54` | 18.62 | `[15.41, 22.04]` |
| **`75+`** | **28.35** | **`[23.85, 32.97]`** |

  - Toàn bộ **6/6 nhóm tuổi** đều có KTC 95% nằm hoàn toàn trên 0 (có ý nghĩa thống kê).
- **Hình ảnh (từ repo):** `data/processed/tv1_q2_fig1_forest_diff.png`
- **Gợi ý lời nói:** Xét về hiệu số tuyệt đối, khoảng cách Nam–Nữ mở rộng liên tục theo tuổi và đạt đỉnh ở nhóm 75+ với hơn 28 ca trên 100 nghìn dân.

---

### Slide 14. Q2 – Nghịch lý giữa Thước đo Tuyệt đối và Tương đối
- **Người trình bày:** TV1 (Huy) · *40 giây*
- **Bố cục:** Trái (58%): Boxplot tỷ số Nam/Nữ; Phải (42%): Hộp so sánh 2 kỷ lục.
- **Nội dung trên slide:**
  - **Kỷ lục hiệu số tuyệt đối (`75+`):** Nam **44.09** vs Nữ **12.67 ca/100k** → chênh **+28.35** (tỷ số chỉ **3.48 lần**).
  - **Kỷ lục tỷ số tương đối (`25–34`):** Nam **21.83** vs Nữ **4.95 ca/100k** → trung vị **4.19 lần**, tỷ số gộp **4.41 lần**.
  - **Thông điệp:** Câu trả lời cho *"nhóm tuổi nào bất cân xứng giới nặng nhất?"* thay đổi hoàn toàn tùy thước đo chọn dùng.
- **Hình ảnh (từ repo):** `data/processed/tv1_q2_fig2_ratio_boxplot.png`
- **Gợi ý lời nói:** Điểm bất ngờ nhất ở Q2 là nghịch lý này: người trên 75 tuổi chênh lệch tuyệt đối cao nhất, nhưng nam thanh niên 25–34 tuổi mới có tỷ số rủi ro cao gấp hơn 4 lần nữ giới.

---

### Slide 15. Q2 – Hàm ý phân bổ nguồn lực y tế công cộng
- **Người trình bày:** TV1 (Huy) · *20 giây*
- **Bố cục:** 2 thẻ chiến lược song song (2 nhóm đích).
- **Nội dung trên slide:**
  - **Nhóm Nam 25–34 tuổi (Rủi ro tương đối cực đại – 4.41×):** Cần chương trình sàng lọc stress nghề nghiệp, giảm kỳ thị tiếp cận tư vấn tâm lý ở nam giới trẻ.
  - **Nhóm Người cao tuổi 75+ (Gánh nặng tuyệt đối cực đại – +28.35 ca/100k):** Cần ưu tiên chăm sóc cô đơn tuổi già, bệnh mạn tính và giám sát y tế cộng đồng.
  - **Kết luận chuyển tiếp:** Không thể áp dụng một chính sách đồng nhất cho mọi độ tuổi. Tiếp theo, bạn Đăng sẽ trình bày tác động kinh tế (Q3) và già hóa dân số (Q4).
- **Hình ảnh:** Không cần ảnh từ repo (2 thẻ trực quan).
- **Gợi ý lời nói:** Từ hai phát hiện này, ngân sách y tế cần tách thành hai chiến lược can thiệp riêng biệt. Mời bạn Đăng tiếp tục với Q3 và Q4.

---

# PHẦN 3: CÂU HỎI 3 & CÂU HỎI 4 (SLIDE 16–22 · TV2: ĐĂNG · 3 PHÚT 15 GIÂY)

### Slide 16. Q3 – Biến động GDP & Tỷ lệ tự tử: Phương pháp Sai phân bậc nhất (D2, D3, D4)
- **Người trình bày:** TV2 (Đăng) · *30 giây*
- **Bố cục:** Công thức sai phân ở trên; 3 điểm kỹ thuật chính ở dưới.
- **Nội dung trên slide:**
  - **Câu hỏi:** Trong nội bộ cùng một quốc gia, năm GDP/người tăng hay giảm mạnh có kéo theo biến động tỷ lệ tự tử không?
  - **Khử biến gây nhiễu cố định (D4):** Dùng **First-difference** liên năm trong cùng quốc gia:
    $$\%\Delta \text{GDP}_t = \frac{\text{GDP}_t - \text{GDP}_{t-1}}{\text{GDP}_{t-1}} \times 100 \quad \text{vs.} \quad \Delta \text{Rate}_t = \text{Rate}_t - \text{Rate}_{t-1}$$
    → Triệt tiêu yếu tố cố định theo thời gian (văn hóa, tôn giáo, địa lý).
  - **Kỹ thuật chống ghép nhầm:** Ghép đúng khóa năm lịch `(country, year)` với `year - 1` (không dùng `.shift()`) → **2,148 cặp năm liền kề từ 96 quốc gia**.
- **Hình ảnh:** Không cần ảnh từ repo (trình bày công thức rõ ràng).
- **Gợi ý lời nói:** Chào thầy và các bạn. Ở Q3, thay vì so sánh nước giàu với nước nghèo vốn bị nhiễu bởi văn hóa, tôi dùng sai phân bậc nhất theo đúng năm lịch trên hơn 2,100 cặp năm liền kề để đo tác động kinh tế thuần túy.

---

### Slide 17. Q3 – Kết quả: Tương quan nghịch chu kỳ rất yếu & phân tầng thu nhập
- **Người trình bày:** TV2 (Đăng) · *45 giây*
- **Bố cục:** Trái (58%): Biểu đồ phân tầng; Phải (42%): Chỉ số toàn mẫu + Bảng 3 nhóm GDP.
- **Nội dung trên slide:**
  - **Toàn mẫu (2,148 cặp):** Pearson **$r = -0.0289$**, Spearman **$\rho = -0.0544$**.
  - **Độ lớn thực tế:** Mỗi **+10% GDP** chỉ đi kèm **−0.0449 ca/100k** (rất nhỏ so với mức nền 12–14 ca/100k).
  - **Phân tầng 3 nhóm thu nhập (cố định bằng thứ hạng thực nghiệm):**

| Nhóm GDP | Số cặp | Độ dốc / +10% GDP |
| :---: | :---: | :---: |
| Thấp | 655 | −0.0236 |
| **Trung bình** | **735** | **−0.1007** *(nhạy nhất)* |
| Cao | 758 | −0.0056 *(gần như bằng 0)* |

- **Hình ảnh (từ repo):** `data/processed/tv2_q3_gdp.png`
- **Gợi ý lời nói:** Kết quả cho thấy mối liên hệ ngược chiều nhưng cực kỳ yếu. Riêng nhóm thu nhập trung bình có độ nhạy cao nhất, còn ở nhóm thu nhập cao thì biến động GDP ngắn hạn gần như không tạo ra thay đổi.

---

### Slide 18. Q3 – Kiểm tra độ vững (D6), Khủng hoảng điển hình & Giới hạn
- **Người trình bày:** TV2 (Đăng) · *30 giây*
- **Bố cục:** Trái (58%): Biểu đồ chuỗi thời gian các nước khủng hoảng; Phải (42%): 3 kết luận độ vững.
- **Nội dung trên slide:**
  - **Độ trễ 2 năm (`lag-2`, 2,028 cặp, 94 nước):** $r = -0.0737$, độ dốc **−0.0771** (mạnh hơn nhẹ nhưng vẫn yếu).
  - **Loại bỏ cú sốc cực đoan ($|\%\Delta \text{GDP}| > 20\%$, còn 1,828 cặp):** $r = -0.0129$ — tín hiệu gần như biến mất.
  - **Hàm ý:** Tín hiệu yếu quan sát được có thể đến từ một số ít năm sốc GDP cực đoan (hình Q3 đánh dấu mốc khủng hoảng 1997 và 2008, nhưng hai mốc này chưa được kiểm định riêng); tăng trưởng kinh tế thường nhật không tự động làm giảm tự tử.
  - **Giới hạn:** Dữ liệu là GDP danh nghĩa theo USD hiện hành, chịu ảnh hưởng tỷ giá và lạm phát.
- **Hình ảnh (từ repo):** `data/processed/tv2_q3_crisis.png`
- **Gợi ý lời nói:** Khi bỏ các năm khủng hoảng cực đoan trên 20%, hệ số tương quan gần như về 0. Điều này cho thấy chính sách an sinh nên tập trung ứng phó các cú sốc khủng hoảng thay vì chỉ trông chờ vào tăng trưởng GDP đều đặn.

---

### Slide 19. Q4 – Già hóa dân số: Chuẩn hóa tuổi (ASR) & Phân rã Kitagawa
- **Người trình bày:** TV2 (Đăng) · *30 giây*
- **Bố cục:** Trên: Câu hỏi & phạm vi mẫu; Dưới: 2 hộp phương pháp (WHO ASR & Kitagawa).
- **Nội dung trên slide:**
  - **Câu hỏi:** Giữa 1995–2000 và 2010–2015, sự già hóa dân số đã che lấp bao nhiêu phần mức giảm tỷ lệ tự tử?
  - **Phạm vi mẫu đồng nhất (D2, D4):** Giữ đúng **49 quốc gia** có đủ cả **12 năm** (6 năm mỗi giai đoạn, **7,056 dòng**).
  - **Chuẩn hóa trực tiếp theo tuổi (WHO ASR – D3):** Quy đổi dân số chuẩn **WHO 2000–2025** về đúng 6 nhóm tuổi từ `5+` (khớp dải tuổi dataset).
  - **Phân rã Kitagawa:** Tách chính xác $\Delta \text{Crude Rate} = \text{Hiệu ứng cơ cấu tuổi} + \text{Hiệu ứng rủi ro theo tuổi}$.
- **Hình ảnh:** Không cần ảnh từ repo (khung công thức trực quan).
- **Gợi ý lời nói:** Sang Q4, vì người lớn tuổi vốn có tỷ lệ tự tử cao hơn, nên dân số già đi có thể kéo tỷ lệ chung tăng lên. Tôi giữ đúng 49 nước có đủ dữ liệu hai giai đoạn để tính WHO ASR và phân rã Kitagawa.

---

### Slide 20. Q4 – Kết quả: WHO ASR giảm nhanh hơn Tỷ lệ thô khoảng 25%
- **Người trình bày:** TV2 (Đăng) · *30 giây*
- **Bố cục:** Trái (62%): Biểu đồ so sánh Thô vs ASR; Phải (38%): 2 thẻ số nổi bật.
- **Nội dung trên slide:**
  - **Tỷ lệ thô (Crude Rate):** **14.515 → 12.428 ca/100k** (**−2.087**).
  - **Tỷ lệ chuẩn hóa WHO (ASR):** **13.858 → 11.252 ca/100k** (**−2.607**).
  - **So sánh:** Sau khi loại bỏ yếu tố già hóa, tốc độ giảm thực chất **mạnh hơn ~25%** so với con số tỷ lệ thô thường thấy.
- **Hình ảnh (từ repo):** `data/processed/tv2_q4_asr.png`
- **Gợi ý lời nói:** Trên cùng 49 quốc gia, tỷ lệ thô chỉ giảm 2.09 ca, nhưng tỷ lệ chuẩn hóa theo tuổi WHO giảm tới 2.61 ca — mạnh hơn khoảng 25%.

---

### Slide 21. Q4 – Phân rã Kitagawa: Già hóa triệt tiêu 38.75% cải thiện thực chất
- **Người trình bày:** TV2 (Đăng) · *40 giây*
- **Bố cục:** Trái (60%): Biểu đồ dịch chuyển cơ cấu tuổi & phân rã; Phải (40%): Đẳng thức Kitagawa.
- **Nội dung trên slide:**
  - **Đẳng thức phân rã Kitagawa (kiểm chứng khớp tuyệt đối):**
    - Hiệu ứng rủi ro riêng theo từng nhóm tuổi: **−2.896 ca/100k** *(cải thiện thực chất)*
    - Hiệu ứng cơ cấu tuổi (già hóa dân số): **+0.809 ca/100k** *(kéo tăng cơ học)*
    - **Tổng thay đổi tỷ lệ thô:** $+0.809 - 2.896 =$ **−2.087 ca/100k**
  - **Tỷ lệ bị che lấp:** Già hóa dân số đã triệt tiêu **38.75%** thành quả giảm rủi ro theo tuổi.
  - **Dịch chuyển dân số:** Tỷ trọng nhóm `55+` tăng **+4.61 điểm %** (`55–74`: 16.70% → 19.62%; `75+`: 4.79% → 6.48%).
- **Hình ảnh (từ repo):** `data/processed/tv2_q4_age.png`
- **Gợi ý lời nói:** Phân rã Kitagawa cho con số rất thuyết phục: nỗ lực giảm rủi ro ở từng nhóm tuổi thực tế giúp giảm 2.90 ca, nhưng riêng việc dân số già đi đã kéo ngược lên 0.81 ca, che mất gần 39% thành quả.

---

### Slide 22. Q4 – Kiểm tra độ vững (D6) & Hàm ý báo cáo dịch tễ
- **Người trình bày:** TV2 (Đăng) · *25 giây*
- **Bố cục:** 3 gạch đầu dòng ngắn + 1 khung hàm ý nổi bật.
- **Nội dung trên slide:**
  - **Kiểm tra độ vững (đổi bộ trọng số):** Dùng dân số trung bình của chính mẫu làm chuẩn: **14.654 → 11.843** (**−2.810**), kết luận ASR giảm mạnh hơn tỷ lệ thô hoàn toàn không đổi.
  - **Ví dụ điển hình già hóa nhanh:** **Nhật Bản** (nhóm `55+` tăng **+10.26 điểm %**), **Singapore** (tăng **+9.15 điểm %**).
  - **Hàm ý:** Cơ quan y tế quốc gia cần công bố **ASR song song với tỷ lệ thô** để đánh giá đúng hiệu quả can thiệp.
  - **Giới hạn:** Gộp chung hai giới tính; phạm vi 49 quốc gia đủ dữ liệu.
- **Hình ảnh:** Không cần ảnh thêm (hoặc tái sử dụng bảng tóm tắt Q4).
- **Gợi ý lời nói:** Khi đổi sang bộ trọng số nội tại của mẫu, kết luận vẫn giữ vững. Vì vậy báo cáo quốc gia nên luôn đi kèm ASR. Tiếp theo mời bạn Kiên trình bày Q5 và Q6.

---

# PHẦN 4: CÂU HỎI 5 & CÂU HỎI 6 (SLIDE 23–32 · TV3: KIÊN · 4 PHÚT 30 GIÂY)

### Slide 23. Q5 – Cơ chế thiếu dữ liệu HDI: Tách rõ 2 nguồn thiếu (D2)
- **Người trình bày:** TV3 (Kiên) · *40 giây*
- **Bố cục:** Trái (60%): Heatmap ma trận thiếu HDI; Phải (40%): Phân tách 69.94%.
- **Nội dung trên slide:**
  - **Câu hỏi:** Nếu chỉ giữ các dòng có HDI (*complete-case*), ước lượng tỷ lệ tự tử bị lệch bao nhiêu và nặng nhất ở nhóm nào?
  - **Phân tách 69.94% dữ liệu thiếu thành 2 tầng:**
    1. **Thiếu theo năm (66.46%):** UNDP chỉ ghi nhận HDI ở đúng **10 năm mốc** (`1985, 1990, 1995, 2000, 2005, 2010–2014`).
    2. **Thiếu theo quốc gia (3.30%):** Ngay trong 10 năm đó vẫn còn **76 / 773** cặp nước–năm bị thiếu.
  - **Phạm vi phân tích chính:** Tập trung đúng **10 năm có HDI (9,276 dòng)** để tách bạch ảnh hưởng của việc thiếu theo quốc gia.
- **Hình ảnh (từ repo):** `data/processed/tv3_q5_fig1_hdi_matrix.png`
- **Gợi ý lời nói:** Ở Q5, thay vì gom chung 70% thiếu HDI là một khối, tôi tách rõ 66.46% là do lịch đo của UNDP, còn 3.30% là thiếu thực sự theo quốc gia ngay trong 10 năm có công bố.

---

### Slide 24. Q5 – Ghép dữ liệu vùng miền World Bank (D1) & Phân bố thiếu HDI
- **Người trình bày:** TV3 (Kiên) · *30 giây*
- **Bố cục:** Trái (60%): Biểu đồ thiếu theo khu vực; Phải (40%): Kết quả ghép D1.
- **Nội dung trên slide:**
  - **Ghép bảng ngoài (D1):** Ghép `country_region.csv` (World Bank) vào dataset WHO; chuẩn hóa **11 tên nước không khớp** (vd: `Republic of Korea`, `Czech Republic`, `Macau`...), bảo toàn nguyên vẹn **27,660 dòng** (sau khi bỏ 2016).
  - **Khu vực thiếu HDI cao nhất (trong 10 năm mốc):** **Đông Á & Thái Bình Dương (21.2%)** và **Mỹ Latinh & Caribe (15.6%)**.
  - **9 quốc gia không bao giờ có HDI**, đáng chú ý nhất có **Nga** và **Hàn Quốc** — hai nước có tỷ lệ tự tử rất cao.
- **Hình ảnh (từ repo):** `data/processed/tv3_q5_fig2_missing_by_region.png`
- **Gợi ý lời nói:** Khi ghép thêm bảng vùng World Bank, có 9 nước không có HDI ở bất kỳ năm nào, trong đó nổi bật nhất là Nga và Hàn Quốc.

---

### Slide 25. Q5 – Mức sai lệch ước lượng của Complete-case Analysis (D3, D4)
- **Người trình bày:** TV3 (Kiên) · *45 giây*
- **Bố cục:** Trái (58%): Biểu đồ so sánh Bias theo tuổi; Phải (42%): Các con số lệch chính.
- **Nội dung trên slide:**
  - **Toàn tập 10 năm:** Mọi dòng **12.68** → *Complete-case* **11.13 ca/100k** → **Bias% = −12.24%** (KTC 95% cluster bootstrap: **`[−29.07%, +0.18%]`**).
  - **Nguyên nhân trực tiếp:** Nhóm thiếu HDI có tỷ lệ gộp tới **25.93 ca/100k** — **gấp hơn 2 lần** nhóm có HDI (`11.13`).
  - **Phân tầng chi tiết (D4):**
    - **Theo tuổi:** Lệch nặng nhất ở `25–34` (**−15.58%**) và `35–54` (**−12.93%**).
    - **Theo khu vực:** **Châu Âu & Trung Á** tụt mạnh **−17.02%**; Bắc Mỹ, Nam Á, MENA là `0.00%`.
    - **Theo giới:** Nam **−13.29%** vs Nữ **−9.52%**.
- **Hình ảnh (từ repo):** `data/processed/tv3_q5_fig3_bias_by_age.png`
- **Gợi ý lời nói:** Việc xóa các dòng thiếu HDI kéo tỷ lệ chung tụt hơn 12%, riêng Châu Âu & Trung Á tụt tới 17% do nhóm thiếu HDI có tỷ lệ tự tử cao gấp đôi.

---

### Slide 26. Q5 – Kiểm định thống kê cấp nước–năm: Vì sao $p$-value lớn? (D5)
- **Người trình bày:** TV3 (Kiên) · *30 giây*
- **Bố cục:** 2 cột so sánh: Trái là Kiểm định không trọng số; Phải là Tỷ lệ có trọng số dân số.
- **Nội dung trên slide:**
  - **Kiểm định hai mẫu (cấp cặp nước–năm):** Mann-Whitney U (**$p = 0.4306$**), Kolmogorov-Smirnov (**$p = 0.2639$**).
  - **Trung vị cấp nước–năm:** Nhóm thiếu HDI là **8.53** (76 cặp) vs nhóm có HDI là **10.35** (697 cặp).
  - **Giải mã sự khác biệt (không hề mâu thuẫn):**
    - Kiểm định coi mỗi cặp nước–năm có trọng số **bằng nhau** (San Marino ngang hàng Nga).
    - `Bias% = −12.24%` có **trọng số dân số**, nên một nước đông dân và tỷ lệ rất cao như Nga kéo lệch toàn bộ ước lượng gộp.
  - **Cảnh báo:** $p$-value lớn ở cấp nước–năm **không đồng nghĩa** dữ liệu thiếu hoàn toàn ngẫu nhiên (MCAR).
- **Hình ảnh:** Không cần ảnh từ repo (bảng đối chiếu 2 cột rõ nét).
- **Gợi ý lời nói:** Đây là điểm rất đáng lưu ý: kiểm định phi tham số cho p lớn vì coi mọi nước ngang nhau, nhưng khi tính đúng theo trọng số dân số thì độ lệch vẫn rất rõ do vai trò của Nga.

---

### Slide 27. Q5 – Kiểm tra độ vững (D6): Riêng Nga chiếm ~76% độ lệch
- **Người trình bày:** TV3 (Kiên) · *40 giây*
- **Bố cục:** Trái (55%): Biểu đồ độ vững; Phải (45%): Bảng 5 kịch bản.
- **Nội dung trên slide:**

| Kịch bản kiểm tra | Số nước | Bias% |
| :--- | :---: | :---: |
| Chính (tỷ lệ gộp toàn tập) | 99 | **−12.24%** |
| **Bỏ riêng Nga** | 98 | **−2.91%** |
| Bỏ 9 nước không bao giờ có HDI | 90 | **−0.03%** |
| Chỉ giữ nước độ phủ HDI > 80% | 78 | −0.02% |
| Đổi sang trung vị nước–năm | 99 | **+2.88%** *(đổi dấu)* |

  - **Phát hiện nổi bật:** Chỉ riêng việc **Nga thiếu toàn bộ 10 năm HDI** đã tạo ra **~76% tổng sai lệch**.
- **Hình ảnh (từ repo):** `data/processed/tv3_q5_fig4_robustness.png`
- **Gợi ý lời nói:** Thử loại riêng Nga ra khỏi mẫu, độ lệch lập tức giảm từ −12.24% xuống chỉ còn −2.91%. Thậm chí đổi sang trung vị thì độ lệch còn đảo dấu thành +2.88%.

---

### Slide 28. Q5 – Hàm ý xử lý dữ liệu khuyết thiếu
- **Người trình bày:** TV3 (Kiên) · *25 giây*
- **Bố cục:** 3 khuyến nghị hành động rõ ràng.
- **Nội dung trên slide:**
  - **Không nên xóa bỏ dòng thiếu HDI mặc định:** Sẽ đánh giá thấp tỷ lệ tự tử, đặc biệt tại Châu Âu & Trung Á và nhóm tuổi `25–34`.
  - **Giải pháp thực tế:** Ghép bổ sung chuỗi HDI đầy đủ trực tiếp từ UNDP và báo cáo song song hai kịch bản; nếu không có sẵn, có thể dùng **`log(gdp_per_capita)` thay thế** (tương quan rất mạnh với HDI: **$r = 0.913$**).
  - **Chuyển tiếp sang Q6:** Cũng vì độ phủ HDI chênh lệch cực lớn giữa Train (`15.8%`) và Test (`95.7%`), nhóm loại bỏ HDI khỏi mô hình dự báo Q6.
- **Hình ảnh:** Không cần ảnh từ repo.
- **Gợi ý lời nói:** Do đó, ta không nên dùng complete-case với HDI mà nên thay bằng log GDP/người có tương quan 0.913, đồng thời loại HDI khỏi bài toán dự báo Q6 sau đây.

---

### Slide 29. Q6 (Machine Learning) – Thiết kế bài toán & Chống rò rỉ dữ liệu
- **Người trình bày:** TV3 (Kiên) · *40 giây*
- **Bố cục:** Sơ đồ trục thời gian Train (1990–2010) | Test (2011–2015) + Danh sách đặc trưng.
- **Nội dung trên slide:**
  - **Bài toán:** Dự báo tỷ lệ tự tử năm **$t+1$** cho từng nhóm `(country, sex, age)` chỉ từ thông tin sẵn có đến hết năm $t$.
  - **Chống đứt gãy & chống rò rỉ tuyệt đối:**
    - Ghép đúng 3 năm liên tiếp `(t−1, t, t+1)` bằng khóa năm lịch (tránh **684 lần đứt gãy** ở 39 nước).
    - **Loại bỏ 100%** mọi biến thuộc năm $t+1$.
    - **Time-based split (không chia ngẫu nhiên):** Train `1990–2010` (**18,108 mẫu, 92 nước**) | Test `2011–2015` (**4,428 mẫu, 85 nước**).
  - **Đặc trưng trong Pipeline:** `country`, `sex`, `age`, `rate_t`, `rate_prev`, `delta_rate`, `log_population_t`, `log_gdp_per_capita_t`.
  - **Xử lý nước mới ở Test:** `OneHotEncoder(handle_unknown='ignore')` cho **Nicaragua** và **Turkey**.
- **Hình ảnh:** Sơ đồ trục thời gian Train/Test & khung `scikit-learn Pipeline`.
- **Gợi ý lời nói:** Ở Q6, toàn bộ quy trình tiền xử lý được đóng gói trong Pipeline, chia tập nghiêm ngặt theo năm đích và ghép đúng năm lịch để loại bỏ hoàn toàn nguy cơ rò rỉ dữ liệu tương lai.

---

### Slide 30. Q6 – Baseline Persistence & Lựa chọn mô hình qua TimeSeriesSplit CV
- **Người trình bày:** TV3 (Kiên) · *40 giây*
- **Bố cục:** Trái: Giải thích Baseline & mục tiêu dự báo hiệu số $\Delta$; Phải: Bảng kết quả CV 5-fold.
- **Nội dung trên slide:**
  - **Trivial Baseline (Persistence):** Lấy tỷ lệ năm $t$ dự báo năm $t+1$ ($\hat{y}_{t+1} = y_t$); độ tự tương quan trên Train đạt **$r = 0.930$**.
  - **Sáng kiến đặt biến đích:** Thay vì dự báo thẳng mức $y_{t+1}$, thử dự báo **mức thay đổi** $\Delta = y_{t+1} - y_t$ (giúp mô hình không học vẹt $y_t$).
  - **Kết quả CV 5-fold theo thời gian (chỉ trên Train):**

| Cấu hình mô hình | MAE CV | Số fold thắng Baseline |
| :--- | :---: | :---: |
| **Random Forest (dự báo mức thay đổi $\Delta$)** | **2.712** | **5 / 5** |
| Ridge Regression (dự báo mức thay đổi $\Delta$) | 2.716 | 5 / 5 |
| Random Forest (dự báo trực tiếp $y_{t+1}$) | 2.771 | 4 / 5 |
| Ridge Regression (dự báo trực tiếp $y_{t+1}$) | 2.812 | 4 / 5 |
| Persistence (Baseline) | 2.867 | — |

- **Hình ảnh:** Không cần ảnh từ repo (bảng CV nổi bật dòng thắng cuộc).
- **Gợi ý lời nói:** Vì tỷ lệ hai năm liền kề tương quan tới 0.93, việc chuyển mục tiêu sang dự báo mức thay đổi giúp cả Ridge và Random Forest thắng Persistence trên cả 5 fold kiểm định chéo.

---

### Slide 31. Q6 – Đánh giá trên tập Test (Đúng 1 lần duy nhất)
- **Người trình bày:** TV3 (Kiên) · *40 giây*
- **Bố cục:** Trái (58%): Biểu đồ Actual vs Predicted; Phải (42%): Bảng kết quả Test.
- **Nội dung trên slide:**

| Mô hình (Test 2011–2015, $n = 4,428$) | MAE (ca/100k) | RMSE (ca/100k) |
| :--- | :---: | :---: |
| Persistence (Baseline) | 2.213 | 5.844 |
| **Random Forest (dự báo mức thay đổi)** | **2.065** | **4.848** |
| **Mức cải thiện so với Baseline** | **+6.68%** | **+17.04%** |

  - **Lý do chọn MAE là metric chính:** Cùng đơn vị ca/100k dân, dễ diễn giải trực tiếp cho cơ quan y tế và không bị chi phối quá mức bởi vài quốc gia dân số siêu nhỏ như RMSE.
- **Hình ảnh (từ repo):** `data/processed/tv3_q6_fig1_actual_vs_pred.png`
- **Gợi ý lời nói:** Đánh giá duy nhất một lần trên tập Test gồm 4,428 mẫu, Random Forest dự báo mức thay đổi giảm được 6.68% MAE và tới 17.04% RMSE so với mốc giữ nguyên năm trước.

---

### Slide 32. Q6 – Phân tích lỗi (Error Analysis) & Giải thích mô hình (XAI)
- **Người trình bày:** TV3 (Kiên) · *45 giây*
- **Bố cục:** Trên: 2 biểu đồ đặt song song; Dưới: 3 phát hiện cốt lõi.
- **Nội dung trên slide:**
  - **Mô hình thắng mạnh ở nhóm rủi ro cao, nhưng kém ở nhóm thấp:**
    - Tỷ lệ cao (`> 30`, $n=437$): MAE **6.916 → 5.705 (+17.52%)**
    - Tỷ lệ trung bình (`5–30`, $n=1,864$): **2.488 → 2.215 (+10.96%)**
    - Tỷ lệ thấp (`< 5`, $n=2,127$): **1.005 → 1.185 (−17.91%, kém baseline)**
  - **Nguồn sai số cực đại:** Các phân nhóm dân số siêu nhỏ (vd: Suriname nam `75+`: `187.06 → 18.28`; Saint Vincent nam `75+`: `0 → 69.44` chỉ vì thêm 1 ca).
  - **Permutation Importance (XAI):** `rate_t` áp đảo (**+11.18 MAE** khi xáo trộn), `delta_rate` **+0.47**; GDP gần như không đóng góp (**+0.009**), phù hợp với kết quả Q3 (Q6 dùng mức GDP, Q3 dùng biến động GDP).
- **Hình ảnh (từ repo):**
  - Trái: `data/processed/tv3_q6_fig2_error_breakdown.png`
  - Phải: `data/processed/tv3_q6_fig3_permutation_importance.png`
- **Gợi ý lời nói:** Phân tích lỗi chỉ ra ứng dụng thực tế rất rõ: chỉ nên dùng mô hình cho nhóm rủi ro trung bình–cao, còn nhóm tỷ lệ thấp nên giữ baseline. Đồng thời GDP hầu như không đóng góp dự báo ngắn hạn, phù hợp với kết quả Q3.

---

# PHẦN 5: TỔNG KẾT (SLIDE 33–35 · TV1: HUY · 1 PHÚT 15 GIÂY)

### Slide 33. Năm phát hiện cốt lõi xuyên suốt đồ án
- **Người trình bày:** TV1 (Huy) · *40 giây*
- **Bố cục:** 5 thẻ ngang đánh số 1–5, mỗi thẻ in đậm 1 con số trọng tâm.
- **Nội dung trên slide:**
  1. **Q1 (Bẫy chọn mẫu):** Số liệu thô phóng đại mức giảm toàn cầu **hơn gấp đôi** (**−12.96%** vs **−6.18%** trên 34 nước cố định).
  2. **Q2 (Nghịch lý giới–tuổi):** Chênh lệch tuyệt đối lớn nhất ở **`75+` (+28.35)**, nhưng tỷ số tương đối lớn nhất ở **`25–34` (4.19–4.41×)**.
  3. **Q3 (Kinh tế ngắn hạn):** Biến động GDP danh nghĩa hằng năm gần như không tương quan với biến động tỷ lệ (**$r = -0.0289$**).
  4. **Q4 (Già hóa dân số):** Già hóa làm tăng cơ học **+0.809 ca/100k**, che lấp **38.75%** mức giảm rủi ro thực chất theo tuổi (**−2.896**).
  5. **Q5 & Q6 (Dữ liệu thiếu & Dự báo):** Xóa dòng thiếu HDI kéo tỷ lệ tụt **−12.24%** (chủ yếu do Nga); mô hình ML vượt Persistence **6.68% MAE** và phát huy mạnh nhất ở nhóm rủi ro cao (`+17.52%`).
- **Hình ảnh:** Không cần ảnh từ repo (Infographic 5 điểm nhấn).
- **Gợi ý lời nói:** Gom cả 6 câu hỏi lại thành một thông điệp thống nhất: muốn ra quyết định y tế đúng, phải cố định mẫu so sánh, chuẩn hóa cấu trúc tuổi, kiểm soát dữ liệu thiếu và chọn đúng phân nhóm để dự báo.

---

### Slide 34. Giới hạn nghiên cứu & Hướng mở rộng
- **Người trình bày:** TV1 (Huy) · *30 giây*
- **Bố cục:** 2 cột đối xứng: Giới hạn (Trái) → Hướng mở rộng tương ứng (Phải).
- **Nội dung trên slide:**
  - **Giới hạn chính:**
    - Độ phủ địa lý lệch: thiếu nghiêm trọng châu Phi và nhiều nước thu nhập thấp.
    - Biến kinh tế là GDP danh nghĩa (chưa điều chỉnh lạm phát/tỷ giá); dữ liệu dừng ở năm 2015.
    - Dữ liệu tổng hợp cấp nhóm, chưa có đặc trưng cá nhân (bệnh lý tâm thần, thất nghiệp, tiếp cận y tế).
  - **Hướng mở rộng tương lai:**
    - Dùng GDP thực theo sức mua (**PPP**) và ghép chuỗi **HDI đầy đủ** từ UNDP.
    - Cập nhật dữ liệu giai đoạn **2016–2024** (đánh giá thêm tác động hậu COVID-19).
    - Mở rộng mô hình **Panel Fixed-Effects** và dự báo chuỗi thời gian đa bước ($t+2, t+3$).
- **Hình ảnh:** Không cần ảnh từ repo.
- **Gợi ý lời nói:** Nhóm cũng nhìn nhận thẳng các giới hạn của dữ liệu thứ cấp và đề xuất 3 hướng mở rộng khả thi nhất cho các nghiên cứu tiếp theo.

---

### Slide 35. Cảm ơn & Thông tin tái lập đồ án
- **Người trình bày:** TV1 (Huy) · *5 giây*
- **Bố cục:** Tối giản, lời cảm ơn ở giữa, khung thông tin tái lập ở dưới.
- **Nội dung trên slide:**
  - **Cảm ơn thầy và các bạn đã lắng nghe!**
  - **Sẵn sàng cho phần Hỏi & Đáp (Q&A)**
  - **Tái lập 100% dự án:**
    - Repository GitHub: `24122039Kien/HCMUS_HKD_program_for_data_scientists`
    - Môi trường: `conda env create -f environment.yml` → Chạy tuần tự `01` → `02` → `03` (*Restart & Run All*)
    - Minh bạch AI: Chi tiết đầy đủ theo từng thành viên tại `LLM_USAGE.md`
- **Hình ảnh:** *(Tùy chọn: Mã QR dẫn tới link GitHub repo).*
- **Gợi ý lời nói:** Xin cảm ơn thầy và các bạn đã lắng nghe. Nhóm rất mong nhận được câu hỏi và góp ý ạ.

---

# PHẦN 6: SLIDE DỰ PHÒNG CHO HỎI ĐÁP (SLIDE 36–38 · CHỈ MỞ KHI ĐƯỢC HỎI)

### Slide 36. [Dự phòng Q5] Vì sao loại bỏ riêng Nga lại làm tỷ lệ giảm mạnh?
- **Người trình bày:** TV3 (Kiên)
- **Nội dung trên slide:**
  - Trong 10 năm mốc có HDI, **Nga chiếm 7.1% tổng dân số** nhưng chiếm tới **16.0% tổng số ca tự tử** (tỷ lệ gộp của Nga trong 10 năm này là `28.7 ca/100k`; số `32.78` là tỷ lệ trên toàn bộ dữ liệu ở phần EDA).
  - Khi bỏ riêng Nga: tỷ lệ gộp tụt từ **12.68 → 11.46 ca/100k** (`Bias%` giảm từ `−12.24%` xuống `−2.91%`), trong khi trung vị cấp nước–năm hầu như không đổi (**10.06 → 9.84**).
  - Kết luận: Độ lệch lớn ở phép gộp theo dân số bị chi phối mạnh bởi một vài quốc gia có trọng số lớn bị thiếu toàn chuỗi HDI.
- **Hình ảnh (từ repo):** `data/processed/tv3_q5_fig4_robustness.png` *(tham chiếu nhanh nếu cần)*.

---

### Slide 37. [Dự phòng Q6] Vì sao dự báo mức thay đổi $\Delta$ thắng dự báo trực tiếp?
- **Người trình bày:** TV3 (Kiên)
- **Nội dung trên slide:**
  - Mức nền năm trước đã nằm trọn trong `rate_t` ($r = 0.930$); chuyển đích sang $\Delta = y_{t+1} - y_t$ giúp mô hình tập trung học phần nhiễu/xu hướng nhỏ quanh 0 thay vì học lại hàm đồng nhất.
  - **Bằng chứng từ Ridge:** Siêu tham số tối ưu chọn **`alpha = 10,000`** (điều chuẩn rất mạnh), xác nhận phần lớn biến động ngắn hạn giữa hai năm liền kề mang tính nhiễu cao.
  - **Cấu hình Random Forest tốt nhất:** `max_depth=None`, `max_features=0.3`, `min_samples_leaf=20`.
- **Hình ảnh:** Không cần ảnh thêm.

---

### Slide 38. [Dự phòng chung] Kiểm soát chất lượng & Tính tái lập (Reproducibility)
- **Người trình bày:** Bất kỳ thành viên nào (TV1 / TV2 / TV3)
- **Nội dung trên slide:**
  - **Minh bạch biến đổi dữ liệu:** Mọi bước lọc, gộp, ghép đều gọi `check_row_count()` in số dòng trước/sau.
  - **Tái lập độc lập (đã kiểm chứng trên Windows):** Cài mới từ `environment.yml`, chạy *Restart & Run All* trọn **74 ô code** của 3 notebook chính (30 + 32 + 12) (khớp MAE Q6 đến 3 chữ số thập phân).
  - **Quản trị nhóm & Liêm chính học thuật:** Làm việc trên nhánh Git riêng (`feature/*`, `docs/*`), rà soát chéo trước khi merge vào `main`, khai báo đầy đủ phiên dùng AI theo từng thành viên tại `LLM_USAGE.md`.
- **Hình ảnh:** Không cần ảnh thêm.
