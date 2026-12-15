# Phân tích khả năng tiếp cận bệnh viện theo kịch bản KB1 và KB2

Repository chứa quy trình xử lý, phân tích không gian (GIS) và bộ sản phẩm trực quan hóa nhằm so sánh khả năng tiếp cận bệnh viện giữa hai kịch bản **KB1** (trạng thái bình thường) và **KB2** (kịch bản ngập lụt / suy giảm tốc độ di chuyển) ở các ngưỡng thời gian **5 phút**, **10 phút** và **15 phút**, kết hợp đánh giá tác động lên dân số và phân tích chi tiết vùng mất tiếp cận ở ngưỡng **5 phút**.

## Mục tiêu & phạm vi phân tích

* **So sánh hai kịch bản:** Đối chiếu vùng có khả năng tiếp cận bệnh viện giữa **KB1** và **KB2**.
* **Đa ngưỡng thời gian:** Đánh giá tại 3 mốc di chuyển **5 phút (`5p`)**, **10 phút (`10p`)** và **15 phút (`15p`)**.
* **Đánh giá dân số:** Tổng hợp và xuất bảng số liệu dân số theo kịch bản và ngưỡng ra file CSV (`outputs/ket_qua_dan_so_kb1_kb2.csv`).
* **Soi chi tiết ngưỡng 5 phút:** Tập trung nhận diện và trực quan hóa khu vực bị mất khả năng tiếp cận trong 5 phút ở kịch bản **KB2** (`outputs/vung_mat_tiep_can_5p_kb2.png`).
* **Thông tin khu vực / đối tượng (tùy chọn điền thêm):**
  * Khu vực / đối tượng nghiên cứu: *[Điền tên khu vực / bệnh viện cụ thể nếu cần]*

## Cấu trúc thư mục

```text
GIS_TiepCan_BenhVien_NB/
├── data/
│   ├── DanSo_4Quan.tif                 # Raster phân bố dân số khu vực nghiên cứu
│   ├── TiepCan_KB1_5p.gpkg             # Lớp dữ liệu vùng tiếp cận KB1 (ngưỡng 5 phút)
│   └── TiepCan_KB2_5p.gpkg             # Lớp dữ liệu vùng tiếp cận KB2 (ngưỡng 5 phút)
├── outputs/
│   ├── Buffer_KB1_5p.gpkg              # Lớp vùng đệm (buffer) KB1 ngưỡng 5 phút
│   ├── Buffer_KB1_10p.gpkg             # Lớp vùng đệm (buffer) KB1 ngưỡng 10 phút
│   ├── Buffer_KB1_15p.gpkg             # Lớp vùng đệm (buffer) KB1 ngưỡng 15 phút
│   ├── Buffer_KB2_5p.gpkg              # Lớp vùng đệm (buffer) KB2 ngưỡng 5 phút
│   ├── Buffer_KB2_10p.gpkg             # Lớp vùng đệm (buffer) KB2 ngưỡng 10 phút
│   ├── Buffer_KB2_15p.gpkg             # Lớp vùng đệm (buffer) KB2 ngưỡng 15 phút
│   ├── ket_qua_dan_so_kb1_kb2.csv      # Bảng tổng hợp số liệu dân số theo kịch bản & ngưỡng
│   ├── ban_do_cac_kich_ban_kb1_kb2.png # Bản đồ tổng hợp các kịch bản KB1 và KB2
│   ├── bieu_do_so_sanh_kb1_kb2.png     # Biểu đồ so sánh tổng quan giữa KB1 và KB2
│   ├── kb1_5p.png                      # Bản đồ/hình ảnh KB1 ngưỡng 5 phút
│   ├── kb1_10p.png                     # Bản đồ/hình ảnh KB1 ngưỡng 10 phút
│   ├── kb1_15p.png                     # Bản đồ/hình ảnh KB1 ngưỡng 15 phút
│   ├── kb2_5p.png                      # Bản đồ/hình ảnh KB2 ngưỡng 5 phút
│   ├── kb2_10p.png                     # Bản đồ/hình ảnh KB2 ngưỡng 10 phút
│   ├── kb2_15p.png                     # Bản đồ/hình ảnh KB2 ngưỡng 15 phút
│   ├── so_sanh_kb1_kb2_5p.png          # Hình ảnh so sánh KB1 và KB2 ngưỡng 5 phút
│   ├── so_sanh_kb1_kb2_10p.png         # Hình ảnh so sánh KB1 và KB2 ngưỡng 10 phút
│   ├── so_sanh_kb1_kb2_15p.png         # Hình ảnh so sánh KB1 và KB2 ngưỡng 15 phút
│   ├── bo_so_sanh_5p.png               # Bộ hình so sánh ngưỡng 5 phút
│   ├── bo_so_sanh_10p.png              # Bộ hình so sánh ngưỡng 10 phút
│   ├── bo_so_sanh_15p.png              # Bộ hình so sánh ngưỡng 15 phút
│   ├── ket_hop_so_sanh_5p.png          # Hình ảnh kết hợp so sánh ngưỡng 5 phút
│   ├── ket_hop_so_sanh_10p.png         # Hình ảnh kết hợp so sánh ngưỡng 10 phút
│   ├── ket_hop_so_sanh_15p.png         # Hình ảnh kết hợp so sánh ngưỡng 15 phút
│   └── vung_mat_tiep_can_5p_kb2.png    # Vùng mất tiếp cận ngưỡng 5 phút dưới kịch bản KB2
├── phan_tich_tiep_can.ipynb            # Jupyter Notebook thực hiện toàn bộ quy trình phân tích
└── .gitignore                          # Cấu hình loại trừ file tạm, môi trường và file lớn
```

## Quy trình phân tích trong `phan_tich_tiep_can.ipynb`

1. **Chuẩn bị và nạp dữ liệu:** Đọc raster dân số `data/DanSo_4Quan.tif` cùng các lớp dữ liệu vùng tiếp cận và vùng đệm (`.gpkg`) cho hai kịch bản **KB1** và **KB2**.
2. **Trực quan hóa theo từng ngưỡng thời gian (`5p`, `10p`, `15p`):** Hiển thị riêng từng kịch bản (`kb1_*p.png`, `kb2_*p.png`) và các khung hình so sánh/kết hợp theo từng ngưỡng (`so_sanh_kb1_kb2_*p.png`, `bo_so_sanh_*p.png`, `ket_hop_so_sanh_*p.png`), giúp theo dõi rõ ràng và tránh rối output trên notebook.
3. **Tổng hợp và so sánh dân số:** Tính toán số liệu dân số gắn với từng kịch bản và ngưỡng thời gian, xuất bảng kết quả tại `outputs/ket_qua_dan_so_kb1_kb2.csv` và biểu đồ `outputs/bieu_do_so_sanh_kb1_kb2.png`.
4. **Phân tích chuyên sâu vùng mất tiếp cận 5 phút:** Xác định và trực quan hóa phần diện tích/khu vực mất khả năng tiếp cận trong 5 phút khi chuyển từ **KB1** sang **KB2** (`outputs/vung_mat_tiep_can_5p_kb2.png`).

## Hướng dẫn chạy lại phân tích

1. Mở terminal / Command Prompt và di chuyển vào thư mục dự án:
   ```cmd
   cd C:\Users\TCC\Desktop\GIS_TiepCan_BenhVien_NB
   ```
2. Kích hoạt môi trường Python có cài đặt sẵn các thư viện xử lý GIS & trực quan hóa (ví dụ: `geopandas`, `rasterio`, `shapely`, `numpy`, `pandas`, `matplotlib` — *điều chỉnh theo môi trường thực tế của bạn*).
3. Mở và chạy lần lượt các cell trong `phan_tich_tiep_can.ipynb` bằng Jupyter Notebook / JupyterLab / VS Code.

## Lưu ý về dữ liệu và giới hạn GitHub

* Một số file GeoPackage (`.gpkg`) ở ngưỡng **10 phút** và **15 phút** trong `data/` (`TiepCan_KB1_10p.gpkg`, `TiepCan_KB2_10p.gpkg`, `TiepCan_KB1_15p.gpkg`, `TiepCan_KB2_15p.gpkg`) có dung lượng lớn (từ ~87 MB đến hơn 170 MB), vượt ngưỡng khuyến nghị (50 MB) hoặc giới hạn tối đa (100 MB) của GitHub nên đã được loại trừ khỏi repository để đảm bảo đẩy mã nguồn thành công.
* Nếu cần chạy lại toàn bộ bước tạo lớp dữ liệu đầu vào từ gốc, hãy đặt đầy đủ các file `.gpkg` tương ứng vào thư mục `data/` trên máy local trước khi thực thi notebook.