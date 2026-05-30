---
name: business-rules-analyzer
description: |
  Hiện thực kỹ thuật Business Rules Analysis (BABOK v3 §10.9): nhận diện, diễn đạt,
  validate, refine và tổ chức các business rule chi phối hành vi và quyết định
  nghiệp vụ. Phân loại Definitional rules vs Behavioural rules, viết ở dạng atomic,
  declarative, tách khỏi process. Dùng khi user nói "phân tích business rule", "viết
  business rule", "trích rule từ tài liệu/quy trình", "liệt kê quy tắc nghiệp vụ",
  "tách rule khỏi process", "decision rule". KHÔNG dùng cho: vẽ process model
  (activity-diagram-builder) hay đặc tả dữ liệu (data dictionary).
---

# Business Rules Analyzer

Skill này hiện thực kỹ thuật **Business Rules Analysis** trong BABOK v3 (§10.9).
Thuật ngữ kỹ thuật giữ nguyên tiếng Anh theo BABOK.

## Purpose (Mục đích)

> *"Business rules analysis is used to identify, express, validate, refine, and
> organize the rules that shape day-to-day business behaviour and guide
> operational business decision making."* — BABOK v3, §10.9.1

Skill nhận diện và diễn đạt các **business rule** từ nguồn (tài liệu, policy, mô
tả quy trình), tổ chức để dễ quản lý và tái sử dụng.

## Description (Mô tả)

Theo BABOK §10.9.2:

- **Business policy** là directive ở mức rộng để kiểm soát/điều tiết hành động của
  doanh nghiệp; **business rule** là directive cụ thể, **testable**, làm tiêu chí
  hướng dẫn hành vi / định hình phán đoán / ra quyết định.
- Rule phải **practicable** (không cần diễn giải thêm để người trong nghiệp vụ
  dùng) và luôn nằm dưới sự kiểm soát của doanh nghiệp.
- Nguồn rule có thể **explicit** (policy, regulation, contract) hoặc **tacit**
  (know-how, thông lệ, văn hoá). Rule nên explicit, specific, clear, accessible,
  single-sourced.
- **Nguyên tắc** khi viết rule:
  - dựa trên **standard business vocabulary** để SME validate được,
  - diễn đạt **tách rời cách enforce**,
  - định nghĩa ở mức **atomic** và dạng **declarative**,
  - **tách khỏi process** mà nó hỗ trợ/ràng buộc,
  - **map tới decision** mà rule hỗ trợ/ràng buộc,
  - duy trì để có thể monitor và thích nghi theo thời gian.
- Một tập rule cho một quyết định nghiệp vụ có thể biểu diễn bằng **decision table
  / decision tree** (xem Decision Analysis).

## Elements (Các thành phần)

Theo §10.9.3, business rule chia 2 loại:

### .1 Definitional Rules
Định hình khái niệm, tạo ra tri thức/thông tin; chỉ ra điều **necessarily true/
untrue** về một khái niệm (bổ sung định nghĩa). **Không thể bị vi phạm**, chỉ có
thể bị áp dụng sai. Thường mô tả cách thông tin được **derive/infer/calculate**.
- Ví dụ (BABOK): *"A customer must be considered a Preferred Customer if they
  place more than 10 orders per month."*
- Ví dụ calculation: *"An order's local jurisdiction tax amount must be calculated
  as (sum of prices of taxable items) × local jurisdiction tax rate."*

### .2 Behavioural Rules
"People rules" (kể cả khi tự động hoá); đặt **obligation/prohibition** lên hành
vi. **Có thể bị vi phạm** trực tiếp → cần phân tích mức enforce, chế tài khi vi
phạm.
- Ví dụ (BABOK): *"An order must not be placed when the billing address provided
  by the customer does not match the address on file with the credit card provider."*
- **Mức enforcement**: Allow no violations (strictly enforced) · Override by
  authorized actor · Override with explanation · No active enforcement (chỉ là
  guideline).

## Quy trình tạo

1. **Capture** rule từ nguồn (explicit/tacit): tài liệu, policy, mô tả quy trình.
2. **Express** mỗi rule ở dạng **atomic, declarative**, dùng standard vocabulary;
   tách khỏi cách enforce và khỏi process.
3. **Phân loại** Definitional vs Behavioural; với behavioural rule ghi **mức
   enforcement**.
4. **Map** mỗi rule tới decision/process mà nó hỗ trợ hoặc ràng buộc (bằng ID).
5. **Validate** với stakeholder; kiểm tra mâu thuẫn giữa các rule.
6. **Organize** thành danh sách (hoặc decision table/tree nếu là tập rule cho một
   quyết định) để quản lý & tái sử dụng. Exception cũng coi là rule bổ sung.

Định dạng output gợi ý:

| Rule ID | Loại | Phát biểu (declarative) | Decision/Process liên quan | Enforcement |
|---|---|---|---|---|

## Usage Considerations

Theo §10.9.4:

### Strengths
- Khi enforce/manage bằng một engine toàn doanh nghiệp, **thay đổi rule nhanh**.
- Repository tập trung → **tái sử dụng** rule.
- Rule tạo cấu trúc để **govern hành vi** nghiệp vụ.
- Định nghĩa/quản lý rule rõ ràng cho phép đổi policy **mà không sửa process/system**.

### Limitations
- Dễ sinh ra **danh sách rule dài và mơ hồ**.
- Rule có thể **mâu thuẫn** hoặc cho kết quả ngoài dự kiến khi kết hợp, nếu không
  validate chéo.
- Nếu vocabulary nghèo/định nghĩa kém → rule sẽ thiếu chính xác/mâu thuẫn.

## Ràng buộc khi phân tích

- Mỗi rule **atomic + declarative**, dùng standard business vocabulary.
- **Tách rule khỏi process** và khỏi cách enforce (đúng nguyên tắc BABOK).
- Behavioural rule luôn ghi **mức enforcement**.
- Không suy diễn rule không có trong nguồn — đánh dấu cần validate nếu là tacit.
