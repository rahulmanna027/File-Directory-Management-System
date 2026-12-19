# FileVault — Personal Cloud File & Folder Manager

A lightweight, personal cloud storage and file manager built with a pure C11 multi-threaded backend and a responsive vanilla JS frontend. It features isolated per-user vaults, an interactive storage dashboard, a universal media previewer, and an inline code/text editor—all packaged in a minimal Docker container ready for deployment on **Render**.

---

## Live Demo

**Hosted on Render:** <https://filevault-wbr9.onrender.com>

---

## Key Features

### Authentication & Security

* **User Accounts:** Registration, sign-in, and sign-out with isolated per-user storage vaults.
* **Salted SHA-256 Hashing:** Built-in SHA-256 implementation in C with random 16-byte salts.
* **Session Management:** 64-character hex session tokens with Bearer token support.
* **Profile & Security Settings:** Update display name and department, change passwords, or permanently delete your account and vault.

### File & Folder Management

* **Full CRUD Operations:** Create nested folders, create new text/code files, rename items, and recursively delete folders.
* **Multi-File Upload Queue:** Drag-and-drop or select multiple files with live progress tracking and mid-upload cancellation.
* **Smart Collections:** Automatically categorizes files into **Documents**, **Source Code**, **Media & Archives**, and **Others**.
* **Search, Filter & Sort:** Quickly locate files by name or path, filter by type, and sort by name, size, or last modified date.

### Universal Viewer & Inline Editor

* **Inline Code & Text Editor:** Open, edit, and save text and source code files directly in the browser (up to 2 MB inline edit).
* **Media Streaming:** Preview images (with click-to-zoom), PDFs, audio, and video with HTTP `206 Partial Content` byte-range streaming.
* **Storage Analytics:** Real-time dashboard with a category breakdown donut chart, 1 GB per-user vault quota, `< 100 MB` per-file limit, and 80%/95% capacity alerts.
* **IST Timestamps:** Live Indian Standard Time (`UTC+05:30`) clock and file modification timestamps.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | C11 (`server.c`), POSIX Threads (`pthread`), Custom HTTP/1.1 & CGI Server |
| **Frontend** | HTML5, CSS3 (Sakura Mist Theme), Vanilla JavaScript |
| **Storage** | Flat-file databases (`users.db`, `sessions.db`) & filesystem vaults |
| **Container** | Docker (`debian:bookworm-slim`) |
| **Hosting** | Render (Web Service via GitHub) |

---

## Project Structure

```text
.
├── Dockerfile        # Container build configuration for Render & local Docker
├── server.c          # Multithreaded HTTP/1.1 & API server in pure C
├── index.html        # Single-page application shell & modals
├── style.css         # Responsive UI styling & cherry blossom theme
├── script.js         # Client-side routing, API calls, upload queue & viewer
└── .gitignore        # Excludes compiled binaries and runtime data/
```

---

## Deploying to Render (via GitHub)

1. **Push your repository** to GitHub.
2. Log in to [Render](https://render.com/) and click **New +** → **Web Service**.
3. Connect your GitHub repository.
4. Configure the service:
   * **Runtime:** `Docker` (Render automatically detects the `Dockerfile`).
   * **Environment Variables:**
     * `PORT` = `8080` *(Render also injects `PORT` automatically, which `server.c` reads)*.
     * `DATA_DIR` = `/app/data`
     * `TZ` = `Asia/Kolkata`
5. *(Recommended for Persistence)* Attach a **Render Persistent Disk**:
   * **Mount Path:** `/app/data`
   * Without a persistent disk, user accounts and uploaded files will reset when the Render instance restarts or redeploys.
6. Click **Create Web Service** to build and deploy.

---

## Running Locally

### Option 1: Using Docker

```bash
# Build the image
docker build -t filevault .

# Run the container with persistent local storage
docker run -p 8080:8080 -v "$(pwd)/data:/app/data" filevault
```

Open `http://localhost:8080` in your browser.

### Option 2: Compile & Run with GCC

**Linux / macOS:**

```bash
gcc -std=c11 -O2 -Wall -Wextra -pthread server.c -o server
./server 8080
```

**Windows (MinGW-w64):**

```bash
gcc -std=c11 -O2 -Wall -Wextra server.c -o server.exe -lws2_32
server.exe 8080
```

---

## Configuration & Limits

| Setting | Default Value | Description |
| :--- | :--- | :--- |
| `PORT` | `8080` | Port the HTTP server listens on |
| `DATA_DIR` | `./data` (`/app/data` in Docker) | Directory for `users.db`, `sessions.db`, and `vaults/` |
| `TZ` | `Asia/Kolkata` | Timezone configuration |
| **Max File Size** | `< 100 MB` | Maximum size for a single uploaded file |
| **Vault Quota** | `1 GB` | Maximum total storage capacity per user |

---

## License

This project is open source and available under the [MIT License](LICENSE).