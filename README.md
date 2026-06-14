# Linh Aloha — Kịch bản video ngắn Bất động sản

Bộ công cụ + kịch bản mẫu sinh video ngắn (40–90s, TikTok/Reels/YouTube Shorts) cho môi giới
bất động sản cao cấp theo **brand voice Linh Aloha** — giọng ấm áp + thẳng thắn, xưng *em/anh chị*,
mở đầu *"Aloha anh chị, em Linh đây"*, CTA *"inbox hoặc gọi em Linh Aloha theo hotline"*.

## Nội dung repo

```
skill/        — Claude Code skill "mkt-linh-aloha-bds-video-script"
  SKILL.md            quy trình + frontmatter
  references/         brand-voice.md + script-formats.md (10 format kịch bản thực chiến)
  assets/             template brief cho mỗi script
  evals/              bộ eval kiểm thử skill

scripts/      — kịch bản mẫu đã sinh (script.txt sẵn sàng cho TTS + brief.md theo beat)
```

## 10 format kịch bản

Tin sốc/Quay xe · Món hời hay cái bẫy · Cờ xanh–Cờ đỏ · Đập tan nỗi lo · Bài toán tiền ·
Đặt lên bàn cân · Giải mã chuyên gia · Người thật chuyện thật · Review dòng sản phẩm ·
Tham quan tiện ích.

## Cách dùng skill trong Claude Code

Copy thư mục `skill/` vào `.claude/skills/mkt-linh-aloha-bds-video-script/` của project, rồi gọi:

> *viết kịch bản video bđs [tên dự án]*

Skill xuất `script.txt` (TTS-clean) + 3 hook thay thế + gợi ý chữ on-screen & b-roll theo từng beat.

---

Brand voice & format chắt lọc từ thực chiến môi giới BĐS cao cấp Hà Nội.
