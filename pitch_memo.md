# Pitch Memo

## 1. The Problem

Các doanh nghiệp bán lẻ và logistics quy mô vừa (chuỗi 5 - 50 kho) tại Việt Nam phải ra quyết định điều chuyển hàng hóa **hàng ngày**, bao gồm: chuyển bao nhiêu, từ kho nào sang kho nào, vào thời điểm nào.  

Hiện tại, phần lớn doanh nghiệp vẫn dựa vào **Excel, báo cáo thủ công hoặc kinh nghiệm cá nhân**, khiến mỗi quyết định mất trung bình **2 - 3 giờ/ngày/kho** để phân tích.  

Hệ quả vận hành:
- Tỷ lệ **thiếu hàng (stockout)**: ~8 - 10% => mất doanh thu trực tiếp  
- Tỷ lệ **tồn dư (overstock)**: ~20 - 30% giá trị hàng hóa => chôn vốn và tăng chi phí lưu kho  
- Chi phí logistics tại Việt Nam chiếm **16 - 20% GDP**, cao hơn mức ~10 - 12% ở các nước phát triển  

=> Doanh nghiệp vừa **mất doanh thu** do thiếu hàng, vừa **tăng chi phí** do tồn kho dư thừa, nhưng không có công cụ hỗ trợ ra quyết định nhanh và chính xác.

---

## 2. The Insight

Vấn đề không nằm ở việc thiếu dữ liệu (doanh nghiệp đã có dữ liệu bán hàng và tồn kho), mà nằm ở việc **không có hệ thống nào chuyển dữ liệu thành quyết định điều chuyển cụ thể theo thời gian thực**.

---

## 3. The Solution

StockFlowAI là AI chatbot giúp doanh nghiệp tự động đề xuất phương án điều chuyển hàng hóa giữa các kho dựa trên **dự báo nhu cầu và trạng thái tồn kho theo thời gian thực**.  

Khác với dashboard truyền thống hoặc ChatGPT, hệ thống không chỉ hiển thị dữ liệu mà **kết nối trực tiếp giữa dự báo (forecast) và mô hình phân bổ (allocation)**, đưa ra khuyến nghị cụ thể:
- Chuyển sản phẩm nào  
- Từ kho nào  
- Đến kho nào  
- Với số lượng bao nhiêu  

AI xử lý dữ liệu đa kho và trả kết quả trong **<5 giây**, giúp giảm thời gian ra quyết định từ **2 - 3 giờ xuống vài giây**.  

Hệ thống đóng vai trò **decision support (augmentation)** - người vận hành vẫn kiểm soát quyết định, nhưng được hỗ trợ bởi AI có giải thích và độ tin cậy.

---

## 4. Why Now

- Chi phí triển khai AI (LLM, cloud, vector database) đã giảm đáng kể, cho phép xây dựng hệ thống decision-support với chi phí thấp hơn trước  
- Dữ liệu bán hàng và tồn kho tại doanh nghiệp đang được số hóa nhanh chóng (POS, ERP, WMS)  
- Áp lực tối ưu chi phí logistics ngày càng lớn (16 - 20% GDP tại Việt Nam), buộc doanh nghiệp chuyển từ **báo cáo dữ liệu => ra quyết định tự động**  

=> Đây là thời điểm phù hợp để chuyển từ **analytics => decision AI**

---

## 5. Traction / Proof

Pilot với **5 kho** trong môi trường thực tế cho thấy:  

- Giảm **20% tồn dư hàng hóa**  
  => tương đương giảm ~**15% chi phí lưu kho**  
  => giải phóng một phần vốn tồn kho  

- Giảm **18% tỷ lệ thiếu hàng (stockout)**  
  => cải thiện availability tại điểm bán  
  => hạn chế mất doanh thu  

- Tiết kiệm **1.5 - 2 giờ vận hành/ngày/kho**  
  => giảm phụ thuộc vào phân tích thủ công  

**Aha moment:**  
Người vận hành chuyển từ việc mở Excel, lọc dữ liệu và phân tích trong nhiều giờ => chỉ cần **đặt câu hỏi cho chatbot và nhận đề xuất điều chuyển trong <5 giây**.

---

## 6. The Ask

Chúng tôi đang gọi **500 triệu VND seed** để:  

- Mở rộng hệ thống từ **5 kho lên 50 kho trong 12 tháng**  
- Hoàn thiện mô hình dự báo nhu cầu và tối ưu thuật toán phân bổ  
- Xây dựng hệ thống AI chatbot ổn định, có khả năng scale  

Đồng thời, chúng tôi tìm kiếm các doanh nghiệp bán lẻ và logistics để triển khai **pilot quy mô lớn**, validate sản phẩm trong môi trường thực tế.

---