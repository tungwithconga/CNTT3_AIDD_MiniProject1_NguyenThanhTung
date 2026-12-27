# Nhật ký Mini project 1

Đề đã chọn (`library`, `expenses` hoặc `room-booking`): `library`
Bản Antigravity: Antigravity 1.107.0
Mô hình agent đã dùng: Gemini (High)
Preset quyền (Settings > General > Global Permissions > Permission preset): Request Review
Hết hạn mức (nếu có, ghi từ lượt nào, phần nào tự làm): Không

## 1. Nhật ký làm việc với agent (AI-2)

Mỗi lượt gửi cho agent một dòng, đánh số 1, 2, 3... theo thứ tự gửi. Cột Bước ghi `Brainstorm`, `Plan` hoặc `Task k` (ví dụ `Task 3`). Lượt Brainstorm là các lượt hỏi đáp tới khi agent ghi spec; lượt Plan và lượt đầu của mỗi task gửi ở một hội thoại mới. Cột "Agent đáp" tóm tắt câu agent hỏi (giữ dấu ?), điều agent đề xuất, hoặc việc agent đã làm (tệp nào, lệnh nào, kết quả agent báo). Cột "Quyết định chốt" ghi điều đã chốt sau lượt đó (để trống nếu chưa chốt gì).

| Lượt | Bước | Mình gửi gì (tóm tắt) | Agent đáp: hỏi gì, đề xuất gì, làm gì | Quyết định chốt |
|---|---|---|---|---|
| 1 | Brainstorm | Gửi lời giao mở hỏi đáp cố định của đề `library` | Đọc `docs/contract.md`, `AGENTS.md`, `data/*.json` và hỏi: "Chị Ngọc muốn tìm sách theo tên sách, theo tác giả, hay tìm chung cả hai trường?" (khuyên tìm chung cả hai). | Tìm chung cả tên sách và tác giả. |
| 2 | Brainstorm | Trả lời ngắn: tìm cả tên sách và tác giả theo tin nhắn chị Ngọc | Hỏi tiếp: "Khi so khớp từ khóa có cần bỏ dấu tiếng Việt và không phân biệt hoa thường không?" (khuyên có bỏ dấu và không phân biệt hoa thường). | Tìm không phân biệt hoa thường và bỏ dấu tiếng Việt. |
| 3 | Brainstorm | Trả lời ngắn: có bỏ dấu, không phân biệt hoa thường và báo rõ còn hay hết bản | Hỏi tiếp: "Kết quả nên giữ thứ tự trong `books.json`, in trạng thái `còn (x/y)` hoặc `hết (0/y)`, không tìm thấy in `Không tìm thấy sách phù hợp` (mã thoát 0), thiếu từ khóa báo lỗi cách dùng (mã thoát 1) có ổn không?" | Chốt định dạng in `còn (x/y)` / `hết (0/y)`, không thấy in thông báo mã thoát 0, thiếu từ khóa mã thoát 1. |
| 4 | Brainstorm | Trả lời ngắn: đồng ý định dạng, không phân trang, không làm lệnh thêm/sửa sách | Nêu 2 cách làm: (1) lệnh riêng `search <từ khóa>` (khuyên dùng) và (2) thêm cờ `books --search`. Trình bày lại thiết kế tổng thể gồm 4 lệnh hợp đồng + `search`, rồi hỏi: "Điều gì sai hoặc còn thiếu?" | Chọn phương án 1 (`search <từ khóa>`), chốt phạm vi và ngoài phạm vi. |
| 5 | Brainstorm | Xác nhận thiết kế đúng và yêu cầu ghi spec vào `docs/specs/library.md` | Tạo `docs/specs/library.md` với trạng thái chờ duyệt, không sửa tệp khác, không commit và dừng lại. | Hoàn tất bản nháp `docs/specs/library.md` để tự duyệt AI-0. |
| 6 | Plan | Gửi lời giao lập plan cố định ở hội thoại mới | Đọc `docs/specs/library.md`, `docs/contract.md`, `AGENTS.md` và ghi `docs/plans/library.md` gồm 5 task nhỏ có `Files`, `Interfaces`, `Run`/`Expected`, dừng lại không viết mã. | Hoàn tất bản nháp `docs/plans/library.md` để tự duyệt AI-0. |
| 7 | Task 1 | Gửi lời giao làm Task 1 ở hội thoại mới | Tạo `src/library.js` (`normalizeCode`, `availableCopies`, `listBooks`), cập nhật `src/app.js` điều phối `books`; chạy `node scripts/try.js books` (8 dòng, mã thoát 0) và `node scripts/try.js unknown` (mã thoát 1). | Xong Task 1, chờ tự kiểm và commit. |
| 8 | Task 2 | Gửi lời giao làm Task 2 ở hội thoại mới | Tạo `src/borrow.js`, cập nhật `src/app.js`; chạy các lệnh `borrow`. Phát hiện khi test lỗi `borrow s99 BD01` agent in chữ hoa `S99` thay vì giữ nguyên `s99`. | Cần gửi lượt sửa lỗi giữ nguyên chữ người dùng gõ. |
| 9 | Task 2 | Gửi `Còn lỗi:` báo `borrow s99 BD01` in `S99` thay vì `s99` theo hợp đồng | Sửa `src/borrow.js` dùng `rawBook` và `rawReader` đã trim trong câu lỗi `Không có sách`/`Không có bạn đọc`; chạy lại đủ 10 lệnh `Run:` của Task 2 đều khớp `Expected:`. | Xong Task 2 đúng thứ tự 6 lỗi và giữ nguyên chữ người dùng gõ. |
| 10 | Task 3 | Gửi lời giao làm Task 3 ở hội thoại mới | Tạo `src/return.js`, cập nhật `src/app.js`; chạy 5 lệnh kiểm `return` (đúng hạn, trễ hạn chữ thường, thiếu mã, không có phiếu, đã trả) đều khớp `Expected:`. | Xong Task 3, chờ tự kiểm và commit. |
| 11 | Task 4 | Gửi lời giao làm Task 4 ở hội thoại mới | Tạo `src/overdue.js`, cập nhật `src/app.js`; chạy `node scripts/try.js overdue`, chuỗi trả hết phiếu quá hạn và `npm test` (18/18 ca qua). | Xong Task 4, đủ 18/18 test hợp đồng. |
| 12 | Task 5 | Gửi lời giao làm Task 5 ở hội thoại mới | Tạo `src/search.js`, thêm dòng `search` vào `USAGE` của `src/app.js`, bổ sung lệnh thử vào `AGENTS.md`; chạy 6 lệnh `search` và `npm test` (18/18 ca qua). | Xong Task 5, đủ cả 4 lệnh hợp đồng và lệnh mới `search`. |

## 2. Duyệt spec và plan (AI-0)

Mỗi chỗ đã đọc kỹ khi duyệt là một dòng: chỗ giữ nguyên vì đúng, chỗ tự sửa hoặc thêm. Cột Tài liệu ghi `Spec` hoặc `Plan`. Quyết định ghi `Giữ`, `Sửa` hoặc `Loại bỏ`. Lý do dẫn hợp đồng, dữ liệu hoặc lệnh đã chạy.

| STT | Tài liệu | Chỗ | Quyết định | Lý do |
|---|---|---|---|---|
| 1 | Spec | Dòng tiêu đề trạng thái và người duyệt | Sửa | Đổi từ `Người duyệt: (chờ) · Trạng thái: chờ duyệt` sang `Người duyệt: Nguyễn Thành Tùng · Trạng thái: đã duyệt` sau khi đối chiếu toàn bộ hợp đồng và dữ liệu. |
| 2 | Spec | Tiêu chí 2, 4, 8, 9 (nhóm `borrow` và trường hợp biên) | Sửa | Đối chiếu `docs/contract.md` mục 3.2 và `data/loans.json`: bổ sung rõ BD05 có phiếu `PM008` hạn đúng 18/12/2026 chưa quá hạn, trường hợp mã viết thường `s03 bd05`, và ca ưu tiên lỗi `borrow S02 BD04` / `borrow S02 BD03` (S02 hết bản nhưng lỗi quá hạn và đủ 3 cuốn phải báo trước). |
| 3 | Spec | Tiêu chí 6 (`borrow s99 BD01`) | Sửa | Theo `docs/contract.md` mục 1, câu lỗi "Không có ..." phải in lại đúng chữ người dùng gõ đã bỏ khoảng trắng hai đầu (`Không có sách s99`), không viết hoa thành `S99`. |
| 4 | Spec | Tiêu chí 20–25 (lệnh mới `search`) và mục Ngoài phạm vi | Giữ | Khớp tin nhắn thêm của chị Ngọc (`search mang`, `search hung`, `search web`, `search du lieu`, báo rõ `còn`/`hết`, chặn thêm/sửa sách và phân trang ở Ngoài phạm vi). |
| 5 | Plan | Thứ tự 5 task và mục `Interfaces` | Giữ | Task 1 tạo `src/library.js`, các task 2–5 chỉ `Consumes` từ `src/store.js`, `src/dates.js` và task đứng trước; không task nào ôm cả ứng dụng. |
| 6 | Plan | Lệnh `Run:` / `Expected:` của Task 2 và Task 5 | Sửa | Bổ sung đủ các lệnh kiểm cho tiêu chí nối lệnh `borrow S02 BD05 + books` (chứng minh lỗi không đổi dữ liệu) và `search du lieu` (tìm nhiều từ không dấu), đảm bảo mọi tiêu chí trong spec đều có lệnh kiểm cụ thể. |

## 3. Kiểm từng task (AI-0)

Mỗi task của plan một dòng, ghi sau khi đã tự chạy lệnh kiểm và đọc diff, trước khi commit task đó. Cột Commit ghi 7 ký tự đầu mã commit `Task k` (`git log --oneline`). Cột Ai làm ghi `Agent` hoặc `Tự làm` (khi hết hạn mức). Cột Lệnh kiểm ghi lệnh đã chạy trong dấu `` ` ``. Quyết định ghi `Giữ` (nhận bản agent), `Sửa` (sửa tay hoặc gửi một lượt `Còn lỗi:`) hoặc `Loại bỏ` (bỏ phần agent làm thừa hoặc sai). Ghi chú nói đã sửa gì, bỏ gì, vì sao.

| Task | Commit | Ai làm | Lệnh kiểm đã chạy | Kết quả | Quyết định | Ghi chú |
|---|---|---|---|---|---|---|
| Task 1 | `804fc8a` | Agent | `node scripts/try.js books`, `node scripts/try.js unknown` | In đủ 8 dòng sách đúng số bản còn (mã thoát 0); lệnh lạ in `Cách dùng:` (mã thoát 1) | Giữ | Đọc `git diff` thấy chỉ tạo `src/library.js` và sửa `src/app.js`, không chạm `data/`. |
| Task 2 | `d003ce6` | Agent | `node scripts/try.js borrow S03 BD05 + books`, `node scripts/try.js borrow s99 BD01`, `node scripts/try.js borrow S02 BD04`, `node scripts/try.js borrow S02 BD05 + books` | Tạo PM010 giảm S03 còn 1/3; lỗi `Không có sách s99`, lỗi quá hạn BD04 và lỗi hết bản S02 giữ nguyên dữ liệu | Sửa | Gửi lượt `Còn lỗi:` sửa câu lỗi `Không có sách` giữ nguyên chữ `s99` người dùng gõ thay vì ép hoa `S99`; kiểm tra lại đủ 10 lệnh `Run:` đều đạt. |
| Task 3 | `7a32d8c` | Agent | `node scripts/try.js return PM004`, `node scripts/try.js return pm003`, `node scripts/try.js return PM001`, `node scripts/try.js return PM999` | Trả đúng hạn, trả trễ 8 ngày (nhận chữ thường), báo đã trả 02/12/2026 và không có phiếu PM999 đều đúng hợp đồng | Giữ | Đọc `git diff` chỉ có `src/return.js` và 2 dòng điều phối trong `src/app.js`, dùng `today()` và `daysBetween`. |
| Task 4 | `9d0f461` | Agent | `node scripts/try.js overdue`, `node scripts/try.js return PM003 + return PM009 + overdue`, `npm test` | Liệt kê PM003 (trễ 8 ngày), PM009 (trễ 3 ngày); trả hết thì báo không có phiếu quá hạn; `npm test` qua 18/18 ca | Giữ | Kiểm tra `git status --short` chỉ có `src/overdue.js` và `src/app.js`; bộ test hợp đồng đạt 18/18. |
| Task 5 | `089a76a` | Agent | `node scripts/try.js search mang`, `node scripts/try.js search hung`, `node scripts/try.js search web`, `node scripts/try.js search du lieu`, `node scripts/try.js search python`, `node scripts/try.js search`, `npm test` | Tìm không dấu theo tên và tác giả đúng, phân biệt `còn`/`hết`, thiếu từ khóa mã thoát 1, `npm test` qua 18/18 ca | Giữ | Đọc `git diff` gồm `src/search.js`, cập nhật `USAGE` trong `src/app.js` và thêm lệnh thử `search` vào `AGENTS.md`; `data/` không đổi. |

## 4. Yêu cầu đã gửi

### Lượt 1

```text
Mình muốn hỏi đáp trước khi làm, chưa viết code. Repo đã có hợp đồng 4 lệnh trong docs/contract.md (giữ nguyên, không đổi) và file quy ước AGENTS.md. Yêu cầu của chị Ngọc: "Thư viện câu lạc bộ đang ghi mượn trả bằng sổ tay, cuối tuần chị dò sổ mới biết ai giữ sách quá hạn. Em làm giúp chị chương trình mượn, trả sách theo quy định của câu lạc bộ. À, các bạn hay nhắn hỏi thư viện có sách về chủ đề này chủ đề kia không, chị toàn phải mở sổ dò từng dòng."
Hãy đọc dự án rồi hỏi mình từng câu một về phần chưa rõ, mỗi câu kèm vài phương án và phương án bạn khuyên. Dừng lại chờ mình trả lời; mình trả lời ngắn.
Khi đã đủ, nêu các cách làm kèm đề xuất để mình chọn, rồi trình bày lại thiết kế; cuối phần trình bày hỏi "Điều gì sai hoặc còn thiếu?".
Chỉ khi mình xác nhận mới ghi spec vào docs/specs/library.md. Dưới tiêu đề ghi một dòng "Người duyệt: (chờ) · Trạng thái: chờ duyệt". Ba mục: User story ("Là ..., mình muốn ..., để ..."); Tiêu chí chấp nhận (đánh số; mỗi tiêu chí ghi lệnh node scripts/try.js trong dấu backtick → kết quả in ra đúng từng chữ trong dấu backtick → mã thoát; có cả trường hợp lỗi); Ngoài phạm vi.
Không sửa tệp nào khác, không commit. Ghi spec xong thì dừng, chưa lập plan.
```

### Lượt 2

```text
Tìm chung cả tên sách và tác giả nhé, vì các bạn hay hỏi cả chủ đề như "mạng" lẫn tên tác giả như "thầy Hùng".
```

### Lượt 3

```text
Cần bỏ dấu tiếng Việt và không phân biệt hoa thường vì nhiều bạn gõ chữ thường không dấu. Kết quả báo rõ sách còn hay hết bản luôn.
```

### Lượt 4

```text
Ổn rồi, giữ nguyên thứ tự sách trong books.json, không cần phân trang hay sắp xếp cầu kỳ. Thêm hay sửa sách thì chị Ngọc tự sửa tệp, chưa cần lệnh.
```

### Lượt 5

```text
Đúng rồi, chọn phương án 1 với lệnh search <từ khóa> và giữ nguyên các phần đã chốt. Không thiếu gì, ghi spec vào docs/specs/library.md nhé.
```

### Lượt 6

```text
Lập plan cho spec đã duyệt docs/specs/library.md (mình đã sửa trực tiếp trong tệp và đã commit). Đọc lại spec, docs/contract.md và AGENTS.md rồi lưu plan vào docs/plans/library.md.
Đầu plan ghi một dòng **Spec:** `docs/specs/library.md`. Chia thành các task nhỏ, mỗi task có tiêu đề "### Task N: tên", mục **Files:** (Create hoặc Modify từng tệp), mục **Interfaces:** (Consumes chỉ nhắc task đứng trước; Produces), rồi các bước. Task nào cũng có dòng Run: với lệnh trong dấu backtick và dòng Expected: với kết quả cụ thể; không viết "chạy ổn", "đảm bảo...". Mỗi tiêu chí của spec phải có lệnh kiểm ở một task nào đó. Bước cuối của mỗi task là dừng để mình đọc diff, không có bước commit.
Không viết mã, không sửa tệp nào khác, không commit. Viết plan xong thì dừng, chưa làm theo plan.
```

### Lượt 7

```text
Làm Task 1 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.
```

### Lượt 8

```text
Làm Task 2 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.
```

### Lượt 9

```text
Còn lỗi: chạy `node scripts/try.js borrow s99 BD01` in ra `Không có sách S99` thay vì `Không có sách s99` theo hợp đồng (câu lỗi "Không có ..." phải giữ đúng chữ người dùng gõ đã bỏ khoảng trắng hai đầu). Sửa đúng chỗ đó, chạy lại lệnh kiểm, không làm thêm việc khác.
```

### Lượt 10

```text
Làm Task 3 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.
```

### Lượt 11

```text
Làm Task 4 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.
```

### Lượt 12

```text
Làm Task 5 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.
```
