# RAYNOR_NOTES.md

Operational notes for the Raynor Bobathon copy of the FLIGHT400 lab guide. Read [`AGENTS.md`](AGENTS.md) first for repo-wide rules. This file only covers the Raynor-specific follow-up work.

Run every command below from the **repo root** unless stated otherwise. Both build scripts use the Python standard library only (no `pip install`).

## Quick reference: what to run after what

| You changed | Then run | Then commit |
|---|---|---|
| `docs/tracks/setup.html` | `python3 build-setup-md.py` **and** `python3 build-offline.py` | the edited file, `docs/setup.md`, `offline/`, `offline.zip` |
| Anything else under `docs/` (tracks, `css/`, `js/`, `img/`, `index.html`, `setup.html`) | `python3 build-offline.py` | the edited files, `offline/`, `offline.zip` |
| `build-offline.py` or `build-setup-md.py` | re-run the script you changed | the script and its output |

Order matters when `docs/tracks/setup.html` changes: regenerate `docs/setup.md` first, then rebuild the offline bundle, so `offline/` reflects the final `docs/` tree. Never hand-edit `docs/setup.md`, `offline/`, or `offline.zip`.

---

## 1. Rebuild `docs/setup.md` after editing `docs/tracks/setup.html`

`docs/setup.md` is generated from `docs/tracks/setup.html`, which is the single source of setup content.

```bash
python3 build-setup-md.py
git diff --stat docs/setup.md   # sanity check: only the expected lines changed
```

- The script parses specific markup: `.use-case`, `.mode-step`, `.step-title`, `.step-desc`, `.step-screenshot`, `.step-prompt`, `.info-box` / `.warn-box`, and `#attendee-table`. When you add a step, copy the markup of an existing step so it converts correctly.
- `docs/setup.html` is only the standalone page shell for the setup track. It is not the source for `setup.md`.
- Do not commit `docs/setup-export.html` or `docs/setup.pdf` (gitignored, stale exports).

## 2. Rebuild the offline bundle after any change under `docs/`

```bash
python3 build-offline.py
```

This fully replaces `offline/` and `offline.zip` (see [`build-offline.py`](build-offline.py)). The output is one self-contained `offline/index.html` with CSS, JS, tracks, and images inlined (images as base64).

The script calls `fail()` and stops if any of these are violated:

- An image in a track or `index.html` is not referenced as `src="img/<file>"` / `href="img/<file>"`, or the file is missing from `docs/img/`.
- A track file listed in `SLUGS` is missing.
- `docs/css/styles.css` uses `url(...)`, or `docs/js/app.js` contains the string `img/`.
- `docs/index.html` no longer has the Google Fonts `<link>` tags, the `css/styles.css` stylesheet link, or the `js/app.js` script tag in their expected form.

Track order is already set for Raynor and must stay in sync in both places:

- `DEFAULT_TRACK_SLUGS` in [`docs/js/app.js`](docs/js/app.js): `setup, overview, track-1, track-7, track-3, track-2, track-4, track-5, track-6`
- `SLUGS` in [`build-offline.py`](build-offline.py): same list
- `ADDITIONAL_SLUGS` (collapsed under "Additional Exercises"): `track-2, track-4, track-5, track-6`

If you change one, change the other, then rebuild.

To check the result, open `offline/index.html` directly in a browser (no server needed) or unzip `offline.zip` and open `offline/index.html`. For the live guide use `python3 -m http.server` inside `docs/`, because `file://` cannot `fetch()` the track partials.

## 3. Customize attendee libraries, ports, and IPs once Raynor's server assignments are confirmed

### What lives where

| Item | Where it is set | Edit the repo? |
|---|---|---|
| Library name `FLGHT4nn` | Rows of `#attendee-table` in `docs/tracks/setup.html` | Only if the attendee count or numbering changes |
| Dev port `30nn` | Same table (`Dev Port` and `React App URL` columns) | Same as above |
| Server IP address | Typed by each attendee in step 0.3 (`<myIPaddress>` token) | **No.** Never hardcode an IP |
| Key file name | Literal `raynor_primary_key.pem` in `setup.html` and `track-7.html` | No |

### Default table

`docs/tracks/setup.html` ships with 20 rows (Student 1 to 20 → `FLGHT401`–`FLGHT420`, ports `3001`–`3020`, URL `http://localhost:30nn`). Each row looks like this:

```html
<tr><td style="text-align:center">7</td><td style="text-align:center"><button type="button" class="btn-select-row">Select</button></td><td><code>FLGHT407</code></td><td style="text-align:center">3007</td><td><code>http://localhost:3007</code></td></tr>
```

The convention is `library = FLGHT4` + two-digit student number, `port = 3000 + student`. If a row is not found in a config, `app.js` falls back to `libNum = 400 + student` and `port = 3000 + student`, so rows that break this convention will not behave as the table shows.

### Procedure

1. Confirm with the instructor how many attendees there are and that the libraries exist on the Raynor server. The libraries are created on the IBM i (PASE) by [`instructor-setup/setup_flight400_lab.sh`](instructor-setup/setup_flight400_lab.sh). Run it with `--dry-run` first, for example:
   ```bash
   bash setup_flight400_lab.sh -f <path-to>/FLGHT400.FILE -n <N> --dry-run
   ```
   `FLGHT400` is the golden master. Attendees get `FLGHT401`…`FLGHT4<N>`. Run this on the IBM i, not locally.
2. Edit the `<tbody>` of `#attendee-table` in `docs/tracks/setup.html`:
   - Add or remove `<tr>` rows so the count equals the attendee count.
   - Keep the first cell equal to the student number, and keep library, port, and URL consistent with the convention above.
   - Keep `class="btn-select-row"` on each button. Row clicks are handled by `app.js`.
3. Check `docs/setup.html`. It is only a shell with `window.FLIGHT400_CONFIG = { tracks: ['setup'], collapseSetup: false };` and **has no attendee table of its own**. It loads the table from `docs/tracks/setup.html`, so normally you have nothing to edit there beyond Raynor branding.
4. Regenerate and rebuild:
   ```bash
   python3 build-setup-md.py
   python3 build-offline.py
   ```
5. Verify in a browser (`python3 -m http.server` inside `docs/`, bound to localhost): paste a test IP in step 0.3, click **Select** on a row, and confirm the banner shows `✅ Student N · FLGHT4NN :30NN` and that `FLGHT4nn`, `30nn`, and `<myIPaddress>` are replaced in prompts.
6. Commit `docs/tracks/setup.html`, `docs/setup.md`, `offline/`, and `offline.zip`.

### Optional: named attendees via an event config

If the instructor wants an "Attendee Name" column, do not edit the shared table. Instead:

1. Copy `docs/_template/` (never edit the template itself) to `docs/raynor/`.
2. Edit only `docs/raynor/js/config.js`: `companyName`, `eventName`, `eventDate`, and `attendeeTable` rows of the form `{ student, attendeeName, library, devPort, reactUrl }`.
3. Its `index.html` loads `config.js` before `<base href="../">`. Do not reorder those tags.
4. A `docs/raynor/tracks/<slug>.html` file overrides the shared track for that slug only.

Note that `build-offline.py` builds from `docs/index.html` and the shared tracks, so it does not include an event folder. Mention this to the instructor if an offline copy of the event page is needed.

### Placeholder tokens: do not break these

`app.js` replaces `FLGHT4nn`, `FLIGHT4nn`, `flght4nn`, `flight4nn`, `4nn`, `30nn`, `nn`, and `<myIPaddress>` after the attendee selects a row and enters an IP. Write guide text with the literal tokens and never a real library number or IP. Replacement only runs inside `pre`, `code`, `.step-title`, `.step-desc`, `.uc-desc`, `.info-box`, `.warn-box`, `.detail-intro`, `.data-table td`, and `.step-screenshot-caption`.

## 4. Private key distribution for Raynor (`raynor_primary_key.pem`)

The guide tells attendees (step 0.4) to unzip a password-protected archive from the instructor, which must leave a file named exactly `raynor_primary_key.pem`. Steps 0.5 and 4.4 to 4.6 (`docs/tracks/setup.html`, `docs/tracks/track-7.html`) use that literal name. There is no key picker, no `<server>` token, and no download link in the guide.

### Rules (security)

- **Never commit** the private key, the zip, the zip password, or server IPs to this repo. This repo is public.
- **Never link** to where the key is stored. The guide deliberately has no Box link and no `boxFolderUrl` option.
- Share the zip and the **password through different channels** (for example zip by the agreed file-share, password verbally or in chat at the session).
- Use a **dedicated key pair for this event** only. Do not reuse a personal or production key. Rotate or remove the public key from the server after the event.
- `.gitignore` should contain `*.pem` as a safeguard. Add it if missing.

### Instructor procedure (outside this repo)

1. Generate a dedicated key pair on the instructor's machine, naming the private key exactly `raynor_primary_key.pem`:
   ```bash
   ssh-keygen -t ed25519 -f raynor_primary_key.pem -C "raynor-bobathon"
   ```
   This also writes `raynor_primary_key.pem.pub`. If the IBM i / Code for IBM i version in use rejects the OpenSSH-format key, regenerate as RSA (`-t rsa -b 4096`) or in PEM format (`-m PEM`) and re-test the connection before the session.
2. Add the **public** key (`.pub`) to `~/.ssh/authorized_keys` for `ITZUSER` on the Raynor IBM i. Ensure `~/.ssh` is mode `700`, `authorized_keys` is `600`, and the home directory is not group- or world-writable. The IBM i SSH daemon ignores keys otherwise.
3. Test from a clean machine before the event:
   ```bash
   chmod 600 raynor_primary_key.pem
   ssh -i raynor_primary_key.pem ITZUSER@<server-ip>
   ```
4. Package the private key in a password-protected zip, and keep only the `.pem` inside it (not the `.pub`):
   ```bash
   zip -e raynor_key.zip raynor_primary_key.pem
   ```
   `zip -e` uses legacy ZipCrypto, which opens with a double-click on macOS and Windows (the guide says to double-click). AES-256 zips (for example `7z a -tzip -mem=AES256`) are stronger, but macOS Archive Utility cannot open them and attendees would need a third-party tool. Pick one deliberately and tell attendees if the extraction method differs from step 0.4.
5. Distribute the zip to attendees through the agreed channel, and give the password separately.
6. After the event, remove the public key from `authorized_keys` on the server and delete the key files and the zip from shared locations.

### Attendee-side permissions

The guide already covers `chmod 600 raynor_primary_key.pem` (macOS/Linux) and the `icacls` fix (Windows) in `docs/tracks/track-7.html` troubleshooting. If you edit those steps, keep the key file name literal and rebuild (sections 1 and 2).

---

## Pre-event checklist

- [ ] Attendee count confirmed; `FLGHT401…FLGHT4nn` exist on the Raynor server (`setup_flight400_lab.sh --dry-run` reviewed first)
- [ ] `#attendee-table` row count, libraries, and ports match the assignments
- [ ] `python3 build-setup-md.py` run, `docs/setup.md` committed
- [ ] `python3 build-offline.py` run with no `fail()`, `offline/` and `offline.zip` committed
- [ ] `grep -ri "american eagle\|ae_primary_key" docs README.md` returns nothing
- [ ] Key pair tested, zip created, password and zip sent through separate channels
- [ ] No keys, passwords, or IP addresses in `git status` / `git diff`
