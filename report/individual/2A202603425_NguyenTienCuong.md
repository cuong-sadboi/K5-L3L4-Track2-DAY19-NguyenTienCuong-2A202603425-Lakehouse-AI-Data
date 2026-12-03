# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Nguyễn Tiến Cường
- MSSV: 2A202603425
- Lớp: L3A
- Repo bài nộp: https://github.com/cuong-sadboi/K5-L3L4-Track2-DAY19-NguyenTienCuong-2A202603425-Lakehouse-AI-Data
- Commit được nộp: `03302f8` (code + log); báo cáo nằm ở commit ngay sau đó
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.15.2 · Windows 11 (10.0.26300) · numpy 2.5.4 · pytest 9.2.0. File `lab/config/requirements.txt` ghim `numpy==2.0.2` và `pytest==8.4.2` (giữ nguyên không sửa vì thuộc danh sách khóa trong `lab/config/FROZEN.sha256`), nhưng `numpy 2.0.2` chưa có wheel dựng sẵn cho Python 3.15 nên môi trường đã cài hai phiên bản tương thích mới hơn là `numpy 2.5.4` và `pytest 9.2.0`.

## 2. Tóm tắt cách làm

Trong Lab 19, `run_manifest.json` ghim `run_id`, `table` và `snapshot_id` cùng với `model_id`, `dimension`, `prompt_version` và `index_version` để một lượt chạy RAG/agent cũ luôn tái lập được đúng snapshot dữ liệu đầu vào và cấu hình embedding của mình. Khi điều tra lịch sử, thao tác đọc snapshot cũ bằng `read_rows(snapshot_id=...)` là time travel chỉ đọc nên giữ nguyên `current-snapshot-id` ở bản mới nhất, khác với rollback vốn là một commit ghi metadata mới để dời con trỏ bảng về snapshot cũ cho mọi reader. Khi xóa dữ liệu, `logical_delete` chỉ ẩn dòng ở snapshot mới trong khi snapshot cũ và data file bất biến vẫn còn trên đĩa; chỉ sau khi chạy đủ `expire_snapshots` rồi `remove_orphan_files` thì file vật lý không còn được tham chiếu mới bị xóa thật. Với tầng vector, `reembed_incremental` dùng khóa tổng hợp `(chunk_hash, model_id, dimension)` nên các chunk giữ nguyên nội dung được tái sử dụng vector cũ, đồng thời các bản vector cũ và mới theo model hoặc chiều MRL khác nhau vẫn tồn tại song song khi cutover.

- Checkpoint đã hoàn thành: CP0, CP1 (M1), CP2 (M2), CP3 (M3), CP4 (M4), CP5 (M5) và Stretch S1 (v2→v3).
- Giới hạn mô phỏng:
  - Engine mô phỏng lưu metadata, manifest và sidecar (`puffin/dv-*.json`) bằng JSON và dữ liệu bằng JSONL thay cho Parquet/Avro/Puffin nhị phân của Iceberg thật; catalog dùng khóa file cục bộ kết hợp `os.replace` thay cho REST Catalog phân tán; `bucket_transform` dùng MD5 thay cho Murmur3.
  - `DeterministicMrlEmbedder` tạo vector xác định từ hash của từng token (không tải model Qwen và không đánh giá chất lượng truy hồi ngữ nghĩa); hàm `replace_rows_by_key` (`lakehouse_engine.py:344-373`) ghi lại toàn bộ 8 dòng ra một data file mới thay vì chỉ viết lại phần thay đổi.
  - Sau khi chạy `remove_orphan_files()`, file dữ liệu chứa `CHUNK-RECALL-01` đã bị xóa vật lý khỏi đĩa, nhưng ID `CHUNK-RECALL-01` vẫn còn dấu vết trong metadata của snapshot 1003 (`summary.deleted-chunk-ids`), các file metadata/manifest cũ trên đĩa và file nguồn `lab/raw-data/logix_recalled_chunk.json`.

## 3. Kết quả và bằng chứng

Code: [template.py](../../lab/src/template.py) · Log: [core](../../lab/results/pytest-core.txt) (8 passed), [edge](../../lab/results/pytest-edge.txt) (20 passed), [stretch](../../lab/results/pytest-stretch.txt) (2 passed) · Manifest: [run_manifest.json](../../lab/results/run_manifest.json) · FROZEN OK 17/17

### M1 — Time Travel và Run Manifest

- Kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q` → 2 passed · commit `253a888`
- Quan sát: snapshot v1 = 1001, v2 = 1002; đọc 1001 ra "1.5%", bản mới nhất ra "2.0%"; current snapshot vẫn là 1002; 8 chunk hash
- Giải thích: `snapshot_id` chọn phiên bản cho riêng câu query đó, không ghi metadata hay commit gì, nên `current-snapshot-id` của bảng vẫn là 1002. Rollback thì là một commit: nó ghi file metadata mới và dời con trỏ về 1001, nên mọi người đọc "latest" đều thấy 1.5%. Vì vậy lab dùng time travel để điều tra đầu vào hôm qua mà không làm cả hệ thống quay lại chính sách cũ.

### M2 — Direct Path và Catalog

- Kiểm tra: `-k m2` → 1 passed · commit `1577df2`
- Quan sát: đọc trực tiếp 8 dòng; ghi trực tiếp bị `PermissionError`; ghi qua catalog → 9 dòng, snapshot 1001 → 1002; reader trực tiếp sau đó vẫn thấy 8 dòng
- Giải thích: Catalog giữ con trỏ tới file metadata hiện hành và cập nhật con trỏ đó một cách nguyên tử (có khóa file và kiểm tra version kiểu CAS), nên mọi thao tác ghi qua catalog mới an toàn. Đường dẫn trực tiếp chỉ trỏ thẳng vào một file metadata cố định, không có cơ chế công bố phiên bản mới; trong engine mô phỏng, `DirectPathTableReader.write_rows` luôn ném `PermissionError` (`lakehouse_engine.py:187`). Reader trực tiếp sau đó vẫn thấy 8 dòng vì nó bị ghim vào file metadata ở lần commit trước (metadata version `v2`, `v2-<uuid>.metadata.json`, có `current-snapshot-id` = `1001`): lần ghi qua catalog không sửa file đó mà tạo file metadata mới ở version `v3` (`v3-<uuid>.metadata.json`) với snapshot id tiến từ `1001 → 1002`, rồi dời con trỏ trong `catalog.json` — file mà reader trực tiếp không bao giờ đọc.

### M3 — Delete-But-Still-There

- Kiểm tra: `-k m3` → 2 passed · commit `fc9ad1f`
- Quan sát: snapshot 1001 (v1), 1002 (chunk thu hồi), 1003 (delete). Sau delete: bản mới nhất không có chunk, 1002 vẫn có, file còn. Sau expire (bỏ 1001, 1002): đọc 1002 báo `KeyError`, file vẫn còn. Sau cleanup: file chứa chunk thu hồi bị xóa
- Giải thích: Logical delete tạo snapshot 1003 không còn `CHUNK-RECALL-01`, nhưng snapshot 1002 và file dữ liệu chứa nó vẫn giữ nguyên. Lệnh `expire_snapshots(keep_last=1)` gỡ cả hai snapshot `1001` và `1002` khỏi danh sách snapshot trong metadata hiện hành (`expired_snapshot_ids = [1001, 1002]`, nên đọc `1002` qua API catalog báo `KeyError`) nhưng chưa đụng tới file trên đĩa; chỉ `remove_orphan_files()` mới xóa vật lý file vì lúc này không còn snapshot sống nào tham chiếu tới nó (ở Iceberg production, `expire_snapshots` thường tự dọn luôn file không còn được tham chiếu, còn engine mô phỏng tách riêng bước `remove_orphan_files()`). Chunk thu hồi phải nằm ở file riêng vì cleanup xóa theo cả file: nếu nằm chung với 8 chunk v1 thì file đó vẫn được snapshot 1003 dùng và không bao giờ bị xóa. Sau cleanup, file chứa nội dung chunk đã mất nhưng ID `CHUNK-RECALL-01` vẫn còn trong metadata (`deleted-chunk-ids` của snapshot 1003 và các file metadata/manifest cũ trên đĩa) và trong file nguồn ở `lab/raw-data`; trong bài lab này `CHUNK-RECALL-01` không được embed và cũng không xuất hiện trong log pytest, nhưng ở hệ thống thật, các bản sao bên ngoài như vector index/embedding hoặc log ứng dụng cũng là rủi ro rò rỉ cần dọn đồng bộ.

### M4 — Hash-Keyed Incremental Re-Embed

- Kiểm tra: `-k m4` → 2 passed · commit `974beaa`
- Quan sát: số lần gọi embedder 8 / 2 / 8; tổng 18 hàng; có cả 64d và 128d
- Giải thích: Lượt v2 có 8 chunk, nhưng khóa là `(chunk_hash, model_id, dimension)` và hash được tính từ text, nên 6 chunk không đổi nội dung trùng khóa cũ và được dùng lại; chỉ 2 chunk COD đổi text mới có hash mới và phải gọi embedder. Nếu khóa theo `chunk_id`, 2 chunk COD vẫn giữ id cũ nên bị bỏ qua: lượt v2 gọi embedder 0 lần và index vẫn giữ vector của bản 1.5%, đúng kiểu lỗi trả lời sai chính sách. Còn hàng 64d vẫn phải giữ vì index đang chạy (và `run_manifest` ghim `dimension: 64`) truy vấn bằng vector 64d, không so được với 128d, nên hai bản phải chạy song song cho tới khi chuyển hẳn sang index mới và vẫn còn đường quay lại.

### M5 — Partition Pruning

- Kiểm tra: `-k m5` → 1 passed · commit `6b3b520`
- Quan sát: 4 file; lọc HN-CG + vùng HN: đọc 1, bỏ qua 3, ra CHUNK-COD-01A, CHUNK-COD-01B; chỉ lọc vùng HN: đọc 2, bỏ qua 2; bucket HN-CG=1, HN-DD=0, SG-Q1=0, DN-HC=3
- Giải thích: Pruning dựa vào partition summary được tính sẵn lúc append dòng (`_partition_summary_for_rows`, `lakehouse_engine.py:256`) và lưu ngay vào manifest của từng data file (`lakehouse_engine.py:304`), gồm tập giá trị `bucket(4, depot_id)` và `truncate(2, region)` của các dòng trong file; khi lập kế hoạch đọc, `explain_pruning` chỉ cần đọc summary đó ra để so điều kiện lọc (`lakehouse_engine.py:637`) và bỏ qua các file không khớp mà không cần mở file data. Khi chỉ lọc vùng HN thì không có điều kiện bucket, nên việc trùng bucket 0 không ảnh hưởng: file SG bị loại vì prefix của nó là `SG` (từ `SG-SOUTH`), còn file HN-DD có prefix `HN` (từ `HN-CENTRAL`) nên được giữ. Bucket là hash nên trùng là bình thường: trùng chỉ làm đọc dư file (lọc theo `HN-DD` sẽ phải mở cả file `SG-Q1`), còn kết quả vẫn đúng vì sau đó engine vẫn lọc từng dòng.

### Stretch S1: v2→v3 (+5)

- Kiểm tra: `-m stretch` → 2 passed · commit `035a3e1`
- Quan sát: format-version 3; snapshot v2 đọc 8 dòng, v3 đọc 7; 1 file sidecar `dv-*.json` xóa `_row_id` 8 (CHUNK-SLA-04B)
- Giải thích: File `dv-*.json` thay cho việc viết lại file data: file gốc 8 dòng giữ nguyên, sidecar chỉ ghi "trong file này, dòng có `_row_id` 8 đã bị xóa". Còn ở Iceberg v2 (suy ra từ nhánh `else` tại `lakehouse_engine.py:480`, không chạy trực tiếp trong kịch bản S1 vì bảng đã nâng lên v3 trước khi xóa), khi chunk nằm chung file với 7 dòng khác, engine sẽ ghi một position-delete file (`data/pos-delete-*.jsonl`) đánh dấu theo vị trí `(file_path, pos)`. `_row_id` là định danh cố định gán cho mỗi dòng lúc ghi, không phụ thuộc vị trí, nên reader chỉ cần bỏ qua dòng có id nằm trong sidecar (Iceberg thật thì deletion vector là bitmap vị trí trong file Puffin nhị phân, còn `_row_id` dùng cho row lineage). Snapshot v2 không bị ảnh hưởng vì `logical_delete` tạo snapshot mới: manifest-list của snapshot cũ không trỏ tới sidecar và file data không bị sửa, nên đọc nó vẫn ra 8 dòng.

## 4. Quyết định kỹ thuật

- **Quyết định chọn:** Trong `reembed_incremental` (`lab/src/template.py:291`), tôi chọn **luôn tính lại `compute_chunk_hash(chunk["text"])` từ nội dung text** thay vì tin vào trường `chunk["chunk_hash"]` có sẵn (khác với gợi ý rút gọn `chunk.get("chunk_hash") or compute_chunk_hash(chunk["text"])` trong `docs/student_guide.md`).
- **Đầu vào / đầu ra và cơ chế:** Đầu vào là danh sách `chunks` (có thể chứa `chunk_hash` cũ hoặc bị lệch sau khi sửa text) cùng `existing_embeddings`, `embedder`, `model_id` và `dimension`; đầu ra là danh sách vector giữ nguyên các dòng cũ và chỉ gọi `embedder.embed` cho những bộ `(compute_chunk_hash(text), model_id, dimension)` chưa xuất hiện. Nếu tin vào `chunk_hash` có sẵn khi text đã bị sửa nhưng hash chưa cập nhật, khóa cũ vẫn khớp nên chunk bị coi là không đổi và giữ nguyên vector của nội dung cũ — gây lỗi im lặng giống sự cố trả lời sai chính sách `1.5%` / `2.0%`.
- **Đánh đổi và bằng chứng đo thực tế:** Việc tính lại SHA-256 làm tốn thêm một chút CPU cho mỗi chunk khi quét, nhưng đổi lại đảm bảo tính đúng đắn tuyệt đối của khóa nội dung và chi phí rất nhỏ so với bước embed. Kết quả tự đo bằng `timeit` trên máy thật: `compute_chunk_hash` mất khoảng **880 ns/lần**, trong khi `DeterministicMrlEmbedder.embed` mất khoảng **838 µs/lần** (chậm hơn gần 950 lần).
- **Phân biệt mô phỏng và production:** `DeterministicMrlEmbedder` trong lab chỉ là bản giả lập chạy cục bộ trên CPU bằng numpy và token hash; trong hệ thống production dùng model neural thật trên GPU hoặc gọi qua API, mỗi lần embed tốn từ vài mili giây đến hàng chục mili giây và phát sinh chi phí token/tính toán, nên chưa tới 1 µs (khoảng 880 ns) để tính lại SHA-256 gần như bằng không.

## 5. Khó khăn và cách xử lý

1. **`numpy==2.0.2` chưa có wheel dựng sẵn cho Python 3.15.2 trên Windows**
   - **Hiện tượng:** `lab/config/requirements.txt` ghim `numpy==2.0.2`, nhưng pip không tìm thấy wheel dựng sẵn nào của bản này cho Python 3.15.2: khi chỉ cho phép cài từ wheel, pip báo `No matching distribution found for numpy==2.0.2` và chỉ liệt kê các bản `2.5.2`–`2.5.5`. Nếu cài thẳng theo `requirements.txt`, pip sẽ phải build `numpy 2.0.2` từ source; tôi không chạy bước build này.
   - **Cách tái hiện:** Chạy `python -m pip install --dry-run --only-binary=:all: --no-deps numpy==2.0.2` trên Python 3.15.2 (`--dry-run` chỉ kiểm tra, không cài gì).
   - **Cách xử lý:** Giữ nguyên `lab/config/requirements.txt` (vì nằm trong `FROZEN.sha256`) và dùng `numpy 2.5.4`, `pytest 9.2.0` đã cài sẵn trên máy (đều có wheel cho Python 3.15).
   - **Kiểm tra lại:** Chạy `python lab/tools/check_frozen.py` (đạt `FROZEN OK 17/17`), chạy smoke run `python lab/src/template.py` và toàn bộ 3 bộ test (`pytest-core` 8 passed, `pytest-edge` 20 passed, `pytest-stretch` 2 passed).

2. **`Tee-Object` trong Windows PowerShell 5.1 ghi log ở mã hóa UTF-16 LE**
   - **Hiện tượng:** Lệnh lưu log trong `docs/student_guide.md` (dòng 163–164) dùng `Tee-Object -FilePath`. Trên Windows PowerShell 5.1, lệnh này ghi file ở mã hóa UTF-16 LE (hai byte đầu `FF FE`) thay vì UTF-8, nên git coi file log là file nhị phân và `git diff` không hiện được nội dung. Lỗi này được phát hiện khi Claude Code chạy thử lệnh với một chuỗi mẫu trước khi tôi lưu log thật, nên không có file log nào trong `lab/results/` bị ghi ở UTF-16.
   - **Cách tái hiện:** Trên PowerShell 5.1, ghi thử ra một file tạm rồi xem byte đầu (không đụng tới log thật): `"test" | Tee-Object -FilePath $env:TEMP\tee-test.txt | Out-Null; Format-Hex $env:TEMP\tee-test.txt; Remove-Item $env:TEMP\tee-test.txt`. Dòng đầu của `Format-Hex` bắt đầu bằng `FF FE 74 00 65 00`.
   - **Cách xử lý:** Thay `-FilePath` bằng `Tee-Object -Variable log; $log | Set-Content -Encoding utf8 <file log>`: output vẫn hiện trên terminal, rồi được ghi nguyên trạng ra `lab/results/pytest-core.txt`, `pytest-edge.txt` và `pytest-stretch.txt` ở dạng UTF-8 (PowerShell 5.1 tự thêm BOM `EF BB BF`), không chỉnh sửa nội dung kết quả test.
   - **Kiểm tra lại:** Cả 3 file log đều bắt đầu bằng `EF BB BF` (xem bằng `Format-Hex lab/results/pytest-core.txt | Select-Object -First 1`), và dòng summary khớp với lần chạy: core `8 passed, 2 deselected`, edge `20 passed`, stretch `2 passed, 8 deselected`.

## 6. Tự đánh giá và sử dụng AI

| Tiêu chí | Điểm tối đa | Tự đánh giá | Bằng chứng |
|---|---:|---|---|
| M1 — Time Travel và Run Manifest | 25 | 25/25 | 2 test M1 (`pytest-core.txt`), `run_manifest.json`, commit `253a888` |
| M2 — Direct Path và Catalog | 10 | 10/10 | 1 test M2 (`pytest-core.txt`), commit `1577df2` |
| M3 — Delete-But-Still-There | 25 | 25/25 | 2 test M3 (`pytest-core.txt`), commit `fc9ad1f` |
| M4 — Hash-Keyed Incremental Re-Embed | 25 | 25/25 | 2 test M4 (`pytest-core.txt`), commit `974beaa` |
| M5 — Partition Pruning | 15 | 15/15 | 1 test M5 (`pytest-core.txt`), commit `6b3b520` |
| **Tổng điểm chính** | **100** | **100/100** | 8/8 test core, 20/20 edge + frozen, FROZEN OK 17/17, `run_manifest.json` |
| S1 — Stretch v2→v3 (tách riêng) | +5 | +5/5 | 2 test stretch (`pytest-stretch.txt`), commit `035a3e1` |

- **Phần chưa đạt:** Không có tiêu chí core (M1–M5) hay stretch (S1) nào chưa đạt theo kết quả tự kiểm thử (`100/100` điểm chính + `+5/5` bonus tách riêng). Về phạm vi môi trường, bài chạy trên Python 3.15.2 với `numpy 2.5.4`/`pytest 9.2.0` thay cho bản ghim trong `requirements.txt`, và file SQL tham khảo DuckDB (`docs/references/duckdb/iceberg_duckdb_reference.sql`) mới dừng ở mức đọc đối chiếu khái niệm chứ chưa chạy thực nghiệm trên cụm Iceberg/DuckDB thật.
- **Sử dụng AI:**
  - **Công cụ đã dùng:** Claude Code (model Claude Opus 5.5) trong quá trình làm bài, cùng trợ lý AI để rà soát và hoàn thiện cấu trúc báo cáo. Với log, AI chỉ gợi ý lệnh; tôi tự chạy lệnh và tự lưu 3 file log cùng `run_manifest.json` trong `lab/results/`.
  - **Phần AI hỗ trợ:** Hỗ trợ đọc hiểu và tóm tắt yêu cầu đề, gợi ý và triển khai code trong `lab/src/template.py` theo từng milestone (thể hiện qua dòng `Co-Authored-By: Claude Opus 5.5` trong các commit), gợi ý lệnh PowerShell lưu log UTF-8 và `run_manifest.json`, cũng như đặt câu hỏi gợi mở và rà soát tính chính xác của số dòng dẫn chiếu trong báo cáo. Sau khi rà báo cáo, theo yêu cầu của tôi (đã được lab coach đồng ý), Claude Code sửa trực tiếp câu chữ của hai khó khăn ở mục 5, câu so sánh thời gian ở mục 4 và dòng "Công cụ đã dùng" ở mục 6 để mô tả đúng những gì đã thực sự chạy.
  - **Cách tự kiểm chứng:** Tự chạy `python lab/tools/check_frozen.py` xác nhận FROZEN OK 17/17, tự chạy smoke run `python lab/src/template.py`, chạy lại toàn bộ các bộ test core/edge/stretch và tự xuất log vào `lab/results/`, tự đo benchmark `timeit` cho hàm hash và embedder trong terminal, đồng thời đọc trực tiếp code trong `lab/src/template.py` và `lab/src/lakehouse_engine.py` để nắm rõ cơ chế phục vụ vấn đáp.

## 7. Tài liệu tham khảo

- [Hướng dẫn thực hành (student_guide.md)](../../docs/student_guide.md)
- [Checklist các checkpoint (CHECKPOINTS.md)](../../docs/CHECKPOINTS.md)
- [Tiêu chí chấm điểm (RUBRIC.md)](../../docs/RUBRIC.md)
- [Hướng dẫn nộp bài (SUBMISSION.md)](../../docs/SUBMISSION.md)
- [Quy định làm bài (RULES.md)](../../docs/RULES.md)
- [Phạm vi mô phỏng và tham khảo (references/README.md)](../../docs/references/README.md)
- [SQL tham khảo DuckDB Iceberg (iceberg_duckdb_reference.sql)](../../docs/references/duckdb/iceberg_duckdb_reference.sql)
- [Mã nguồn engine mô phỏng (lakehouse_engine.py)](../../lab/src/lakehouse_engine.py)
- Không sử dụng nguồn tài liệu hay dữ liệu bên ngoài repository.
