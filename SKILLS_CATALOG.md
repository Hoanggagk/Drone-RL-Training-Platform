# Danh mục Codex Skills

> Cập nhật ngày 21/12/2026. Danh mục ghi nhận các skill của repository, hồ sơ người dùng và plugin trong môi trường Codex.

## Cách sử dụng

Codex có thể tự chọn skill phù hợp với yêu cầu. Để gọi trực tiếp, gõ `$` trong ô chat rồi chọn tên trong danh sách, ví dụ `$speckit-plan` hoặc `$systematic-debugging`. Trong Codex CLI, dùng `/skills` để xem danh sách của phiên hiện tại.

Mỗi skill có phần hướng dẫn trong `SKILL.md`. Một số skill đi kèm script, tài liệu tham khảo, template hoặc công cụ kết nối.

## 1. Spec Kit

Repository này chứa 9 skill trong `.agents/skills/`. Bộ skill cũng đã được cài ở cấp người dùng tại `~/.agents/skills/speckit/` để gọi từ các dự án khác. Nếu Codex hiện hai mục cùng tên, chọn mục thuộc repository hiện tại để dùng đúng phiên bản của dự án.

Các workflow cần script, template và trạng thái trong `.specify/` của dự án đang làm việc. Với một dự án chưa khởi tạo Spec Kit, có thể chạy lệnh sau tại thư mục gốc nếu dùng Codex với PowerShell.

```powershell
specify init --here --integration codex --script ps
```

| Skill | Mục đích sử dụng | Dùng khi |
|---|---|---|
| `speckit-constitution` | Tạo hoặc cập nhật constitution chứa các nguyên tắc quản trị dự án. | Cần thiết lập hay điều chỉnh các nguyên tắc chi phối đặc tả, kế hoạch và triển khai. |
| `speckit-specify` | Tạo hoặc cập nhật `spec.md` từ mô tả tính năng bằng ngôn ngữ tự nhiên. | Bắt đầu đặc tả một tính năng mới hoặc làm rõ phạm vi ở cấp yêu cầu. |
| `speckit-clarify` | Tìm các điểm chưa rõ trong đặc tả, đặt tối đa 5 câu hỏi trọng tâm và ghi câu trả lời vào spec. | `spec.md` còn mơ hồ hoặc có quyết định quan trọng chưa được chốt. |
| `speckit-plan` | Lập kế hoạch triển khai và sinh các artifact thiết kế theo plan template. | Đặc tả đã đủ rõ để chuyển sang thiết kế kỹ thuật. |
| `speckit-tasks` | Sinh `tasks.md` có thứ tự phụ thuộc từ các artifact thiết kế hiện có. | Cần chuyển kế hoạch thành danh sách công việc có thể thực thi. |
| `speckit-analyze` | Phân tích không phá hủy tính nhất quán và chất lượng giữa `spec.md`, `plan.md` và `tasks.md`. | Sau khi tạo task, trước khi triển khai, để phát hiện thiếu sót hoặc mâu thuẫn giữa các artifact. |
| `speckit-checklist` | Tạo checklist tùy biến dựa trên yêu cầu của tính năng. | Cần tiêu chí kiểm tra chất lượng yêu cầu cho một khía cạnh cụ thể. |
| `speckit-implement` | Thực thi kế hoạch bằng cách xử lý các task trong `tasks.md`. | Các artifact đã sẵn sàng và cần bắt đầu hoặc tiếp tục triển khai. |
| `speckit-converge` | Đối chiếu codebase với spec, plan và tasks, rồi bổ sung phần việc còn thiếu vào `tasks.md`. | Sau một vòng triển khai, cần xác định và lập task cho các hạng mục chưa hoàn tất. |

Luồng thường dùng đi từ `speckit-constitution` → `speckit-specify` → `speckit-clarify` → `speckit-plan` → `speckit-tasks` → `speckit-analyze` → `speckit-implement` → `speckit-converge`. Dùng `speckit-checklist` ở bước cần kiểm tra chất lượng yêu cầu.

## 2. Codex, skill và plugin

| Skill | Mục đích sử dụng | Dùng khi |
|---|---|---|
| `openai-docs` | Tra cứu hướng dẫn chính thức về Codex, ChatGPT và OpenAI API. | Hỏi về model, cấu hình, cách dùng Codex, API, SDK hoặc tính năng OpenAI. |
| `skill-creator` | Tạo mới hoặc cập nhật một Codex skill đúng cấu trúc. | Muốn biến một quy trình lặp lại thành skill có thể tái sử dụng. |
| `skill-installer` | Liệt kê hoặc cài skill từ bộ curated hay repository GitHub. | Muốn thêm skill mới vào Codex. |
| `plugin-management:plugin-management` | Khám phá, kiểm tra quyền, kết nối hoặc gỡ plugin. | Công việc cần truy cập ứng dụng, tài khoản hay dịch vụ bên ngoài. |

## 3. Nghiên cứu và viết bài khoa học

| Skill | Mục đích sử dụng | Dùng khi |
|---|---|---|
| `vibe-research-workflow` | Điều phối quy trình nghiên cứu có AI qua coding, figure và writing. | Cần chọn công cụ hoặc tổ chức một phiên làm nghiên cứu với AI. |
| `idea-evaluator` | Đánh giá novelty, giá trị, tính khả thi và rủi ro chí mạng của ý tưởng nghiên cứu. | Trước khi cam kết theo một hướng nghiên cứu hoặc chốt phạm vi bài báo. |
| `tech-paper-template` | Xây dựng logic chain và bộ khung hoàn chỉnh cho technical paper. | Brainstorm cấu trúc bài, chuẩn bị họp với giảng viên hoặc lập paper skeleton. |
| `benchmark-paper-template` | Thiết kế cấu trúc riêng cho benchmark/evaluation paper. | Viết benchmark, lập pipeline xây dựng dữ liệu hoặc khung thí nghiệm đánh giá. |
| `deep-research` | Thực hiện literature review chuyên sâu, kiểm chứng nguồn và tổng hợp taxonomy. | Cần khảo sát lĩnh vực, lập bản đồ research landscape hoặc trả lời câu hỏi nghiên cứu bằng bằng chứng. |
| `paper-writer` | Viết nội dung bài báo từ dữ liệu, kết quả và tài liệu do tác giả cung cấp. | Cần soạn một đoạn, một section hoặc toàn bộ manuscript. |
| `intro-drafter` | Viết hoặc tái cấu trúc phần Introduction theo chuỗi lập luận học thuật. | Cần draft/outline Introduction và liên kết motivation, challenge, solution, contribution. |
| `paper-polish` | Chỉnh ngữ pháp, độ trôi chảy, academic tone và giảm văn phong máy móc. | Đã có bản nháp cần polish hoặc dịch sang tiếng Anh học thuật. |
| `pre-submission-reviewer` | Audit bài báo trước khi nộp về logic, ngôn ngữ, LaTeX và hình. | Cần review toàn diện, đặc biệt gần deadline submission. |
| `rebuttal-guidance` | Phân tích reviewer comment và đề xuất chiến lược phản hồi thuyết phục. | Chuẩn bị rebuttal hoặc response to reviewers. |

## 4. Hình ảnh, sơ đồ và figure

| Skill | Mục đích sử dụng | Dùng khi |
|---|---|---|
| `imagegen` | Tạo hoặc chỉnh sửa ảnh raster bằng AI. | Cần illustration, mockup, texture, sprite, ảnh minh họa hoặc cutout nền trong suốt. |
| `drawio-reconstruction` | Chuyển ảnh/sơ đồ tham chiếu thành file Draw.io có thể chỉnh sửa. | Cần tái dựng architecture diagram, research figure, slide hoặc UI screenshot thành `.drawio`. |
| `drawio:drawio` | Tạo sơ đồ Draw.io có thể chỉnh sửa từ Mermaid hoặc XML và xuất PNG, SVG hoặc PDF. | Cần vẽ mới sơ đồ kiến trúc, luồng, ERD, sequence diagram hoặc wireframe. |
| `figure-designer` | Tư vấn bố cục, loại biểu đồ, nhãn và kiểm soát chất lượng figure khoa học. | Thiết kế Figure 1, methodology overview hoặc biểu đồ kết quả thí nghiệm. |

## 5. Website

| Skill | Mục đích sử dụng | Dùng khi |
|---|---|---|
| `sites:sites` | Tạo, chỉnh sửa, xuất bản hoặc quản lý website bằng Sites. | Cần landing page, portfolio, dashboard, portal, tracker, game hoặc công cụ web. |
| `sites:sites-remix` | Tạo một Site mới dựa trên Site đã có. | Đã xác định Site nguồn và muốn remix thành phiên bản khác. |

## 6. Supabase và PostgreSQL

| Skill | Mục đích sử dụng | Dùng khi |
|---|---|---|
| `supabase` | Hướng dẫn toàn diện về Supabase Database, Auth, Storage, Realtime, Edge Functions và client SDK. | Bất kỳ tác vụ phát triển, tích hợp hoặc debug nào liên quan Supabase. |
| `supabase-postgres-best-practices` | Áp dụng best practice cho schema, migration, SQL, index, RLS, bảo mật và hiệu năng PostgreSQL. | Trước khi tạo/sửa đối tượng database hoặc khi chẩn đoán query chậm, lock, bloat hay lỗi phân quyền. |

Hai skill này thường được dùng cùng nhau khi thay đổi database trong một dự án Supabase.

## 7. ChatGPT Work Pets

| Skill | Mục đích sử dụng | Dùng khi |
|---|---|---|
| `work-pets:create-pet` | Tạo, kiểm tra, preview, upload và kích hoạt animated pet mới. | Muốn tạo mascot/pet tùy chỉnh trong ChatGPT Work. |
| `work-pets:pets` | Liệt kê, xem, chọn, tải xuống hoặc xóa pet hiện có. | Quản lý thư viện ChatGPT Pets. |
| `work-pets:update-pet` | Sửa tên, mô tả, sprite sheet hoặc trạng thái của pet tùy chỉnh. | Cần cập nhật hay sửa lỗi một ChatGPT Pet đã có. |

## 8. Superpowers và Ponytail

Bộ Superpowers trong `~/.agents/skills/superpowers/` được nạp dưới dạng skill cấp người dùng. Chọn tên trực tiếp như `$brainstorming` hoặc `$writing-plans`.

| Skill | Mục đích sử dụng | Dùng khi |
|---|---|---|
| `using-superpowers` | Hướng dẫn chọn và áp dụng các skill Superpowers theo từng bước công việc. | Cần làm quen với bộ Superpowers hoặc chọn quy trình phù hợp. |
| `brainstorming` | Làm rõ mục tiêu, yêu cầu và phương án thiết kế trước khi triển khai. | Bắt đầu một tính năng hoặc thay đổi hành vi cần chốt thiết kế. |
| `writing-plans` | Viết kế hoạch triển khai nhiều bước từ yêu cầu hoặc đặc tả đã rõ. | Cần xác định các thay đổi và cách kiểm tra trước khi sửa mã. |
| `executing-plans` | Thực thi kế hoạch đã viết với các mốc kiểm tra. | Triển khai theo kế hoạch có sẵn, thường trong một phiên riêng. |
| `subagent-driven-development` | Triển khai các task độc lập bằng subagent, kèm review đặc tả và chất lượng mã. | Có kế hoạch chia được thành các task độc lập và phiên hỗ trợ subagent. |
| `dispatching-parallel-agents` | Giao đồng thời các công việc có thể xử lý độc lập. | Có từ hai việc trở lên không dùng chung trạng thái và không phụ thuộc thứ tự. |
| `test-driven-development` | Viết test trước phần triển khai, rồi chạy chu trình Red–Green–Refactor. | Phát triển tính năng hoặc sửa lỗi theo TDD. |
| `systematic-debugging` | Thu thập bằng chứng, khoanh vùng và tìm nguyên nhân gốc trước khi sửa. | Gặp lỗi, test thất bại hoặc hành vi bất ngờ. |
| `requesting-code-review` | Chuẩn bị yêu cầu review dựa trên phạm vi và yêu cầu đã thống nhất. | Hoàn thành hạng mục lớn hoặc chuẩn bị merge. |
| `receiving-code-review` | Kiểm chứng nhận xét review và xác định thay đổi cần thực hiện. | Có phản hồi review cần xử lý hoặc làm rõ về kỹ thuật. |
| `verification-before-completion` | Chạy lệnh kiểm tra và đọc kết quả trước khi kết luận công việc hoàn tất. | Chuẩn bị báo đã sửa lỗi, test đã qua hoặc sẵn sàng bàn giao. |
| `using-git-worktrees` | Thiết lập hoặc xác nhận workspace Git biệt lập. | Cần làm tính năng hoặc chạy kế hoạch trong một worktree riêng. |
| `finishing-a-development-branch` | Kiểm tra trạng thái nhánh và chọn cách tích hợp, mở PR hoặc dọn worktree. | Triển khai xong và các kiểm tra đã qua. |
| `writing-skills` | Viết, chỉnh và kiểm chứng hướng dẫn của một agent skill. | Cần tạo hoặc sửa skill và kiểm tra cách agent áp dụng. |
| `ponytail` | Giữ thay đổi mã trong phạm vi nhỏ nhất đủ giải quyết yêu cầu và báo cáo ngắn gọn. | Muốn sửa lỗi, refactor, review hoặc chọn dependency mà tránh thiết kế thừa. |

## 9. Canva

| Skill | Mục đích sử dụng | Dùng khi |
|---|---|---|
| `canva:canva-apply-brand` | Tạo thiết kế Canva theo nhận diện thương hiệu từ website, logo, tài liệu hoặc thiết kế có sẵn. | Cần một ấn phẩm nhất quán với nhận diện của tổ chức hoặc sản phẩm. |
| `canva:canva-instagram-post` | Tạo post, story hoặc carousel Instagram có thể chỉnh sửa trong Canva. | Cần thiết kế một nội dung Instagram cụ thể. |
| `canva:canva-social-media-campaign` | Tạo bộ thiết kế mạng xã hội đồng bộ từ brief, hình ảnh hoặc nội dung hiện có. | Cần nhiều ấn phẩm cùng chiến dịch với định dạng và nội dung phù hợp từng kênh. |
| `canva:canva-thumbnail-maker` | Tạo thumbnail YouTube có thể chỉnh sửa từ video hoặc ảnh tĩnh. | Cần thumbnail hoặc phương án thiết kế cho một video. |

## 10. ChatGPT Pages và Space

| Skill | Mục đích sử dụng | Dùng khi |
|---|---|---|
| `pages:write-page` | Tạo hoặc chỉnh sửa tài liệu trong ChatGPT Pages. | Cần lưu báo cáo, kế hoạch hoặc ghi chú thành Page, hoặc sửa nội dung một Page. |
| `pages:maintain-space` | Cập nhật nội dung Page hoặc Space hiện có theo thông tin mới. | Nội dung đã có và cần được duy trì hoặc cập nhật theo định kỳ đã yêu cầu. |
| `pages:manage-schedules` | Xem, tạo, chỉnh hoặc gỡ lịch tự động liên quan đến Page. | Cần quản lý lịch cập nhật của một Page. |
| `pages:organize-space` | Điều chỉnh cấu trúc và cách sắp xếp nội dung trong Space. | Cần tổ chức lại các Page hoặc nhóm nội dung trong Space. |
| `pages:page-comments` | Xử lý hoặc trả lời thảo luận tại luồng bình luận gốc. | Được yêu cầu phản hồi một bình luận trên Page, slide hoặc bảng tính. |

## 11. Video và trực quan tương tác

Hai skill dưới đây có trong bộ nhớ đệm plugin. Dùng chúng khi tên xuất hiện trong danh sách skill của phiên.

| Skill | Mục đích sử dụng | Dùng khi |
|---|---|---|
| `video-tool:video-understanding` | Phân tích nội dung hình ảnh và âm thanh trong video, xác định sự kiện và mốc thời gian. | Cần xem lại bản quay màn hình, tìm đoạn quan trọng hoặc chọn điểm cắt. |
| `visualize:visualize` | Tạo biểu đồ, mô phỏng hoặc công cụ tương tác ngay trong cuộc trò chuyện. | Cần khám phá dữ liệu, so sánh lựa chọn hoặc minh họa cách một hệ thống hoạt động. |

## Chọn nhanh theo nhu cầu

| Nhu cầu | Skill nên bắt đầu |
|---|---|
| Tạo/cập nhật nguyên tắc quản trị dự án | `speckit-constitution` |
| Đặc tả một tính năng | `speckit-specify` |
| Làm rõ đặc tả còn mơ hồ | `speckit-clarify` |
| Lập kế hoạch kỹ thuật từ đặc tả | `speckit-plan` |
| Chuyển kế hoạch thành danh sách task | `speckit-tasks` |
| Kiểm tra tính nhất quán của spec/plan/tasks | `speckit-analyze` |
| Tạo checklist chất lượng yêu cầu | `speckit-checklist` |
| Triển khai các task đã lập | `speckit-implement` |
| Tìm và bổ sung phần triển khai còn thiếu | `speckit-converge` |
| Đánh giá ý tưởng nghiên cứu | `idea-evaluator` |
| Lập khung technical paper | `tech-paper-template` |
| Lập khung benchmark paper | `benchmark-paper-template` |
| Khảo sát tài liệu chuyên sâu | `deep-research` |
| Viết nội dung bài báo | `paper-writer` |
| Viết Introduction | `intro-drafter` |
| Chỉnh sửa bản thảo | `paper-polish` |
| Review trước submission | `pre-submission-reviewer` |
| Chuẩn bị rebuttal | `rebuttal-guidance` |
| Thiết kế figure khoa học | `figure-designer` |
| Dựng lại sơ đồ thành Draw.io | `drawio-reconstruction` |
| Tạo ảnh raster | `imagegen` |
| Vẽ mới sơ đồ kiến trúc hoặc sơ đồ luồng | `drawio:drawio` |
| Khảo sát yêu cầu và phương án thiết kế | `brainstorming` |
| Khoanh vùng nguyên nhân lỗi | `systematic-debugging` |
| Giữ bản sửa mã gọn và tập trung | `ponytail` |
| Xác minh kết quả trước khi bàn giao | `verification-before-completion` |
| Tạo bộ thiết kế cho chiến dịch mạng xã hội | `canva:canva-social-media-campaign` |
| Soạn tài liệu trong ChatGPT Pages | `pages:write-page` |
| Làm việc với Supabase | `supabase` |
| Viết hoặc sửa SQL/PostgreSQL | `supabase-postgres-best-practices` |
| Tạo website | `sites:sites` |
| Tạo/cập nhật skill | `skill-creator` |
| Cài thêm skill | `skill-installer` |

## Ghi chú quản lý

- Chọn skill phù hợp với từng bước công việc.
- Giữ namespace khi chọn skill của plugin, ví dụ `canva:*`, `pages:*` hoặc `sites:*`.
- Danh sách của phiên hiện tại phản ánh các skill mà Codex đã nạp. Sau khi cài hoặc gỡ nhiều skill, đối chiếu danh sách đó khi cập nhật catalog.
- Skill hướng dẫn quy trình, còn quyền truy cập dữ liệu và hành động thực tế phụ thuộc vào tool/plugin đang được kết nối.

