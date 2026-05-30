# Business Rules Analyzer

Skill cho AI agent hỗ trợ kỹ thuật **Business Rules Analysis** trong BABOK v3
(§10.9): nhận diện, diễn đạt, validate, refine và tổ chức các business rule chi
phối hành vi và quyết định nghiệp vụ — phân loại Definitional vs Behavioural,
viết ở dạng atomic/declarative và tách khỏi process.

Tài liệu viết bằng tiếng Việt, giữ nguyên thuật ngữ BABOK tiếng Anh (business
rule, business policy, definitional/behavioural rule, enforcement, declarative…).

## Purpose

Theo BABOK §10.9.1, business rules analysis dùng để **identify, express, validate,
refine, organize** các rule định hình hành vi nghiệp vụ hằng ngày và hướng dẫn ra
quyết định vận hành. Skill trích và chuẩn hoá rule từ nguồn (tài liệu, policy,
mô tả quy trình).

## Cách dùng

```text
Bạn: Trích business rule từ mô tả quy trình duyệt đơn hàng này
AI:  [capture → declarative + atomic → phân loại Definitional/Behavioural → enforcement]
```

Các cụm từ kích hoạt: "phân tích business rule", "viết business rule", "trích rule
từ tài liệu/quy trình", "liệt kê quy tắc nghiệp vụ", "tách rule khỏi process".

## Cấu trúc

```text
business-rules-analyzer/
├── SKILL.md     ← kỹ thuật (Purpose / Description / Elements /
│                  Usage Considerations) + quy trình phân tích
└── README.md
```

`SKILL.md` được nạp vào context của agent.

## Cài đặt

Skill agent-agnostic (Claude, Antigravity/Gemini, Codex CLI, Cursor…). Clone repo
về đường dẫn skill của tool, hoặc cho agent đọc `SKILL.md` như context document:

```bash
git clone https://github.com/huyhn-ba-po/business-rules-analyzer.git
```

## Phạm vi (theo Usage Considerations của BABOK)

BABOK nhấn mạnh **tách rule khỏi process** và khỏi cách enforce — vì vậy skill chỉ
phân tích/diễn đạt rule, không vẽ luồng (dùng activity-diagram-builder cho Process
Modelling). Lưu ý: rule dễ mâu thuẫn nếu không validate chéo và vocabulary nghèo
sẽ làm rule thiếu chính xác (§10.9.4).
