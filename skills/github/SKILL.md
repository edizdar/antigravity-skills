---
name: github
description: >-
  Manages GitHub publishing and full release packaging for Erol Dizdar's projects under
  github.com/edizdar (manual publish trigger only, current built version, pre-push security
  & .gitignore check, license check, screenshots/ folder, bilingual TR/EN Markdown README &
  GitHub Wiki, CHANGELOG.md, categorized TR/EN release notes, standardized release assets +
  SHA256, repo metadata/topics, multi-platform independent versioning, Git tag, and Release).
  Activate ONLY when the user explicitly requests publishing to GitHub
  (e.g., "github", "GitHub'da yayınla", "github skilliyle yayınla").
  Do NOT activate automatically during coding or iterative edits.
---

# Erol Dizdar — GitHub Yayınlama ve Sürüm Standartları

- **GitHub Hesabı:** `edizdar` (`https://github.com/edizdar`)
- **Web:** `https://www.eroldizdar.tr`

## 1. Sadece Manuel Yayın Tetiklemesi (Manual Publish Trigger Only)
- **NEVER** push to GitHub, create Git tags, or publish a new GitHub Release automatically after builds, edits, bug fixes, or iterative changes — even if the repository is already linked to GitHub.
- Keep all intermediate changes local while the project is being tested and stabilized.
- Only publish or release to GitHub when the user **explicitly says "GitHub'da yayınla"** or invokes this skill.
- Always create new GitHub repositories under `edizdar` as **Public (`--public`)** by default without asking, unless the user explicitly requests `private` / `gizli`.

## 2. Yayın Öncesi Güvenlik, Kişisel Veri (PII) ve Temizlik Kontrolü (Zorunlu — Atlanamaz)
Before committing or pushing to a Public repository:
1. **`.gitignore` & Geçici Dosyalar:** Verify `.gitignore` exists and excludes build outputs, dependencies, local logs, user data, internal memory notes, and secrets (`node_modules/`, `.venv/`, `dist/`, `bin/`, `obj/`, `logs/`, `data/`, `PROJE_HAFIZASI.md`, `.env*`, `*.jks`, `*.keystore`, `*.pem`, `*.key`).
2. **Gizli Anahtar & Kişisel Bilgi (PII) Taraması (Zorunlu):** Scan staged/tracked files for any accidentally left personal or sensitive data before push:
   - API keys, tokens, passwords, signing keys, cookies, private URLs/IPs/credentials, `.env` values.
   - Personal data: T.C. Kimlik No, phone numbers, home/street addresses, private emails, IBAN/card numbers, hardcoded local paths (`C:\Users\<username>\...`), or personal test data/playlists.
   - **NEVER** push if any sensitive or personal data is found — remove, replace with placeholders, or exclude via `.gitignore` first. *(Only intentional public developer attribution — `Erol Dizdar`, `https://www.eroldizdar.tr`, `github.com/edizdar` — may remain.)*

## 3. Tam Yayın Paketi (Full Release Package)
Once the user explicitly requests publishing to GitHub, automatically complete the full release without asking for details again:
1. **Current Version:** Use the exact current built semantic version consistently across app UI, metadata, and `README.md` (do **not** bump it again unless that exact version is already released/tagged on GitHub). For multi-platform projects, apply **Section 4** below.
2. **License:** Ensure the `LICENSE` file (attributed to **Erol Dizdar**) is present. Default to **MIT** for open-source projects; if the project already uses an explicit custom/proprietary license (e.g., Freeware / EULA for paid Pro tiers), **preserve it** and do not overwrite it with MIT.
3. **Ekran Görüntüleri (`screenshots/` — ZORUNLU, ASLA ATLAMA):** For every project with a UI, you **MUST** capture and commit up-to-date screenshots into `screenshots/` and embed them in both `README.md` and GitHub Wiki (referenced via `raw.githubusercontent.com/edizdar/<repo>/<branch>/screenshots/...`). Never publish a UI app without screenshots.
4. **Detaylı ve SEO Uyumlu TR & EN `README.md` (Saf Markdown):** Write or update comprehensive, SEO-friendly bilingual documentation using **pure GitHub-Flavored Markdown** (never `.html` files for guides), including logo, badges (version, license, platforms), clear keyword-rich overview, detailed feature list, `screenshots/`, installation, step-by-step usage guide, and Wiki link.
5. **Tüm GitHub Repo & SEO Ayarlarını Eksiksiz Tamamla:**
   - Set a clear, detailed, SEO-friendly repository **`description`** (with relevant keywords).
   - Set **`homepage`** (`https://www.eroldizdar.tr` or dedicated project page).
   - Set comprehensive **`topics`** (5–10 relevant tags covering platforms like `windows`, `android`, `android-tv`, `linux`, tech stack, and app purpose — used by GitHub SEO and the in-app **Uygulamalarım** store).
   - Audit existing **`topics`** and remove stale or inaccurate tags (e.g., `--remove-topic web-app` on an Android-only repo).
   - Ensure general repo settings are properly configured: Public visibility (unless private requested), Issues enabled (`--enable-issues`), Wiki enabled (`--enable-wiki`).
6. **`CHANGELOG.md` & Somut Kategorili Sürüm Notları (TR & EN):**
   - Inspect actual changes since the previous tag/release (`git log` / `git diff`); never invent changes and **never write vague notes** like *"çeşitli düzeltmeler / various fixes"*. Explicitly state what was added, fixed, or changed.
   - Update (or create) `CHANGELOG.md` with the version, release date (`YYYY-MM-DD`), and release summary.
   - Structure **both** `CHANGELOG.md` and GitHub Release notes clearly under bilingual categories (omit empty categories):
     - **Yeni Özellikler / New Features**
     - **Hata Düzeltmeleri / Bug Fixes**
     - **İyileştirmeler / Improvements**
     - **Önemli Değişiklikler / Breaking Changes**
   - For an initial release (`v1.0.0`), mark it as **İlk Sürüm / Initial Release** and summarize core features.
7. **Standardized Release Assets & SHA256:**
   - Attach the built installable/portable artifacts to the GitHub Release using clear, consistent platform & architecture names so in-app updaters and the **Uygulamalarım** store match them reliably (e.g., `<App>-v1.0.1-windows-x64.exe`, `<App>-v1.0.1-windows-x64-portable.zip`, `<App>-v1.0.1-android-arm64.apk`, `<App>-v1.0.1-linux-x64.AppImage`).
   - Generate and attach `SHA256SUMS.txt` (or include SHA256 hashes in the release notes).
8. **Tam Kaynak Kod + Tag + Release Yayını:** Push the **complete cleaned source code** (full buildable repository tree, never release binaries alone), `screenshots/`, `README.md`, `CHANGELOG.md`, `LICENSE`, version tag, and publish the GitHub Release with attached assets and categorized TR/EN release notes.
9. **GitHub Wiki Yayını (Public Repolarda ZORUNLU — ASLA ATLAMA):**
   - Enable Wiki (`gh repo edit edizdar/<repo> --enable-wiki`), clone/init `<repo>.wiki.git`, and push clean Markdown pages (`Home.md`, `_Sidebar.md`, `Kullanim-Rehberi-TR.md`, `User-Guide-EN.md`) with `screenshots/`, detailed features, and step-by-step usage guide.
   - Verify the Wiki push succeeded and link the Wiki from `README.md`. Never silently skip Wiki creation (if GitHub requires initializing the first Wiki page once in browser before `wiki.git` accepts push, inform the user immediately with the exact Wiki URL so it can be completed).
   - On a new repository, `wiki.git` rejects push until the first page is saved once via `https://github.com/edizdar/<repo>/wiki/_new`; use the browser subagent to save the initial `Home` page (if signed in), then clone and push `wiki.git`.
10. **Yayın Sonrası Doğrulama (Post-Publish Verification):**
    - Verify default branch exists remotely (`gh api repos/edizdar/<repo>/branches` and `gh repo view --json defaultBranchRef`) — never assume `main` was pushed if an earlier command was interrupted.
    - Run `gh release view <tag>` to confirm all expected platform assets and `SHA256SUMS.txt` are actually attached and non-empty.
    - Verify `screenshots/` image paths referenced in `README.md` exist on the pushed branch (no broken image links) and confirm Wiki/repo settings (`description`, `homepage`, `topics`, `has_wiki`) are live.

## 4. Çoklu Platform Yayın ve Bağımsız Sürüm Kuralları (Multi-Platform Releases)
Applies when a repository ships more than one platform (e.g., Windows/PC, Android, Linux, macOS, Web):
1. **Detect changed platforms only:** Compare each platform's files/changes against its own last GitHub release/tag (`git log` / `git diff`).
2. **Single-platform change → Single release:** If **only one** platform changed, publish **only that platform's** updated build/artifact, tag, and release notes. Do **not** rebuild, bump, or re-release unchanged platforms.
3. **Multi-platform / all changed → Batch release:** If multiple or all platforms changed, publish all changed platforms together (or as separate per-platform releases if their versions differ).
4. **Independent versions per platform:** Each platform keeps its **own** semantic version number (e.g., Windows `v1.0.3`, Android `v1.0.1`, Linux `v1.0.0`). When a platform is updated individually earlier and later a batch change happens, keep each platform's own current built version — **never** force all platforms onto the same number.
5. **Clear platform tags & docs:**
   - Use platform-prefixed tags when versions differ (e.g., `windows-v1.0.3`, `android-v1.0.1`, `linux-v1.0.0`); use `v1.0.0` only for single-platform repos or when all platforms share an identical version.
   - Show each platform's latest version separately in `README.md`, `CHANGELOG.md`, and the GitHub Release title/notes.
