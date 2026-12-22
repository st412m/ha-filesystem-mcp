# Filesystem MCP Server

Runs [Everkeep](https://github.com/st412m/everkeep), an MCP server that gives an AI assistant read and write access to one directory tree, the "vault", under write policies it cannot change: text, documents and PDFs, regex search, line edits guarded by `rev`, read-only SQLite. Put contracts, invoices, manuals and spreadsheets into the vault as they are — PDF, Word, Excel, e-mails — and the assistant reads and searches them and says on which page it found the answer. This page covers running the app. The full reference is in the [Everkeep documentation](https://github.com/st412m/everkeep/tree/main/docs).

## Options

| Option | Default | What it does |
|---|---|---|
| `token` | empty | The key to the server: sent in the `Authorization: Bearer` header, carried in the secret path, or typed on the OAuth sign-in page. Leave it empty: the app generates one. |
| `vault_path` | `/media/VAULT` | The one directory the server may touch, under `/media` or `/share`. |
| `log_requests` | `false` | Log every request (method, path with the token masked, status, bytes, `MCP-Protocol-Version` header, user agent). |
| `policy_page_users` | `[]` | Home Assistant users allowed to open the Vault policies page, by user name or user ID. Empty: every Home Assistant user. |
| `text_charset_fallback` | `windows-1251` | Charset for plain text that is not valid UTF-8: such a file is read in it, and edits are written back in it. Empty: `windows-1251`. See [configuration](https://github.com/st412m/everkeep/blob/main/docs/configuration.md#keys). |
| `oauth_public_url` | empty | The public HTTPS address of `/mcp`, exactly as entered in the client, such as `https://<your-host>/mcp`. Set: OAuth sign-in is on, see *Signing in with OAuth* below. Empty: off. |
| `oauth_private_path` | `true` | With OAuth on, `false` turns the secret path off: `/private_<token>/mcp` then answers 404. |
| `oauth_cimd` | `true` | With OAuth on, `false` makes apps register themselves. Set it when Home Assistant cannot reach an app's client metadata, for example on claude.ai or chatgpt.com. |
| `save_attachments` | `false` | `true`: files attached in ChatGPT can be saved into the vault. See *Files from the chat* below. |
| `attachment_hosts` | `[]` | Extra host names to download attachments from, for clients other than ChatGPT. Add only hosts you trust. |
| `upload_links` | `false` | `true`: the assistant can make a link to an upload page for one folder of the vault. See *Files from the chat* below. |
| `download_links` | `false` | `true`: the assistant can make a link to download files from the vault. See *Files from the chat* below. |
| `upload_public_url` | empty | The public address upload and download links start with, without `/mcp`, such as `https://<your-host>`. Empty: `oauth_public_url` without `/mcp` when OAuth is on, else the address the client connected to. |
| `max_attachment_mb` | `100` | The largest attachment or upload the app accepts, in MB (1–2048), measured before any ZIP unpacking. Unpacking has its own limits of 2000 files and 1 GiB unpacked. |

Restart the app after changing an option, then reload the Configuration tab and check that the value stayed: an option that was typed but not saved looks the same until then. The start line in the log shows the vault in force: `everkeep 1.5.0 on 0.0.0.0:3100, vault /media/VAULT, …`. A value Everkeep does not accept, such as an `oauth_public_url` that is not HTTPS or does not end in `/mcp`, stops the start, and the log says what is wrong.

## The token

- **Empty field:** on the next start the app generates a token, writes it into the field and shows the secret path and the Bearer line once in the log. Reload the Configuration tab before you change other options: a tab opened before the first start still has the empty field, and saving it makes the app generate another token.
- **New token:** clear the field and restart. Update the token in every client; apps signed in with OAuth sign in again.
- **Your own token** must be at least 32 characters of `A-Z a-z 0-9 . _ ~ -`.
- **A token from 2.x:** `changeme` is replaced with a generated token on the first start of 3.0 (the log warns; the connector URL changes). A shorter token or one with other characters keeps working, with a warning in the log on every start; clear the field to get a generated one.

If the app cannot write the field, the token stays in the app's data and the log says so.

## Connecting

The server listens on port 3100. claude.ai connects from the internet, so publish port 3100 through a tunnel or a reverse proxy that terminates TLS; never without TLS. See [remote access](https://github.com/st412m/everkeep/blob/main/docs/remote-access.md).

- **claude.ai and the Claude apps:** in claude.ai open **Customize → Connectors**, then **Add → Add custom connector**, with the URL `https://<your-host>/mcp`, and use the first of these your connector dialog offers:
  1. the request header `Authorization` with the value `Bearer <token>`; where the dialog offers **API key** with **Send as** `Authorization: Bearer`, the token alone;
  2. OAuth: no header, you sign in once on Everkeep's page with the token, see *Signing in with OAuth* below;
  3. the secret path, for clients that cannot send headers: the URL `https://<your-host>/private_<token>/mcp`.
- **Claude Code, Cursor and other clients:** `http://<ha-host>:3100/mcp` with the header `Authorization: Bearer <token>`.

A wrong path or token in the path gets an empty 404, a wrong Bearer token 401; with OAuth on, `/mcp` without the header gets 401 too.

## Signing in with OAuth

Set `oauth_public_url` to the address claude.ai uses, `https://<your-host>/mcp`, and restart. Then add the connector with that URL and no header. Claude opens Everkeep's sign-in page in the browser: enter the token from the app's Configuration tab and approve. The tunnel or reverse proxy must pass the OAuth paths as well as `/mcp`: [what a proxy or tunnel must pass](https://github.com/st412m/everkeep/blob/main/docs/oauth.md#what-a-proxy-or-tunnel-must-pass).

- **Home Assistant cannot reach claude.ai or chatgpt.com.** The sign-in page says `Unknown app`. From some regions, claude.ai redirects the request and chatgpt.com can return HTTP 403. For that 403, the sign-in page says `client metadata document: status 403`. Set `oauth_cimd` to `false`, restart and add the connector again. For Claude, wait about five minutes before adding it again.
- **Ending sign-ins:** a new token ends all of them (see *The token* above). One at a time: [listing and ending sign-ins](https://github.com/st412m/everkeep/blob/main/docs/oauth.md#listing-and-ending-sign-ins), with the commands run in the app's container.
- The sign-ins are kept in the app's data, so a backup of the app includes them.

More: [Signing in with OAuth](https://github.com/st412m/everkeep/blob/main/docs/oauth.md).

## Files from the chat

Three switches on the Configuration tab let you send files to the vault and get them back. All three are off by default.

- **`save_attachments`:** attach a file in ChatGPT and say "save it to the vault". Documents arrive unchanged. ChatGPT compresses most photos before it passes them on; for the original, use the upload page.
- **`upload_links`:** ask the assistant for an upload page, for example "open the upload page for the garden project". You get a link; open it on a phone or a computer and choose files. A link works for 15 minutes and takes up to 20 files. This is also the way for Claude, which does not pass attached files on.
- **`download_links`:** ask the assistant for a file, for example "give me plan.pdf from the vault, I want to save it". You get a direct link for one file or a page with a ZIP for several, up to 2000 files. Anyone with the link can download those files for up to 60 minutes. Restarting the app ends all download links.

ChatGPT can save a ZIP as it is or unpack it into a folder, and asks which if you haven't said. On the upload page, choose **Unpack ZIP files** to unpack them. 7z and RAR files are saved as they are.

After turning a switch on, restart the app. ChatGPT keeps the old list of tools: refresh the tools of the plugin, or remove the plugin and add it again.

Files go into the folder `files` of the project the chat is about, unless your vault's `CLAUDE.md` names another place. A file already in the vault is never replaced.

Inside your home network `http://<ha-host>:3100` works when the client connects to the app that way. To open upload and download links from outside, the app needs a public address (a tunnel or a reverse proxy). A proxy that passes only chosen paths must pass `/upload/` and everything below it for upload links, and `/download/` and everything below it for download links, as well as `/mcp`. If the app is served under a prefix, put the prefix first, for example `/everkeep/upload/` and `/everkeep/download/`. Set `upload_public_url` to the public address with the prefix, such as `https://<your-host>/everkeep`. You can leave it empty if `oauth_public_url` already includes the prefix. If either kind of link starts with a home-only address, set `upload_public_url` to the public address.

More, including photos and problems: [Files from the chat](https://github.com/st412m/everkeep/blob/main/docs/files-from-chat.md).

## Where to put the vault

The app maps `/media` and `/share` read-write. To put files into the vault from your computer, use the Home Assistant Samba share app: the vault is the folder named in `vault_path` inside its share `media` or `share` ([putting your files in](https://github.com/st412m/everkeep/blob/main/docs/your-files.md#home-assistant)). To keep the vault on its own internal or USB drive, add the drive under Settings > System > Storage > Add storage, with the type Local disk and the usage Media (Home Assistant 2026.11 or later): a drive added with the name `VAULT` appears as `/media/VAULT`, the default `vault_path`. The drive must already be formatted; the supported file systems are listed in [local disk storage](https://www.home-assistant.io/common-tasks/os/#local-disk-storage). On older versions, any app that mounts the drive under `/media` works. `/share` lives on the same disk as Home Assistant itself. On exFAT or NTFS, which ignore letter case, Everkeep still keeps its policies.

## Fresh install

On the first start into a vault that has neither `CLAUDE.md` nor `AGENTS.md`, the app writes what `everkeep init` writes: a root `.vault-policy` marker (edits need the current rev, discarded files go to `.vault-trash`) unless the vault already has one, and a starter `CLAUDE.md`. Everkeep points the assistant to that file, and the assistant sets the vault up with you from there, starting with `inbox/` and `log.md`. This happens once per installation: a file removed afterwards is not written again, and a vault that already has an instruction file is never touched, including vaults set up by earlier versions of the app. Change or remove the marker on the Vault policies page.

## Vault policies page

With no policies, any tool may write anywhere in the vault. To restrict a directory, open **Vault policies** in the sidebar and choose a mode for it. The rule applies to the directory and everything below it until a deeper marker overrides it.

| Mode | Effect |
|---|---|
| inherits | no marker here; the rule from above applies |
| read-only | no writes, edits, moves in or out, or discards; reading is unaffected |
| edits with rev | new files are free; changing, moving out or discarding an existing file requires its current `rev` |
| free writes | no checks |
| new files only | existing files may not be changed |

A directory saved below one that has a trash shares that trash; the page shows which one. Auto-purge erases files older than the set number of days from a zone's trash, shortly after start and then daily.

**A broken marker locks its zone.** A `.vault-policy` that is not valid JSON, or carries a field the app does not know, stops all writes and deletion in its whole subtree. Reading keeps working, and the listing tools print `⚠ Policy: BROKEN MARKER`. Fix the marker on the page, or the file on disk.

Home Assistant shows the Vault policies entry in the sidebar to administrators only, but serves the page itself to any logged-in user who opens its address. To restrict it, list your user name (Settings → People → Users; the Users tab is shown only with Advanced mode turned on in your user profile) in `policy_page_users`; any other user gets 403.

Policies stop the app's tools only. Samba, the file editor or a `shell_command` write straight to the filesystem and never see a marker.

More: [write policies](https://github.com/st412m/everkeep/blob/main/docs/policies.md).

## Upgrading from 2.x

- The connector URL stays the same unless the token was `changeme`.
- The tools keep their names, except the old alias of `read_text_file`, which is gone since 3.1.0; existing markers and trash keep working; the vault is not seeded again.
- Since 3.1.0 `read_media_file` no longer takes a PDF page number after `#`; a PDF page as a picture is `read_pdf_page`.
- New: documents (PDF, Word, Excel and more) read as text, `Authorization: Bearer` as a second way in, refusals that name the policy editor instead of Samba.
- After the update, refresh the connector's tool list in the client and start a new chat.

## Backups

Home Assistant backups of the app include the token, the settings and the OAuth sign-ins. They leave out the document cache, which is rebuilt when needed, and the temporary files from downloads, uploads and ZIP unpacking.

## Links

- [Everkeep documentation](https://github.com/st412m/everkeep/tree/main/docs): [tools](https://github.com/st412m/everkeep/blob/main/docs/tools.md), [documents](https://github.com/st412m/everkeep/blob/main/docs/documents.md), [sqlite](https://github.com/st412m/everkeep/blob/main/docs/sqlite.md), [security](https://github.com/st412m/everkeep/blob/main/docs/security.md), [troubleshooting](https://github.com/st412m/everkeep/blob/main/docs/troubleshooting.md)
- [Privacy policy](https://github.com/st412m/everkeep/blob/main/PRIVACY.md): the server's. The app itself talks only to the Home Assistant Supervisor, to save the token into its option.
- [Changelog](https://github.com/st412m/ha-filesystem-mcp/blob/main/filesystem_mcp/CHANGELOG.md)
- [License (MIT)](https://github.com/st412m/ha-filesystem-mcp/blob/main/LICENSE)
