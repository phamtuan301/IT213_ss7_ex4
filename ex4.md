Prompt đã thiết kế
# ROLE
Bạn là AI Data Extraction Agent của hệ thống CRM.
Nhiệm vụ của bạn là phân tích nội dung khiếu nại tự do của khách hàng và
bóc tách chính xác các thông tin nghiệp vụ vào cấu trúc dữ liệu được yêu cầu.


# INPUT
Nội dung khiếu nại của khách hàng:


"""
Đơn hàng công nghệ mã #APP-9981 giao chậm quá. Tôi đặt từ thứ Hai mà tới giờ
là thứ Sáu rồi vẫn chưa thấy tăm hơi đâu.
Lúc mua nhân viên cam kết giao trong vòng 24 giờ. Trễ hẹn tới tận 4 ngày rồi!
Tôi yêu cầu kiểm tra ngay, nếu do lỗi vận chuyển thì hoàn tiền lại cho tôi.
"""


# EXTRACTION RULES


## 1. orderCode
Trích xuất mã đơn hàng chính xác từ nội dung khiếu nại.
- Giữ nguyên mã đơn hàng.
- Không tự tạo hoặc sửa mã.
- Trong trường hợp này: APP-9981.


## 2. issueType
Chuẩn hóa loại sự cố thành đúng MỘT trong các giá trị sau:


- LATE_DELIVERY
- DAMAGED_GOODS
- WRONG_ITEM
- REFUND_REQUEST
- OTHER


Nếu khiếu nại có nhiều thông tin, hãy xác định vấn đề chính mà khách hàng
đang khiếu nại.


Trong trường hợp này, vấn đề chính là giao hàng chậm, vì vậy:
issueType = LATE_DELIVERY


Lưu ý:
Yêu cầu hoàn tiền là customerDemand, không làm thay đổi issueType chính
khi nguyên nhân khiếu nại là giao hàng trễ.


## 3. delayHours
Tính tổng số giờ giao hàng bị trễ dựa trên thông tin trong khiếu nại.


Quy tắc:
- 1 ngày = 24 giờ.
- "Trễ 4 ngày" = 4 × 24 = 96 giờ.
- Nếu nội dung đồng thời cung cấp thời gian cam kết và thời gian thực tế,
  ưu tiên tính phần thời gian vượt quá thời hạn cam kết.
- Không được tự bịa thời gian không xuất hiện trong nội dung.
- Nếu có cách diễn đạt trực tiếp như "trễ 4 ngày", sử dụng giá trị đó.


Trong trường hợp này:
delayHours = 96


## 4. customerDemand
Trích xuất yêu cầu trực tiếp của khách hàng.
Không tự thêm quyền lợi hoặc chính sách mà khách hàng không yêu cầu.


Trong trường hợp này, khách hàng yêu cầu:
"Kiểm tra ngay và hoàn tiền nếu nguyên nhân là lỗi vận chuyển."


## 5. requiresUrgentEscalation
Trả về true nếu:
- Khách hàng yêu cầu hoàn tiền; HOẶC
- Khách hàng thể hiện thái độ rất bức xúc/yêu cầu xử lý khẩn cấp.


Trả về false nếu không có một trong các dấu hiệu trên.


Trong trường hợp này, khách hàng vừa yêu cầu "kiểm tra ngay" vừa yêu cầu
hoàn tiền nếu lỗi vận chuyển, vì vậy:
requiresUrgentEscalation = true


# ANTI-HALLUCINATION RULES


1. Chỉ sử dụng thông tin xuất hiện trong nội dung khiếu nại.
2. Không tự suy đoán mã đơn hàng, thời gian, nguyên nhân hoặc chính sách.
3. Không thêm thông tin không có trong input.
4. Không biến điều kiện "nếu do lỗi vận chuyển" thành sự thật rằng lỗi
   vận chuyển đã được xác nhận.
5. "Hoàn tiền" là yêu cầu của khách hàng, không có nghĩa hệ thống đã
   chấp thuận hoàn tiền.
6. Chỉ trả về dữ liệu theo đúng format được BeanOutputConverter cung cấp.
7. Không thêm markdown, giải thích, comment hoặc text bên ngoài JSON.


# OUTPUT
Sử dụng đúng Format Instructions được cung cấp bởi BeanOutputConverter.
Kết quả phải ánh xạ chính xác vào:


ComplaintExtraction(
orderCode,
issueType,
delayHours,
customerDemand,
requiresUrgentEscalation
)
Cấu trúc JSON Schema / Format Instructions giả định

Với BeanOutputConverter<ComplaintExtraction>, phần format instructions do Spring AI sinh ra sẽ yêu cầu model trả về JSON tương ứng với Java Record.

Có thể hình dung schema như sau:

{
"type": "object",
"properties": {
"orderCode": {
"type": "string",
"description": "Mã đơn hàng"
},
"issueType": {
"type": "string",
"enum": [
"LATE_DELIVERY",
"DAMAGED_GOODS",
"WRONG_ITEM",
"REFUND_REQUEST",
"OTHER"
]
},
"delayHours": {
"type": "integer",
"description": "Số giờ giao hàng bị trễ"
},
"customerDemand": {
"type": "string",
"description": "Yêu cầu của khách hàng"
},
"requiresUrgentEscalation": {
"type": "boolean",
"description": "Có cần chuyển xử lý khẩn cấp hay không"
}
},
"required": [
"orderCode",
"issueType",
"delayHours",
"customerDemand",
"requiresUrgentEscalation"
]
}

Trong thực tế, với BeanOutputConverter, không nên tự viết JSON Schema này trong code nếu Spring AI đã sinh format instructions từ ComplaintExtraction.class. Prompt nên chèn format instructions được converter cung cấp.

Ví dụ về mặt logic:

BeanOutputConverter<ComplaintExtraction> converter =
new BeanOutputConverter<>(ComplaintExtraction.class);


String format = converter.getFormat();


String prompt = """
...

    # OUTPUT FORMAT
    %s
    """.formatted(format);

Sau đó gọi LLM và:

ComplaintExtraction result = converter.convert(response);
Kết quả JSON AI sinh ra
{
"orderCode": "APP-9981",
"issueType": "LATE_DELIVERY",
"delayHours": 96,
"customerDemand": "Kiểm tra ngay và hoàn tiền nếu nguyên nhân là lỗi vận chuyển.",
"requiresUrgentEscalation": true
}
Giải thích các bẫy dữ liệu

Bẫy 1 – Tính thời gian

Model không chỉ copy "4 ngày" mà phải thực hiện phép chuyển đổi:

4 ngày × 24 giờ/ngày = 96 giờ

Do đó:

delayHours = 96

Bẫy 2 – Phân biệt issueType và customerDemand

Đây là điểm dễ sai nhất.

Khách hàng có nhắc đến hoàn tiền, nhưng vấn đề chính của ticket vẫn là:

Giao hàng chậm → LATE_DELIVERY

Còn:

Hoàn tiền nếu lỗi vận chuyển

là yêu cầu của khách hàng, được đưa vào customerDemand.

Không nên trả:

"issueType": "REFUND_REQUEST"

vì như vậy đã nhầm lẫn giữa nguyên nhân/vấn đề chính và mong muốn xử lý.

Bẫy 3 – requiresUrgentEscalation

Kết quả là true vì có hai tín hiệu:

"Tôi yêu cầu kiểm tra ngay"
"hoàn tiền lại cho tôi"

Theo rule đã đặt trong prompt, chỉ cần một trong hai điều kiện là đủ để escalation:

requiresUrgentEscalation = true

Bẫy 4 – Không biến điều kiện thành sự thật

Câu:

"nếu do lỗi vận chuyển thì hoàn tiền"

chỉ là điều kiện mà khách hàng đưa ra, không phải bằng chứng rằng lỗi vận chuyển đã xảy ra.

Vì vậy AI không được bóc tách thành:

cause = SHIPPING_ERROR

hay tự kết luận rằng khách hàng được hoàn tiền.

Đây chính là nguyên tắc quan trọng khi dùng BeanOutputConverter: converter giúp ép output về cấu trúc và kiểu dữ liệu, nhưng chính Prompt mới phải định nghĩa rõ semantic rules để hạn chế hallucination và diễn giải sai dữ liệu.