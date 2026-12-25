# MEE Pillar 3 reel log

| Ngày | Lỗi đã dạy | File | Link raw | Buffer id / status | Doc |
|---|---|---|---|---|---|
| 11/10/2026 | I very like it → I really like it | mee_reel_i_very_like_it.mp4 | https://raw.githubusercontent.com/harryhaopham/mee-reels/main/mee_reel_i_very_like_it.mp4 | (xem content log) | |
| 14/10/2026 | I'm agree → I agree | mee_reel_im_agree.mp4 | https://raw.githubusercontent.com/harryhaopham/mee-reels/main/mee_reel_im_agree.mp4 | 6acede4f1f3f10bcb7a96a1a / scheduled 14/10 19:00 (draft cũ được hoàn thiện) | https://docs.google.com/document/d/1xF7etu_wKrlkaPYLm2t6Ll-YWDi717QLmJ6hqEmtbZA/edit |

Ghi chú lỗi đã gặp:
- 14/10: gạch "'m" trong "I'm agree." trông như gạch cả "I'm" (vạch tràn 12px mỗi bên). Cảnh wrong nên viết dạng đầy đủ ("I am agree.", strike "am") để vạch gạch rõ.
- 14/10: python3 trong sandbox là /usr/local/bin/python3; cài numpy/pillow bằng `python3 -m pip` chứ không dùng `pip` trần.
| 20/10/2026 | He don't → He doesn't | mee_reel_he_dont.mp4 | https://raw.githubusercontent.com/harryhaopham/mee-reels/main/mee_reel_he_dont.mp4 | 6ad74cc03935fb9401230b1a / scheduled 20/10 19:00 | https://docs.google.com/document/d/1cKPKcisClqNL4eho2zHSgXGXwtKByTgfV2ASgCu0WZo/edit |
- 20/10: python3 hệ thống có PIL hỏng (dist-packages), pip install không đủ. Dùng venv: `python3 -m venv /tmp/venv && /tmp/venv/bin/pip install numpy pillow` rồi chạy `/tmp/venv/bin/python scripts/mee_reel.py ...`.
- 20/10: assets/ (logo, nhân vật) đã có sẵn trong repo, không cần mở Canva.
| 27/10/2026 | open the light → turn on the light | mee_reel_turn_on_light.mp4 | https://raw.githubusercontent.com/harryhaopham/mee-reels/main/mee_reel_turn_on_light.mp4 | 6ae0859188ceacaed1fede67 / scheduled 27/10 19:00 | https://docs.google.com/document/d/13QjbTsTca_8NgtF7bQAYKtcqIYt-AGo-rWYLXGsYawA/edit (sheet hàng 22) |
| 03/11/2026 | I have 30 years old → I'm 30 | mee_reel_im_30.mp4 | https://raw.githubusercontent.com/harryhaopham/mee-reels/main/mee_reel_im_30.mp4 | 6ae9c0113efac89b59f4174f / scheduled 03/11 19:00 | https://docs.google.com/document/d/1aRnMzOEwuWsYNel9NDXHQ2B5cFzUsYpStmQJGAsf6dI/edit (sheet hàng 25) |
- 03/11: `git push origin main` từ nhánh claude/... không đẩy gì; phải `git push origin HEAD:main`. Đừng curl link raw trước khi push xong (raw cache 404 vài phút).
| 10/11/2026 | discuss about → discuss | mee_reel_discuss.mp4 | https://raw.githubusercontent.com/harryhaopham/mee-reels/main/mee_reel_discuss.mp4 | 6af2fa3067f99540fd94e077 / scheduled 10/11 19:00 | https://docs.google.com/document/d/1_qAdNlSdl0BY4HFV93eHbPR85BnLMG_aWI1ZB2dsYoU/edit (sheet hàng 28) |
| 17/11/2026 | I'm boring → I'm bored | mee_reel_im_bored.mp4 | https://raw.githubusercontent.com/harryhaopham/mee-reels/main/mee_reel_im_bored.mp4 | 6afc34954925827e43a807b2 / scheduled 17/11 19:00 | https://docs.google.com/document/d/19n00ohzHfh4ZGouLPWzfUhUIWXrB9P2tXAZjQnBspBc/edit (sheet hàng 31, No 30) |
- 17/11: `date` trong sandbox với TZ=Asia/Saigon vẫn in giờ UTC (không có tzdata). Tự cộng 7 tiếng; giờ thật lấy từ createdAt của Buffer. Sheet plan ghi 20h00 cho slot này, đã đổi thành 19h00 theo prompt.
| 24/11/2026 | explain me → explain to me (đúng plan) | mee_reel_explain_to_me.mp4 | https://raw.githubusercontent.com/harryhaopham/mee-reels/main/mee_reel_explain_to_me.mp4 | 6b056f19970a3471309a5374 / scheduled 24/11 19:00 | https://docs.google.com/document/d/19XPXaXFs3oebO93DV3L-INBu3ZdJGPZ7zsYpbjAnW9I/edit (sheet hàng 34, No 33) |
- 24/11: plan sheet ghi 20h00, đã đổi thành 19h00 theo prompt. Venv + font clone mất ~1 phút, render 34s; cả run xong trong ~5 phút.
| 01/12/2026 | Can you borrow me → Can you lend me (đúng plan) | mee_reel_lend_me.mp4 | https://raw.githubusercontent.com/harryhaopham/mee-reels/main/mee_reel_lend_me.mp4 | 6b0ea99984130680c0a1f5d9 / scheduled 01/12 19:00 | https://docs.google.com/document/d/1KPQ0SlgzS9aYSTbwm4KXqFYYhh30mVTz9IlH6Q9IQXM/edit (sheet hàng 37, No 36) |
- 01/12: plan sheet ghi 20h00, đã đổi thành 19h00 theo prompt. Hàng đợi Buffer tuần 30/11–06/12 trống, không có draft.
| 04/12/2026 | I didn't went → I didn't go (đúng plan) | mee_reel_didnt_go.mp4 | https://raw.githubusercontent.com/harryhaopham/mee-reels/main/mee_reel_didnt_go.mp4 | 6b129eddd2344030d8d140b3 / scheduled 04/12 19:00 | https://docs.google.com/document/d/1qElhDMJpVE2KdJSdqmrkzQtGKe_yIxaw5A3_ahhlPlI/edit (sheet hàng 40, No 39) |
- 04/12: lịch 6 bài/tuần, slot thứ 6. Plan sheet ghi 20h00, đã đổi thành 19h00. Ghi chú cảnh wrong dài >50 ký tự sẽ xuống 3 dòng; rút ngắn còn ~45 ký tự là 2 dòng.
| 08/12/2026 | I'm waiting you → I'm waiting for you (đúng plan) | mee_reel_waiting_for.mp4 | https://raw.githubusercontent.com/harryhaopham/mee-reels/main/mee_reel_waiting_for.mp4 | 6b17e40b8d4c04cb21ef9116 / scheduled 08/12 19:00 | https://docs.google.com/document/d/1ih-0bxJL0R3qpIIGABP4E2EJYq_Pn80XCG6EJLBOh64/edit (sheet hàng 43, No 42) |
- 08/12: plan sheet ghi 20h00, đã đổi thành 19h00. Quy tắc plan ghi "wait luôn cần for", đã sửa thành "chờ ai/cái gì thì wait for" (vì "Please wait." không cần for). Quiz dùng lựa chọn "to/for", tránh "on" vì "waiting on" vẫn đúng trong tiếng Anh Mỹ.
| 15/12/2026 | I go to home → I go home (đúng plan) | mee_reel_go_home.mp4 | https://raw.githubusercontent.com/harryhaopham/mee-reels/main/mee_reel_go_home.mp4 | 6b211e9ccd457ad548a2cd41 / scheduled 15/12 19:00 | https://docs.google.com/document/d/1EBFFxKpUgNKnToYhZ4-KwydWQ_Z9GhvmanFZczu-pZo/edit (sheet hàng 48, No 48) |
- 15/12: plan sheet ghi 20h00, đã đổi thành 19h00. Hàng đợi Buffer ngày 15/12 trống, không có draft.
| 18/12/2026 | Say me the address → Tell me the address (đúng plan) | mee_reel_tell_me.mp4 | https://raw.githubusercontent.com/harryhaopham/mee-reels/main/mee_reel_tell_me.mp4 | 6b25132a88350640e9779eb6 / scheduled 18/12 19:00 | https://docs.google.com/document/d/1Cncd8fzVBIRLmLnvv5nqkQ85bmMxwerLiBY_4gXWGpU/edit (sheet hàng 52, No 51) |
- 18/12: plan sheet ghi 20h00, đã đổi thành 19h00. Hàng đợi Buffer ngày 18/12 trống, không có draft.
| 22/12/2026 | make a photo → take a photo (đúng plan) | mee_reel_take_photo.mp4 | https://raw.githubusercontent.com/harryhaopham/mee-reels/main/mee_reel_take_photo.mp4 | 6b2a5a49450091ed15013efa / scheduled 22/12 19:00 | https://docs.google.com/document/d/1L4Y3eo9pT590dJdsliEoy01_wxzGyH1RVFpjcq5EhXA/edit (sheet hàng 55, No 54) |
- 22/12: plan sheet ghi 20h00, đã đổi thành 19h00. Hàng đợi Buffer ngày 22/12 trống, không có draft. CTA dòng 1 dùng "Luyện nói có người sửa ngay cùng MEE" (không còn nhắc Skool, theo skill từ 14/12).
| 25/12/2026 | more better → better (đúng plan) | mee_reel_more_better.mp4 | https://raw.githubusercontent.com/harryhaopham/mee-reels/main/mee_reel_more_better.mp4 | 6b2e4ea83b7750b7ea84a412 / scheduled 25/12 19:00 | https://docs.google.com/document/d/1Cth87BEwYmZI2RD1m5yQ9UbkKKDLaJR6NXKze5-FMgE/edit (sheet hàng 58, No 57) |
- 25/12: plan sheet ghi 20h00, đã đổi thành 19h00. Hàng đợi Buffer ngày 25/12 trống, không có draft.
