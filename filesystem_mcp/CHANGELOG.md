# Changelog

## 3.5.0 — 2026-12-22

Server: everkeep 1.5.0

### Added
- `download_links`, off by default, lets the assistant give you a direct link to a vault file or a page where you can download several files as a ZIP. Anyone with the link can use it for up to 60 minutes. A restart ends all download links.
- You can unpack a ZIP into its own folder when saving an attachment from ChatGPT or using the upload page.

### Changed
- `upload_public_url` sets the address for both upload and download links. If your proxy passes only chosen paths, also pass `/download/` and everything below it when `download_links` is on. If you use a prefix, put it first, for example `/everkeep/download/`.
- Extracted text from HTML with an internal subset in its DOCTYPE no longer has a stray `]>`.
- The Home Assistant base image is now `3.24-2026.11.1` with Alpine 3.24, Bashio 0.20.0, s6-overlay 3.2.3.2, jemalloc 5.4.0 and updated Alpine packages when the base image is built.

### Fixed
- Fixed OAuth sign-in from ChatGPT, which showed `Unknown app` when it used its client metadata document.
- If an attachment or upload fails while being copied into the vault, the app leaves a file another writer put at that destination alone.

After turning on `download_links`, restart the app and refresh the tool list in your client.

## 3.4.0 — 2026-12-17

Server: everkeep 1.4.0

### Added
- Files from the chat, both off by default. Option `save_attachments`: a file attached in ChatGPT is saved into the vault, exactly as ChatGPT passes it on (it compresses most photos). Option `upload_links`: the assistant makes a link to an upload page for one folder of the vault, valid for 15 minutes and for up to 20 files, for a phone, a computer, Claude or an agent with `curl`. A file already in the vault is never replaced.
- Options `attachment_hosts` (extra hosts to download attachments from), `upload_public_url` (the public address upload links start with) and `max_attachment_mb` (default 100, the largest file either feature saves).
- Downloads and uploads in progress wait in the app's data, in `incoming`, which is left out of backups.

### Changed
- `read_media_file` shows a JPEG or PNG over 1.5 MB to the assistant as a reduced copy, at most 2000 px on the long side; the file in the vault is unchanged.
- A path outside the vault is refused with the vault named.

## 3.3.0 — 2026-12-13

Server: everkeep 1.3.0

### Added
- OAuth sign-in for connectors: options `oauth_public_url`, `oauth_private_path` and `oauth_cimd`. With `oauth_public_url` set to the public address of `/mcp`, claude.ai signs in once on Everkeep's sign-in page with the token from the Configuration tab, and the connector keeps no token. Off by default; the Bearer header and the URL with the token keep working.
- Option `text_charset_fallback` (default `windows-1251`): plain text that is not valid UTF-8 is read, searched and edited in this charset and written back in it.
- `grep_files` searches text files up to 1 GiB, reading them line by line; before, it skipped files over 20 MB.
- Every refused request (status 400 or higher) writes one line to the log, without the token.
- Links to the privacy policy.

### Changed
- The documentation connects claude.ai with the `Authorization: Bearer` header first, then OAuth, then the URL with the token, which stays for clients that cannot send headers. The log calls that URL the secret path.

### Fixed
- An edit or overwrite of a text file that is not valid UTF-8 (windows-1251, for example) no longer replaces its non-UTF-8 bytes with `�`, and a change made outside the app to such bytes now changes the file's `rev`.

## 3.2.0 — 2026-11-23

Server: everkeep 1.2.0

### Added
- A fresh install writes what `everkeep init` writes: a starter `CLAUDE.md`, from which the assistant sets the vault up with you, and a root write policy (edits need the current rev, discarded files go to `.vault-trash`) unless the vault has one. Once per installation; a vault with `CLAUDE.md` or `AGENTS.md` is never touched.
- Everkeep tells the assistant to read the vault's `CLAUDE.md` (or `AGENTS.md`) before it first uses the vault in a session.
- The documentation shows how to keep the vault on its own drive: Settings > System > Storage > Add storage, Local disk (Home Assistant 2026.11 or later).

### Changed
- The `raw/` and `wiki/` folders, `log.md` and the old `CLAUDE.md` template are no longer created on a fresh install. Existing vaults are not changed.

### Fixed
- `edit_file` inserts the new text exactly as given: `$&`, `$'`, `` $` `` and `$$` in it are no longer expanded.

### Security
- A request to `/mcp` larger than 41 MiB is refused with 413 and a message to write big files in parts; before, the body was read whole, so a client with the token could fill the app's memory.

## 3.1.0 — 2026-10-27

Server: everkeep 1.1.0

### Added
- Claude and other clients on the new MCP protocol revision (2026-07-28) connect without the old handshake; clients on earlier revisions work as before. The connector URL does not change.
- `copy_file`: copies a file inside the vault, following the same write policies as `write_file`.

### Removed
- `read_file`, the old alias of `read_text_file`. Still 20 tools; refresh the connector's tool list in the client after the update.
- The page number after `#` in `read_media_file` (`plan.pdf#3`): a PDF page as a picture is `read_pdf_page`.

### Changed
- Some malformed emails are read more completely.

### Fixed
- Pictures with `#` in the file name open with `read_media_file`.

### Security
- Mail parser update (postal-mime 4.1.4, GHSA-f2hq-32vh-53cc).

## 3.0.0 — 2026-10-14

The server is now [Everkeep](https://github.com/st412m/everkeep), a separate package this app installs. The connector URL, the 20 tool names, the options, the markers and the Vault policies page stay as they were.

Server: everkeep 1.0.0

### Added
- Documents: PDF, Word, Excel, PowerPoint, OpenDocument, EPUB, FB2, RTF, HTML and mail files read as numbered lines with page, sheet and slide markers, and are searched by `grep_files`. A scanned PDF names the pages to read as images with `read_pdf_page`. Documents are read-only.
- `Authorization: Bearer <token>` on `/mcp` as a second way in, for clients that send headers.
- An empty `token` option: the app generates a token, writes it into the option and shows the connector path once in the log. Clearing the option and restarting gives a new token and a new connector URL.

### Changed
- The `token` option is empty by default. A token of 2.x left at `changeme` is replaced with a generated one on the first start, with a warning: the connector URL changes. A token shorter than 32 characters, or with characters other than `A-Z a-z 0-9 . _ ~ -`, keeps working, with a warning on every start.
- `serverInfo.name` is `everkeep`.
- Refusals name the Vault policies page and advise fixing a file on disk, instead of naming Samba.
- `read_pdf_text` returns numbered lines with page markers, the same numbers as `read_text_file`; `get_file_info` has a `format` field.
- Saving a directory on the Vault policies page writes only what the directory sets itself: a subdirectory below one with a trash shares that trash instead of getting its own.
- Node.js 24 in the image (Alpine 3.24).
- The document cache in `/data/doc-cache` is left out of Home Assistant backups.
- One process instead of three; the internal port 3099 is gone.

### Fixed
- On a vault whose file system ignores letter case, a marker or a trash written in another case is now recognized as the marker or the trash.
- A directory named like the policy marker can no longer be created anywhere in a path.

## 2.9.0 — 2026-10-01

Policies follow the real place of a directory reached through a symlink, tools carry titles and annotations, the protocol version is negotiated, and the Vault policies page can be limited to listed users.

### Added
- A title and MCP annotations (read-only, destructive, idempotent, open-world) on every tool.
- Protocol version negotiation: `initialize` answers with the client's version when it is `2025-06-18`, `2025-03-26` or `2024-11-05`, otherwise with `2025-06-18`.
- A request with an unsupported `MCP-Protocol-Version` header gets 400; `initialize` is not checked.
- `pv=` field with the `MCP-Protocol-Version` header in the request log.
- Option `policy_page_users`: Home Assistant users allowed to open the Vault policies page.
- `url` in the app manifest, linking the app page to the repository.

### Changed
- A directory reached through a symlink inside the vault follows the policy and the trash of its real place; the policy line in listings ends with `(via symlink: resolves to …)`.
- `grep_files` works on a directory or file reached through a symlink inside the vault.
- `Accept: */*` and `Accept: application/*` are accepted; media-type parameters and letter case are ignored.

### Fixed
- A request body of `null`, or a batch element that is not an object, gets JSON-RPC error `-32600` instead of stopping the server; an unexpected error in a request answers 500.

## 2.8.0 — 2026-09-24

The check that a path is inside the vault now lives in one module and is verified by the modules behind it rather than assumed, zone refusals carry a code, `EXPLAIN` runs, and the SQL statement check is a tokenizer instead of a search for `;`.

### Added
- `safepath.js`: the one place a path is checked against the vault, handing back a verified path rather than a string.
- `EXPLAIN` and `EXPLAIN QUERY PLAN` run in `sqlite_query`, with the modifier lifted outside the wrapper.
- Refusal codes `MALFORMED_SQL` and `PARAMETERS_NOT_SUPPORTED`.

### Changed
- `policy.js`, `retention.js` and `sqlite.js` accept only a verified path and refuse a bare string before touching the disk.
- Zone refusals now start with the `PATH_OUTSIDE_VAULT` code, a visible change in every file tool.
- `trash_file` no longer carries a file out of the vault when the trash directory is a symlink pointing outside it: the destination is checked before the move.
- A write through a directory symlink that leaves the vault and leads back into it is now refused; the zone is taken from the verified parent.
- `create_directory` on the vault root itself is now refused.
- The Vault policies page no longer counts the files in a trash directory that is a symlink.
- `;` inside string literals, quoted identifiers and comments is accepted; bind parameters (`?`, `:x`, `@x`, `$x`, `#x`) are now rejected (previously they silently became NULL); unterminated literals and comments and unbalanced parentheses are rejected before `sqlite3` starts.
- The 406 message describes the actual rule: either media type is enough, not both.
- `test/make-fixtures.sh` resolves fixture paths against `VAULT_PATH`.
- The build-time smoke test checks that `EXPLAIN` comes back as JSON.

## 2.7.3 — 2026-09-22

Documentation split into a README and a `docs/` directory; build-time messages are now in English. Server behaviour is unchanged.

### Added
- `LICENSE` (MIT) at the repository root.

### Changed
- `README.md` is now a short landing page: requirements, installation, configuration, connecting, tools, limitations, troubleshooting, security.
- Detailed reference moved to `docs/`: tools, configuration, write policies, SQLite, search and editing, troubleshooting, internals.
- `DOCS.md` (the add-on's Documentation tab) is now an operator guide with absolute links into `docs/`.
- Version history moved from the README into this file, with release dates taken from the git tags.
- Toolchain guard and smoke-test messages in `toolchain-check.sh` are now in English.

## 2.7.2 — 2026-09-13

WAL-mode databases are read without leaving side files next to the original.

### Added
- `wal_copy` and `wal_copy_ms` in `sqlite_schema` and `sqlite_query` responses: whether the call read from a private copy and how long the copy took.

### Changed
- A database with no `-wal`, or an empty one, is opened in place through `immutable=1`, so no `-shm` or `-wal` appears beside it.
- A database with a non-empty `-wal` is read from a private copy made once per tool call and removed afterwards.
- `WAL_PRESENT_READONLY` now means preparing that copy failed (no space, unreadable source, unwritable temp directory), not a read-only mount.
- `test/make-fixtures.sh` runs under plain `sh`, requires `VAULT_PATH`, and writes to `$VAULT_PATH/tmp/fixtures` by default.

### Breaking
- `mtime_msk` removed; `mtime_local` replaces it, giving the container's local time with a numeric offset such as `+03:00`.

## 2.7.1 — 2026-09-12

A fixed 256 MiB working-memory limit on every `sqlite3` call.

### Added
- `QUERY_TOO_LARGE`: a query that exceeds the memory limit is stopped and reported as such.
- `HEAP_LIMIT_UNCONFIRMED`: the query is refused when the `sqlite3` build does not confirm the limit; the same check runs at image build time.
- `elapsed_ms` in `sqlite_schema` responses.

### Changed
- `NOT_SQLITE` shows the first sixteen bytes as ASCII next to the hex when they are printable.
- The `counts_incomplete` note is shorter.
- The `sqlite_schema` description advises calling without `counts` first.
- Text files are pinned to LF by `.gitattributes`.
- The PDF smoke test no longer prints poppler's missing-font warning.

## 2.7.0 — 2026-09-12

Read-only SQLite.

### Added
- `sqlite_schema`: DDL of every table, index, view and trigger, file pragmas, `sqlite3` version, presence of `-wal`/`-shm`, and optional per-table `COUNT(*)` with its own timeout budget.
- `sqlite_query`: one `SELECT`/`WITH`/`VALUES`/`EXPLAIN` statement with a row limit, truncation flag and timeout.
- Queries run under `sqlite3 -readonly -safe`, which disables `ATTACH`, dot commands, `writefile()`, `edit()` and extension loading.
- The image gains the `sqlite` package; the toolchain check guards its major version and verifies that `-safe` refuses `ATTACH`.

## 2.6.0 — 2026-09-05

Write policies, a trash instead of deletion, and an allow-list in the auth proxy.

### Added
- `.vault-policy` markers with the fields `readonly`, `overwrite` (`rev` / `never` / `free`), `trash`, `retention_enabled`, `retention_days`.
- **Vault policies** ingress page in the Home Assistant sidebar, the only thing that writes markers.
- `trash_file`: moves a file into its zone's trash with an arrival timestamp in the name.
- Optional per-zone auto-purge of the trash, off by default.
- `rev` parameter on `write_file` and `move_file`.
- `list_directory`, `list_directory_with_sizes` and `directory_tree` print the policy in force on every call.

### Changed
- Trash contents are excluded from `grep_files`, `search_files`, `directory_tree` and `read_multiple_files`.
- MCP tools refuse to create, change, move or discard anything named `.vault-policy`.
- A corrupt marker, or one with an unknown field, locks its zone against writes and deletion.
- The vault skeleton is created once, on a fresh install, instead of on every start.

### Breaking
- `POST /write` removed, with no replacement; the auth proxy now forwards only `/mcp`.

## 2.5.2 — 2026-08-18

Line edits without `endLine` insert instead of replacing.

### Added
- Refusals for `startLine` beyond `lines`+1, two inserts at one position, and an insert inside a range replaced by the same call.

### Breaking
- `{startLine: N, newText}` without `endLine` inserts before line N; replacing requires an explicit `endLine`.

## 2.5.1 — 2026-08-17

Two line-handling fixes.

### Changed
- `{startLine: lines+1}` without `endLine` appends at the end of the file.

### Fixed
- `tail=N` returned N−1 lines on files ending with a newline.

## 2.5.0 — 2026-08-16

Content search and line-addressed editing.

### Added
- `grep_files`: recursive regex search with `include`/`exclude` globs, `context`, `max_results` and `max_line_length`, run in a child process with a 10 s kill.
- `offset`/`limit` on `read_text_file`.
- `{startLine, endLine, newText}` edits in `edit_file`, guarded by `rev`.
- `lines` and `rev` in `get_file_info` for text files.

### Changed
- Existing tool descriptions shortened.

### Fixed
- Symlinks pointing out of the vault are refused.
- A sibling directory sharing the vault's name prefix no longer passes the path check.

## 2.4.1 — 2026-07-21

Supported architectures reduced to amd64 and aarch64.

### Breaking
- `armv7` dropped; supported architectures are amd64 and aarch64.

## 2.4.0 — 2026-07-21

Base image and toolchain moved to Alpine 3.22.

### Added
- Build-time toolchain guard and PDF smoke test (`toolchain-check.sh`).
- Toolchain versions and build manifest printed to the add-on log on start.

### Changed
- Base image set in the Dockerfile as `ghcr.io/home-assistant/base:3.22`; `build.yaml` removed.
- nodejs 20 → 22, poppler 24 → 25.
- Add-on version flows from `config.yaml` through `BUILD_VERSION` to `ADDON_VERSION`.
- `npm` removed from the image.

## 2.3.2 — 2026-07-13

Optional request logging for debugging connector issues.

### Added
- `log_requests` option: one log line per request in the auth proxy, token masked ([#4](https://github.com/st412m/ha-filesystem-mcp/issues/4)).

## 2.3.1 — 2026-07-12

Transport aligned with the MCP Streamable HTTP spec.

### Changed
- `POST /mcp` responds with `application/json` instead of a single-event SSE stream ([#4](https://github.com/st412m/ha-filesystem-mcp/issues/4)).

### Fixed
- `GET /mcp` returns `405 Method Not Allowed` instead of holding an idle SSE stream open ([#4](https://github.com/st412m/ha-filesystem-mcp/issues/4)).

## 2.3.0 — 2026-07-10

PDF text extraction and smaller tool responses.

### Added
- `read_pdf_text`: pdftotext with layout preservation and an optional page range.

### Changed
- `structuredContent` removed from tool responses ([#3](https://github.com/st412m/ha-filesystem-mcp/issues/3)).
- Unused SVG rendering path removed.

### Fixed
- `read_media_file` returns the total PDF page count.

## 2.2.2 — 2026-07-08

Array parameters sent as JSON strings are accepted.

### Fixed
- `TypeError` when a client sends array parameters as JSON strings, in `edit_file`, `read_multiple_files` and `search_files` ([#2](https://github.com/st412m/ha-filesystem-mcp/issues/2)).

## 2.2.1 — 2026-06-12

Multi-arch builds and `/share` support.

### Added
- Multi-arch builds (amd64, aarch64, armv7) via `build.yaml`.
- `share:rw` mapping, so `vault_path` can live under `/share`.

### Fixed
- Build failure on Supervisor 2026.04 and newer ([#1](https://github.com/st412m/ha-filesystem-mcp/issues/1)).

## 2.1.0 — 2026-04-25

HTTP write endpoint for automations.

### Added
- `POST /write` endpoint for Home Assistant automations (removed in 2.6.0).

## 2.0.0 — 2026-04-25

Custom HTTP MCP server replaces supergateway.

### Added
- Streamable HTTP transport.
- PDF page reading.

Releases before 2.0.0 predate this changelog and are not documented.
