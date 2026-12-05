# Định dạng file câu hỏi

Mỗi câu là một file YAML. Tên file viết thường, không dấu, nối bằng gạch ngang, ví dụ `sql-having-loc-sau-gom-nhom.yml`.

## Trường chung

| Trường | Bắt buộc | Giá trị |
|---|---|---|
| `id` | có | Trùng với tên file, không có đuôi `.yml` |
| `kind` | có | `mcq` (trắc nghiệm) hoặc `sql` (bài SQL) |
| `difficulty` | có | `easy`, `medium`, `hard` |
| `specialities` | có | Danh sách gồm `general`, `DA`, `DE`, `DS`, `BI`, `BA` |
| `language` | có | `vi` |
| `author` | có | Tên ghi công |
| `source` | không | Đường dẫn nguồn tham khảo |
| `license` | có | `CC-BY-SA-4.0` |

## Trắc nghiệm (`kind: mcq`)

| Trường | Bắt buộc | Giá trị |
|---|---|---|
| `group` | có | `reasoning`, `sql`, `statistics`, `foundation` |
| `type` | có | `single-choice`, `multi-choices`, `true-false` |
| `prompt` | có | Đề bài, hỗ trợ Markdown |
| `options` | có | Danh sách 2–5 mục, mỗi mục có `text` và `correct` (true/false) |
| `explanation` | có | Giải thích đáp án |

## Bài SQL (`kind: sql`)

| Trường | Bắt buộc | Giá trị |
|---|---|---|
| `dialect` | có | `postgresql` |
| `prompt` | có | Đề bài |
| `setup` | có | Lệnh `CREATE TABLE` và `INSERT` |
| `solution` | có | Lời giải mẫu |
| `expected` | có | `columns` (danh sách tên cột) và `rows` (danh sách các dòng) |
| `ordered` | có | `true` nếu thứ tự dòng là một phần của đáp án |
| `hints` | không | Danh sách gợi ý |
| `data_source` | không | Nguồn và giấy phép của dữ liệu |
