<div align="center">

# UoM DMS Toolkit

Data-free downloads, uploads, and sharing for University of Moratuwa students — drive torrents, YouTube, M3U8 streams, and direct links straight into your UoM DMS account.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/patricnilackshan/UoM-DMS-Toolkit/blob/main/UoM_DMS_Toolkit.ipynb)

</div>

## Overview

UoM DMS Toolkit downloads files from almost any source and pushes them directly into a University of Moratuwa DMS (Nextcloud/WebDAV) account — without using your own device's bandwidth or storage. The download and upload run on a remote runner (Google Colab or GitHub Actions), so large files never touch your local connection. It can download direct links, YouTube videos, M3U8 streams, and magnet/torrent links, upload them to DMS over WebDAV, create public share links, list existing shares, and delete them.

## Features

- Download from direct links, YouTube, M3U8 streams, and magnet/torrent links
- Upload files directly to your UoM DMS account via WebDAV
- Share uploaded files and get a public DMS link instantly
- View all shares in your DMS account
- Delete shares by Share ID
- Mount DMS as a local drive on Windows and Linux
- Two execution modes: Google Colab (private, recommended) or GitHub Actions

## Tech Stack

| Layer | Technology |
|-------|------------|
| Runtime | Google Colab notebook / GitHub Actions workflow |
| Language | Python 3, shell |
| Downloaders | yt-dlp, ffmpeg, libtorrent, curl |
| Storage API | Nextcloud / DMS over WebDAV (`dms.uom.lk`) |

## Getting Started

### Method 1 — Google Colab (recommended)

No setup, nothing to install, and your activity stays private. YouTube downloads work because Colab IPs are not blocked.

1. Open the notebook: [Open In Colab](https://colab.research.google.com/github/patricnilackshan/UoM-DMS-Toolkit/blob/main/UoM_DMS_Toolkit.ipynb)
2. Run the **Sign in** cell and enter your DMS username and password.
3. Run the **Download**, **Upload**, and **Share** cells in order. Dependencies install automatically on first run.

### Method 2 — GitHub Actions

Runs entirely on GitHub, with two caveats: YouTube needs extra steps, and workflow logs are publicly visible. GitHub cannot make a fork of a public repo private, so **import** this repo as a private copy instead:

1. Go to [github.com/new/import](https://github.com/new/import) and paste `https://github.com/patricnilackshan/UoM-DMS-Toolkit`.
2. Set visibility to **Private** and click **Begin import**.
3. In the new repo, under **Settings → Secrets and variables → Actions**, add `DMS_USERNAME` and `DMS_PASSWORD`.
4. Go to **Actions → Download and Upload to DMS → Run workflow** and enter the download link.

## Usage

### Supported link types

| Link | Works |
|------|-------|
| Any HTTP/HTTPS direct link | Yes |
| `*.m3u8` stream | Yes |
| `magnet:?xt=urn:btih:...` torrent | Yes |
| `youtube.com` / `youtu.be` | Yes (needs cookies in GitHub Actions) |

### YouTube in GitHub Actions

GitHub Actions runs on datacenter IPs that YouTube blocks ("Sign in to confirm you're not a bot"). Export your YouTube cookies and supply them to the workflow:

1. Install the [Get cookies.txt LOCALLY](https://chromewebstore.google.com/detail/get-cookiestxt-locally/cclelndahbckbenkjhflpdbgdldlbecc) browser extension.
2. On [youtube.com](https://youtube.com) while signed in, export cookies in **Netscape format**.
3. Paste them into the `youtube_cookies` field when running the workflow, or save them as a `YOUTUBE_COOKIES` Actions secret for automatic use.

This is not needed in Google Colab.

### Mount DMS as a local drive

**Windows** (Command Prompt):
```
net use Z: https://dms.uom.lk/remote.php/webdav/ /user:<userName> <userPassword>
```

**Linux** (File Manager → Connect to Server):
```
davs://dms.uom.lk/remote.php/webdav/
```

See [`docs/api-reference.md`](docs/api-reference.md) for the underlying Nextcloud/DMS API calls. Filenames are automatically sanitized before upload (any character outside `[a-zA-Z0-9_.]`, including spaces, becomes an underscore).

## Project Structure

```
UoM-DMS-Toolkit/
├── UoM_DMS_Toolkit.ipynb        # Colab notebook (sign in, download, upload, share)
├── .github/workflows/dms.yml    # GitHub Actions workflow
├── docs/
│   └── api-reference.md         # Nextcloud/DMS API command reference
├── CONTRIBUTING.md
└── README.md
```

## Disclaimer

For personal, educational use with your own University of Moratuwa DMS account only. Respect copyright and your institution's acceptable-use policy; only download and share content you are permitted to. Never commit your DMS credentials — use GitHub Actions secrets or enter them at runtime.

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

## Author

**Patric Nilackshan** — [GitHub](https://github.com/patricnilackshan) · [LinkedIn](https://linkedin.com/in/patricnilackshan)
