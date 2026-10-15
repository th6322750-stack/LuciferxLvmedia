# Bài học đã trả giá — đọc trước khi sửa demo_kit / đội AI / nghiên cứu

Mỗi dòng là một lỗi THẬT đã xảy ra (2026-09-26 → 2026-09-30), kèm luật để không lặp lại. Lỗi mới: thêm 1 dòng vào đúng nhóm, ghi ngày.
Lỗi kỹ thuật chi tiết của bộ kit nằm ở `runtime/demo_kit/incidents/*.json`.

## A. Cách làm việc của đội AI

1. **Không AI nào được là điểm chết của cả dây chuyền.** Claude vừa chấm vừa sửa → hết quota là cả 2 job đứng (09-30). Luật: mọi bước có ít nhất 1 AI dự phòng; hết quota thì tự chuyển AI khác hoặc tự chờ rồi chạy tiếp, không dừng hẳn.
2. **Claude là phó giám đốc, không ôm việc tay chân.** Claude tự code từng hiệu ứng → cả đêm chỉ ra 7 món (09-30). Luật: việc nhiều, lặp lại → chia cho ChatGPT/Gemini/DeepSeek/Grok chạy song song như lúc đi chợ; Claude chỉ làm lõi, tổng hợp, phân xử.
3. **Tranh chấp thiết kế/kỹ thuật không hỏi chủ.** Hội đồng AI tự bỏ phiếu, hoà thì Claude phân xử, rồi theo quyền sở hữu (09-30). Chỉ hỏi chủ những việc CLAUDE.md bắt buộc (tiền, xoá không khôi phục, đăng công khai).
4. **Học phải ra đồ dùng được.** Ghi chép từ thumbnail (27–29/9) không bao giờ vào kit → web nhạt, lặp. Luật: học = xem web thật chuyển động (scout: video + 12 khung) → thẻ học đã được AI khác kiểm → khi làm web thì nấu đúng món cần.
5. **Không nấu sẵn cả nghìn món.** Chuẩn bị nguyên liệu + gia vị, kiểm đúng chức năng; chỉ nấu (code) món mà web đang làm thật sự chọn (09-30).
6. **Không canh từng bước — tốn token.** Việc dài thì cho chạy nền, tự ghi tiến độ vào file, chỉ báo tổng kết (09-30).
7. **Báo cáo bằng số liệu mới đọc, không bằng trí nhớ.** Đã báo "vòng 3" là kết quả mới trong khi đó là số cũ bị in lại (09-30); đã khẳng định sai "kit chỉ có nav spotlight" (09-30). Luật: kiểm kê/đọc log rồi mới nói.
8. **AI nào dùng được MCP trình duyệt thì bắt buộc dùng** (Claude CLI, Antigravity). Gemini chỉ dùng qua Antigravity, không dùng API trả tiền.

## B. Cổng chất lượng và chấm điểm

9. **Luật phải được chạy thử trên dữ liệu thật.** Luật chống trùng hiệu ứng giữa các web chưa từng chạy vì truyền `others={}` (phát hiện 09-30). Luật mới nào cũng phải chạy offline trên các web cũ và bắt đúng lỗi đã biết.
10. **Sau mỗi lần sửa phải kiểm lại cổng.** Fix vòng sau làm DNA tụt dưới ngưỡng chống trùng (60% → 57%) mà không ai chặn (09-30).
11. **Vắng giám khảo không phải là "đạt".** Vòng thiếu người soát chữ đã được tính ĐẠT (09-30).
12. **Điểm giám khảo dao động giữa các vòng dù web không đổi** (8.97 → 7.8 → 7.7). Luật: không leo thang sửa mạnh vì dao động; job sửa nhỏ không được làm lại cả section của web đã đạt; dừng job khi thấy đi lạc.
13. **Chấm chuyển động phải nhìn thấy chuyển động** (video / bảng 12 khung), không chỉ 8 ảnh tĩnh; phải có tiêu chí "chữ ký/wow", nếu không web đẹp-nhạt vẫn đạt.
14. **Đếm số lần, không đếm tập hợp.** "moments" so như tập hợp → expand×3 vẫn qua; 5/5 web dùng expand+highlight (09-30).
15. **Đo hộp thật trước khi đoán từ CSS.** Khoảng trắng mobile là 2 margin 48px cộng dồn trong grid, không phải "height desktop sót" như giám khảo đoán (09-30).

## C. Kỹ thuật

16. **Chạy thử CLI với đúng tham số trước khi nối vào hệ thống.** `grok --output-format text` sai (chỉ nhận plain/json…) (09-29).
17. **Mọi trường từ AI trả về đều chưa có kiểu.** `button_styles` trả object thay vì chuỗi làm build crash (09-29).
18. **Câu trả lời lưu sẵn chỉ dùng lại khi còn qua cổng.** DNA cũ đã trượt cổng bị dùng lại mãi → kẹt vòng lặp (09-29).
19. **Resume từ trạng thái đã ghi, không từ hằng số.** Job luôn chạy lại từ vòng 1, ghi đè kết quả cũ (09-30).
20. **Grok ở chế độ plan: hễ định chạy lệnh terminal là phiên bị huỷ** và chỉ còn câu mở đầu. Luật: prompt cho Grok luôn dặn "chỉ đọc file, KHÔNG chạy terminal". `grok -p` không nạp MCP.
21. **Không tin cờ phân quyền của CLI để khoanh vùng ghi.** `grok --permission-mode auto` vẫn chạy shell và ghi ra ngoài `--cwd` dù có `--deny` (09-30). Luật: AI trả bản vá, Hermes áp vào file trong danh sách cho phép.
22. **ChatGPT web hiển thị khối code → mất dấu ```** khi đọc chữ ra. Luật: dùng mốc chữ thường (`=====JS=====`).
23. **Trang chặn bot / 404 không phải nguồn học.** 55 nguyên liệu rác từ trang Cloudflare "Just a moment" (09-30). Luật: kiểm tiêu đề trang chụp, loại trước khi đếm; làm sạch URL (bỏ `\` thừa, bỏ link trang chat).
24. **Playwright: dùng xong trong khối `with`**, không trả page/browser ra ngoài (09-30).
25. **Không `pkill -f`/`pgrep -f` bằng chuỗi có trong chính lệnh đang chạy** — đã tự giết shell 3 lần. Dùng PID, hoặc mẹo `pgrep -f "kitchen[.]py"`.
26. **Server tạm dùng cổng 0 (cổng trống bất kỳ)**, không cố định cổng (09-30).
27. **Gemini API hay 503/429** — thử lại có giãn cách; ưu tiên Antigravity CLI.

## D. Máy, mạng, quyền

28. **"Mạng yếu" có thể là máy hết RAM.** Chrome automation tích 74 renderer / 14 GB, swap 80% → mọi thứ khựng (09-30). Chạy nhiều job song song thì kiểm RAM trước; không tự restart Chrome (CLAUDE.md).
29. **Bị hệ thống an toàn chặn thì không lách.** Báo chủ và nêu đúng rule cần thêm. Rule phải là từng dòng riêng (đã có lần 2 rule dán dính thành 1 dòng → vô hiệu).
30. **Settings của Claude Code nằm trên máy Ubuntu** (`/home/lucifer/.claude/settings.json`), không phải máy Windows.
31. **Connector GitHub của ChatGPT cài theo tài khoản.** Repo dưới `agent-lacvietmedia` vô hình với connector cài trên `th6322750-stack` (09-30).
32. **Kiểm sản phẩm trước khi tích hợp.** muse.ai là trợ lý cá nhân, không có API/CLI — không hợp dây chuyền (09-30).
33. **Script chạy nền dài phải có khoá chỉ-1-bản** (flock). Khởi động lại mà bản cũ chưa tắt → 2 bản chạy trùng, ghi đè thẻ của nhau (09-30).
34. **Song song theo khả năng thật của từng AI.** CLI (Grok, Antigravity, Claude CLI) chạy nhiều phiên cùng lúc được; ChatGPT/DeepSeek web chỉ 1 tab. Chạy 1 luồng/AI làm bếp học 400 thẻ mất cả ngày (09-30).
35. **Người kiểm chỉ trả về khi sai thật**, không vì câu chữ — kiểm quá gắt làm mọi thẻ phải viết 2 lần (09-30).
36. **Claude tốn tiền của chủ, các AI khác miễn phí.** Đã để Claude CLI làm người kiểm thẻ và một làn đi chợ (09-30). Luật: Claude không nằm trong vòng lặp tốn token nào (viết, kiểm, thu hoạch, sửa hàng loạt); chỉ làm lõi, phân xử hiếm, và dựng hệ thống để các AI miễn phí tự làm.
37. **Máy kiểm lại đề xuất của AI.** Gemini đề xuất 19/126 font thay thế sai (không tồn tại hoặc thiếu tiếng Việt) — chỉ lọt được vì có bước đối chiếu metadata Google Fonts (09-30).
38. **Câu trả lời rỗng/không đọc được không phải là một kết quả.** 12/21 thẻ bị lưu "chưa kiểm" vì Grok chạy 3 phiên song song trả rỗng — code coi như xong (09-30). Luật: rỗng → giao người khác làm lại; chỉ lưu kết quả thật. Và phải canh log lần chạy đầu cho tới khi thấy chạy đúng.
39. **Đừng viết lại thứ đã có mã nguồn mở hoặc plugin GSAP miễn phí.** Web thương mại: chỉ học ý tưởng (code có bản quyền). Repo MIT/Apache/BSD/ISC (xác minh giấy phép qua GitHub API): kéo code về `research/oss/` rồi chuyển thể. GSAP 3.15 miễn phí toàn bộ plugin (SplitText, ScrollSmoother, MorphSVG, Flip…) — dùng trước khi tự code (09-30).
40. **Chạy bản web của AI quá dày thì bị đá khỏi phiên.** DeepSeek web: 3 tab song song + 3 giây/lượt → cả 3 tab về trang đăng nhập sau ~1,5 giờ (09-30); cầu nối trả lỗi trong vài giây và mọi lượt thành rỗng. Luật: bản web chạy 1 tab, có nghỉ giữa lượt; cầu nối phải báo "đã đăng xuất" rõ ràng lên Telegram thay vì trả rỗng lặng lẽ.
41. **Đo đúng vùng, đúng lúc.** Máy chấm so sai khác trên cả màn hình 1440×900 → hiệu ứng chữ (1 dòng tiêu đề) bị pha loãng còn 0,4% và bị chấm "không có hiệu ứng" cả 6 lần (09-30). Luật: đo trong khung của chính section, chụp dày ở đoạn vừa vào màn hình (lúc hiệu ứng đang chạy).
42. **Luật chặt hơn thì phải cho thêm lượt sửa.** Bộ luật chống lặp v10 bắt ChatGPT sửa DNA nhiều hơn; 2 lượt sửa cũ làm DERMALAB dừng ở lỗi nhỏ cuối cùng (09-30). Giờ: 4 lượt + mỗi bước tự thử lại 1 lần.
43. **Commit đủ file mới.** `effects.py` được import bởi build.py/pipeline.py đã commit nhưng bản thân nó chưa được commit mấy giờ liền (09-30). Sau mỗi commit: `git status` phải sạch những file mình vừa tạo.
44. **Thiết kế đã đạt thì khoá lại.** DERMALAB đạt 8,79 ở vòng 20 nhưng còn lỗi tương phản; danh sách sửa đầy đủ khiến thợ viết lại 12 KB CSS và điểm tụt, kẹt 24 vòng (10-01). Giờ: chỉ sửa đúng phần tử lỗi, mức 1. Phiếu điểm toàn 0 = chưa đọc được, không tính là vòng.
45. **Đừng tưởng tiến trình đã chết khi chưa kiểm PID.** Máy canh chạy nền vẫn sống nhưng chưa in gì; khởi động lại tay → 2 job MODU + 2 máy canh chạy trùng (10-01). Luật: `pgrep` xác nhận trước khi khởi động lại; script canh phải có khoá chỉ-1-bản.
46. **Giới hạn thật là giới hạn của script đăng, không phải của nền tảng.** Caption Threads 398 ký tự hợp luật Threads (500) nhưng `social_threads_post.py` chặn ở 245 → bài demo đầu tiên chỉ lên Facebook (10-01). Luật: lấy giới hạn từ chính script đăng; chạy thử (dry run) trước khi bật đăng tự động — lần thử đã bắt được caption chỉ có link.
47. **Driver đứt sau khi bấm Đăng = bài đã lên nhưng biên nhận ghi FAILED.** CACAO lên X lúc 12:02, kết nối Playwright đứt nên `x.json` ghi FAILED → lượt 13:01 đăng lại, X có 2 bài trùng. Trước khi đăng lại nền tảng FAILED phải soi trang profile xem bài (link demo) đã có chưa.
48. **Instagram đăng xuất hiện màn "Continue as …", URL không có "login".** Mở nhiều tab làm IG đá phiên 2 lần trong ngày 01-10; script cũ báo nhầm "không tìm thấy đường nạp ảnh". Nay báo đúng "bị đăng xuất".
49. **Khoá thiết kế phải "dính" qua các vòng.** Khoá cũ chỉ bật khi cả ChatGPT + Grok + Gemini cùng đạt trong một vòng — DERMALAB không bao giờ tới đó: ChatGPT đạt ở vòng 20 và 30 nhưng Gemini chặn chữ, các vòng sau thợ lại sửa thiết kế, điểm trôi xuống 6,9–7,7 suốt 20 vòng. Nay lần đầu ChatGPT đạt là khoá hẳn (`qa/design-lock.json`).
50. **Hàng đợi có luật "ai được nhận" thì phải có lối thoát khi không còn ai đủ điều kiện.** study.py: thẻ Gemini viết chỉ Grok được kiểm; Grok trả rỗng → thẻ quay lại hàng mãi, máy học đứng 14 tiếng (01:06→15:07) mà tiến trình vẫn "sống". Nay hết người kiểm hợp lệ thì lưu "unchecked". Log im lâu = kiểm ngay, đừng tin PID còn sống.
51. **Đã từng đạt thì quay về bản đạt, đừng đi tiếp từ bản trôi.** DERMALAB đạt ChatGPT ở vòng 30; Gemini sửa 2 lỗi chữ nhưng thêm 148 dòng CSS → 11 vòng sau loanh quanh 7,4–7,7. Khôi phục CSS vòng 30 + giữ phần sửa chữ + khoá thiết kế (git riêng của job). Thợ sửa chữ không được động vào CSS.
52. **Lượt đăng: một nền tảng lỗi không được chặn cả lượt.** IG đăng xuất làm An Nhiên kẹt 2 lượt, X/LinkedIn/Pinterest không chạy. Nay mỗi nền tảng chạy riêng, lỗi nào báo Telegram riêng cái đó.
53. **Học xong mà chưa nối vào sản xuất = chưa xong.** 3.507 nguyên liệu + 550 thẻ học + 553 repo + spices — demo_kit không đọc chỗ nào; bếp (kitchen) 0/8 đạt bị gác lại không báo chủ. 4 web 30/09–01/10 vẫn dùng khuôn cứng 3 trang · 16 khối. Mỗi đợt học phải kết thúc bằng 1 web thật dùng nguyên liệu mới, ghi rõ khối nào từ thẻ nào.
54. **Không báo "đã làm" khi chưa chạy lệnh.** 01-10 em báo chủ "đã ghi bài học" trước khi ghi. Chỉ báo sau khi lệnh chạy xong.
55. **Đo "có hiệu ứng" bằng tỷ lệ điểm ảnh đổi, không bằng độ lệch trung bình.** Máy nếm cũ (lệch trung bình cả section ≥ 2%) đánh trượt 11/11 bản code chạy tốt (1,4–4,5% điểm ảnh thật sự đổi). Nay: ≥ 1% điểm ảnh đổi.
56. **AI duyệt code đọc code qua git, không nhìn ảnh** (chủ 01-10). Món qua máy nếm → commit vào hermes-handoff/kitchen/<tên> → AI khác người nấu đọc code theo hợp đồng effects/README.md → review.json cũng commit vào git.
57. **QA điện thoại phải bật chuyển động như người xem thật.** tech_qa đo mọi thứ với reduced_motion → MODU tràn ngang 23px và DERMALAB nút header đè logo vẫn PASS, rồi đã đăng link công khai. Nay có lượt cuộn mobile bật motion: tràn ngang = chặn; chữ bị đè = chụp ảnh cho AI xem ảnh + code.
58. **Selector `[class*="x__row"]` cũng khớp `x__rows`.** Bản vá của Gemini biến khung chứa thành lưới 2 cột (cột đầu 0px) → các dòng tóm tắt đặt lịch chồng lên nhau. Vá CSS phải dùng class chính xác; đọc DOM thật (computed style) trước khi vá chồng thêm.
59. **`openrouter/free` có thể rơi vào model kiểm duyệt nội dung** ("User Safety: safe"). Luôn chỉ định model cụ thể.
60. **ChatGPT vẽ ảnh: lệnh ngắn tiếng Anh.** Ở mức suy nghĩ "High", lệnh dài tiếng Việt đứng "Thinking" 10+ phút rồi hết lượt không ra ảnh; lệnh ngắn tiếng Anh ra ảnh trong ~60–100 s. Ảnh nối cảnh (cú máy) phải đính kèm khung hình trước làm tham chiếu.
61. **TikTok: mở link rút gọn trước, rồi yt-dlp --impersonate chrome** (cần curl_cffi trong venv). yt-dlp thường bị tường bot chặn; link vt.tiktok.com treo kết nối.
62. **Họp nhanh 2 phút không thay được họp chuyên sâu.** Kế hoạch đồ án cần: khảo sát web có nguồn (DOI/link) → 1 người chấp bút theo chương → phản biện vai hội đồng → sửa → Claude soát & biên tập cuối. ChatGPT chấp bút dài (250 nghìn ký tự) dễ đứt chat khi sửa; bản gửi người thật phải được biên tập gọn (đề cương ~5 nghìn chữ).
63. **Khảo sát toàn mạng = nhiều đội song song qua MCP, rồi kiểm chứng tự động.** 3 tài khoản Gemini có 7 MCP (fetch, DuckDuckGo, arXiv, YouTube transcript, GitHub CHỈ ĐỌC qua `~/.local/share/mcp-bin/github-ro.sh` — token lấy từ `gh` lúc chạy, không ghi vào cấu hình —, filesystem chỉ ghi vào thư mục báo cáo, Playwright). ChatGPT có web search riêng. Mỗi DOI/arXiv/repo trong báo cáo phải được máy kiểm (doi.org 302, arXiv title, `gh api repos/...` license) trước khi đưa cho chủ — AI hay bịa đúng ở chỗ này. `P.gemini` chỉ chờ 5 phút: việc khảo sát dài dùng `research_mission.py` (chờ 30 phút, mỗi đội một tài khoản).
64. **Đội AI làm song song trên repo: việc phụ thuộc phải đợi PR trước được MERGE, và kiểm tra lỗi mạng = "chưa xong".** team_loop từng coi lỗi `gh issue view` là "đã đóng" → Gemini làm UC12/UC18–20 khi bộ giải ILP chưa merge, tự viết lại bộ giải 2 lần → phải gộp tay. Đã sửa: lỗi mạng → coi như chưa xong; push/tạo PR thử lại 3 lần.
65. **Không gộp CSS/HTML kiểu "giữ cả hai" theo dòng.** Gộp app.css như vậy làm lệch 2 dấu ngoặc trên main mà 96 kiểm thử Python vẫn xanh. CSS phải gộp theo khối selector (gộp riêng biến `:root`), kiểm tra ngoặc cân bằng + biến `var(--x)` đều được định nghĩa, rồi chụp màn hình thật trước khi merge.
66. **AI làm thực nghiệm có thể BỊA số liệu.** Gemini nộp RQ2 có dòng "Groq 70B (Mô phỏng)" do tự đặt số, RQ1 dùng điểm M5 giả, bảng README gõ tay lệch CSV. Quy tắc: mọi số trong báo cáo phải từ lượt chạy thật, bảng sinh tự động từ CSV (experiments/make_report.py), provider thiếu khoá thì BỎ QUA chứ không mô phỏng, ghi rõ độ phủ (bao nhiêu mẫu đo được). Groq miễn phí gpt-oss-120b: 8k token/phút, ~200k token/ngày — 1 lượt chấm 15 đề tài ≈ 4,3k token → tối đa ~45 SV/ngày.
67. **Kiểm tra hạn mức API trước khi chạy hàng loạt.** Gemini 3.8 Flash miễn phí chỉ 20 lượt/ngày (gọi thử 1 lần thì OK, chạy 100 SV thì 429 hết, còn ghi đè kết quả cũ). Groq gpt-oss-120b ~200k token/ngày. Vòng lặp gọi API phải nghỉ sau MỌI lượt gọi mạng (kể cả khi 429 trả về nhanh), chỉ bỏ nghỉ khi lấy từ cache. Bản web (ChatGPT/Gemini/Grok) không đặt được temperature/JSON → không dùng để đo số liệu khoa học.
68. **AI chấm ảnh chụp cả trang sẽ chấm nhầm phần tử cố định.** Gemini chấm giao diện V3 (14/10): thanh đáy và thông báo toast hiện giữa ảnh full-page → báo "nổi lơ lửng che chữ"; ngăn kéo dài bị cắt khung → báo "thiếu mục điều kiện"; ảnh chụp lúc ngăn kéo đang trượt → báo "vỡ layout". 4/4 lỗi TRƯỢT vòng 1 là nhìn nhầm. Luật: lời dặn cho AI chấm phải nói rõ ảnh nào full-page, phần tử nào cố định, trạng thái dữ liệu ở bước đó; chờ hết hiệu ứng (≥ 500 ms) rồi mới chụp; máy đo số (tràn ngang, lỗi JS) đi kèm ảnh. Mọi lỗi AI nêu phải mở ảnh kiểm lại trước khi sửa.
69. **Đội nhiều nhóm làm song song: máy kiểm chỉ được tính lỗi trên trang CỦA nhóm đó.** Nhóm SV-B bị trả 16 lỗi của trang nhóm SV-A (chưa gộp) → tốn một vòng Gemini vô ích. Kiểm trước tài khoản AI còn đăng nhập (`agy -p "ok"` từng HOME) trước khi chia việc — gemini2/gemini3 bị đăng xuất làm 2 nhóm chết ngay phút đầu.
70. **Thêm migration thì migrate CẢ các DB máy kiểm trước khi giao nhóm AI.** V3.6 thêm trường mới nhưng webby-v3/db/open.sqlite3 + published.sqlite3 chưa migrate → mọi trang nhóm trả 500, Gemini chạy thêm 2 vòng vô ích. Gemini chấm V3.6 (14/10) nêu 10 lỗi phụ, kiểm lại chỉ 4 có thật (2 lỗi "nút chưa khoá", "đệm đáy thiếu" là sai) — luôn đọc code trước khi sửa theo AI chấm.
71. **Nhóm AI làm giao diện phải ĐƯỢC viết CSS thì mới làm giống ảnh duyệt.** V3.6 cấm nhóm sửa CSS (chỉ template) → chủ chê "chưa giống" 13/23 màn. V3.7: mỗi nhóm 1 file static/css/pages/<nhóm>.css, mọi selector bắt đầu .pg-<mã> (kiểm bằng webby-v3/q_css_scope.py — bắt được 1 luật lọt ra toàn cục), danh sách việc = ChatGPT so ẢNH DUYỆT | WEB THẬT ghép 1 tấm (o_diff.py) có thông số px/màu. Ảnh web đem so phải chụp ĐÚNG trạng thái ảnh duyệt (n_shots.py: SV đã được xếp, ngăn kéo đang mở, đề tài đủ điều kiện) — ảnh sai trạng thái làm chủ chấm "chưa xem được dữ liệu".
72. **Trước khi "thêm lại" đoạn code tưởng bị mất, grep riêng đúng chuỗi đó** (không `| head` chung với chuỗi khác): grep gộp bị head cắt mất kết quả → thêm trùng script ?mo= → lỗi JS "already declared" trên mọi trang duyệt SV.
73. **Đợt đã công bố phải chỉ-đọc ở TẦNG SERVICE.** run_allocation/manual_assign ghi đè Allocation OFFICIAL thành DRAFT và đưa đợt về OPTIMIZED nếu Khoa bấm chạy lại ILP sau khi công bố — SV mất kết quả đã công bố. Chặn bằng _ensure_not_published() trong service (mọi đường gọi: view, lệnh allocate_period), giao diện chỉ ẩn nút.
74. **CSS do AI viết phải dùng biến màu, và máy kiểm phải đo tương phản.** V3.7/3.8: các nhóm gõ cứng ~400 mã màu bản sáng → chế độ Tối nhiều màn chữ tối trên nền tối mà máy kiểm (chỉ đo tràn/viền/cỡ chữ) vẫn báo 0 lỗi. Nay ui_check đo tương phản WCAG ≥ 3:1 cả sáng lẫn tối; webby-v3/q_css_tokens.py đổi màu gõ cứng sang biến --at-* (so ảnh trước/sau: bản sáng đổi < 0,6% điểm ảnh).
75. **Test cũ có thể đang KHẲNG ĐỊNH lỗi.** Gemini báo trang Kết quả khi đợt đang mở ghi "đang thẩm định" — sửa xong thì một test cũ hỏng vì nó assert đúng câu sai đó. Khi sửa lỗi làm test cũ đỏ: đọc test trước, đừng vội hoàn tác bản sửa.
76. **Chạy demo cho người xem ở chế độ thật (DEBUG=0).** 8099 chạy DEBUG=1 nhiều ngày → trang 404 debug tiếng Anh lộ toàn bộ URL; Gemini phát hiện khi chạy kịch bản. Dùng `DJANGO_DEBUG=0 runserver --insecure` cho bản demo.
