# Marketing A/B Testing

Mình phân tích một thí nghiệm A/B của chiến dịch marketing: so sánh nhóm xem quảng cáo (ad) với nhóm đối chứng xem thông báo công cộng (psa), để xem quảng cáo có thật sự giúp tăng mua hàng không, và nên chạy vào lúc nào.

**Công cụ:** Python (pandas, matplotlib, scipy) trên Google Colab

**Dữ liệu:** [Kaggle — Marketing A/B Testing](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing) (588.101 người dùng, 7 cột ban đầu).

## Câu hỏi nghiệp vụ

Công ty đang chạy quảng cáo và muốn biết tiền bỏ ra có hiệu quả không. Trong thí nghiệm:

- Nhóm **ad** (96% người dùng) được xem quảng cáo.
- Nhóm **psa** (4% người dùng) chỉ xem thông báo công cộng, đóng vai trò nhóm đối chứng.

Tỷ lệ mua của nhóm ad cao hơn nhóm psa, nhưng chưa chắc đã do quảng cáo: cũng có thể chỉ là may rủi. Ngoài ra, nếu tiếp tục chạy thì nên dồn ngân sách vào ngày nào, khung giờ nào, và cho mỗi khách xem khoảng bao nhiêu lần.

## Dữ liệu

Bộ dữ liệu có **588.101 người dùng** và 7 cột ban đầu (kể cả cột chỉ số `Unnamed: 0` bị thừa). Các cột dùng để phân tích:

| Cột | Ý nghĩa |
|---|---|
| `user_id` | Mã người dùng |
| `test_group` | Nhóm thử nghiệm: `ad` (xem quảng cáo) hoặc `psa` (xem thông báo công cộng) |
| `converted` | Đã mua hàng hay chưa (`True` / `False`) |
| `total_ads` | Tổng số lần đã xem quảng cáo hoặc thông báo |
| `most_ads_day` | Ngày trong tuần thấy nhiều quảng cáo nhất |
| `most_ads_hour` | Khung giờ thấy nhiều quảng cáo nhất (0–23) |

## Quy trình

1. **Làm sạch** (`notebooks/01_Cleaning.ipynb`): bỏ cột `Unnamed: 0`, đổi tên cột có khoảng trắng thành gạch dưới (ví dụ `test group` → `test_group`), kiểm tra không có `user_id` trùng và không thiếu dữ liệu. `total_ads` có giá trị rất lớn (tối đa 2.065 lần) nhưng đây là hành vi xem quảng cáo thật nên mình giữ lại. Xuất `data/marketing_AB_clean.csv` (588.101 dòng, 6 cột).
2. **EDA** (`notebooks/02_EDA.ipynb`): so sánh tỷ lệ mua giữa hai nhóm, rồi xem tỷ lệ mua theo ngày, theo giờ và theo số quảng cáo đã xem (chỉ trên nhóm ad).
3. **Kiểm định Chi-square** (`notebooks/03_AB_Test.ipynb`): kiểm tra xem chênh lệch tỷ lệ mua giữa ad và psa là khác biệt thật hay chỉ do ngẫu nhiên.

## Kết quả chính

Nhóm ad có tỷ lệ mua **2,55%**, nhóm psa **1,79%**. Quảng cáo giúp tăng **43,09%** (lift) so với nhóm đối chứng.

| Nhóm | Tỷ lệ mua |
|---|---|
| ad | 2,55% |
| psa | 1,79% |
| Lift | 43,09% |

![Tỷ lệ mua theo nhóm](images/conversion_by_group.png)

**Kiểm định Chi-square:** Chi-square = 54,01, p-value ≈ 1,99×10⁻¹³ < 0,05. Mình bác bỏ H0 (giả thuyết “quảng cáo không ảnh hưởng tới tỷ lệ mua”). Chênh lệch này là thật, không phải do may mắn.

**Theo ngày** (chỉ nhóm ad): thứ Hai cao nhất (khoảng 3,3%), thứ Ba khoảng 3,0%, thứ Bảy thấp nhất (khoảng 2,1%).

![Tỷ lệ mua theo ngày](images/conversion_by_day.png)

**Theo giờ:** thấp nhất lúc 2–3 giờ sáng (khoảng 0,8–1%), sau đó tăng dần. Đỉnh vào 15–16 giờ chiều (khoảng 3,1%) và 20–21 giờ tối (khoảng 3%).

![Tỷ lệ mua theo giờ](images/conversion_by_hour.png)

**Theo số quảng cáo đã xem:** xem 1–10 lần thì tỷ lệ mua dưới 0,5%. Tỷ lệ tăng mạnh khi xem nhiều hơn, cao nhất khoảng 17,7% ở nhóm 101–200 lần, rồi giảm nhẹ còn khoảng 15,6% ở nhóm trên 200 lần.

Lưu ý: đây là **tương quan**, chưa chắc là nhân quả. Có thể những người vốn đã thích sản phẩm thì mới lướt nhiều và thấy nhiều quảng cáo hơn.

![Tỷ lệ mua theo số quảng cáo đã xem](images/conversion_by_ads_group.png)

## Đề xuất

- Tiếp tục chạy chiến dịch quảng cáo, vì kiểm định cho thấy hiệu quả là thật.
- Tập trung ngân sách vào **thứ Hai và thứ Ba**, khung giờ **15–16h** và **20–21h**.
- Cho mỗi khách xem khoảng **101–200 lần** là mức hiệu quả nhất; xem quá 200 lần thì tỷ lệ mua hơi giảm.
- Giảm hoặc cắt bớt khung giờ khuya **0–4h**, vì tỷ lệ mua rất thấp.

## Cấu trúc project

| File | Nội dung |
|---|---|
| `notebooks/01_Cleaning.ipynb` | Làm sạch dữ liệu, xuất file CSV sạch |
| `notebooks/02_EDA.ipynb` | Khám phá tỷ lệ mua theo nhóm, ngày, giờ và số lần xem quảng cáo |
| `notebooks/03_AB_Test.ipynb` | Kiểm định Chi-square và kết luận |
| `data/marketing_AB_clean.csv` | Dữ liệu đã làm sạch (588.101 dòng) |
| `images/` | Các biểu đồ dùng trong README |
| `requirements.txt` | Thư viện Python cần cài |

Dữ liệu gốc lấy từ [Kaggle — Marketing A/B Testing](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing) (file `marketing_AB.csv`). File sạch đã có sẵn trong thư mục `data/`.

## Cách chạy

1. Cài thư viện: `pip install -r requirements.txt`
2. Mở các notebook trên Google Colab hoặc Jupyter, chạy lần lượt từ 01 đến 03.
3. Notebook làm sạch đọc file gốc `marketing_AB.csv` (tải từ Kaggle). Hai notebook sau đọc `marketing_AB_clean.csv` — có thể copy file từ thư mục `data/` vào cùng thư mục với notebook, hoặc sửa đường dẫn thành `../data/marketing_AB_clean.csv`.

## Tác giả

Nguyễn Thị Tường Vi — [GitHub](https://github.com/nguyenthituongvi-1596)
