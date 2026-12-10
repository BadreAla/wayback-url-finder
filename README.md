# 🔍 Wayback URL Finder

A Chrome extension for discovering archived URLs using the Wayback Machine. Useful for Bug Bounty Hunters, Security Researchers, and OSINT Enthusiasts.

## 🚀 Features

- Instant URL Lookup – Quickly fetch archived URLs from the Wayback Machine.
- Four Search Modes:
  1. Main Domain URLs
  2. Wildcard Domain URLs
  3. Specific Path URLs
  4. Sensitive File Extensions (`.pdf`, `.sql`, `.json`, `.env`, `.bak`, etc.)

## 📥 Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/coffinxp/wayback-url-finder.git
   ```

2. Open Chrome and navigate to `chrome://extensions/`.
3. Enable **Developer mode**.
4. Click **Load unpacked**.
5. Select the downloaded project folder.
6. The Wayback URL Finder extension will appear in Chrome.

## 💻 Usage

1. Navigate to any webpage.
2. Click the Wayback URL Finder icon in Chrome.
3. Choose a search mode:
   - Main Domain URLs
   - Wildcard Domain URLs
   - Specific Path URLs
   - Sensitive File Extensions
4. The extension opens the corresponding Wayback Machine results in a new tab.

## 🔎 Example Queries

### 1. Main Domain

```text
https://web.archive.org/cdx/search/cdx?url=example.com/*&collapse=urlkey&output=text&fl=original
```

### 2. Wildcard Domain

```text
https://web.archive.org/cdx/search/cdx?url=*.example.com/*&collapse=urlkey&output=text&fl=original
```

### 3. Specific Path

```text
https://web.archive.org/cdx/search/cdx?url=https://example.com/path/*&collapse=urlkey&output=text&fl=original
```

### 4. Sensitive File Extensions

```text
https://web.archive.org/cdx/search/cdx?url=*.example.com/*&collapse=urlkey&output=text&fl=original&filter=original:.*\.(xls|xml|xlsx|json|pdf|sql|doc|docx|pptx|txt|zip|tar\.gz|tgz|bak|7z|rar|log|cache|secret|db|backup|yml|gz|git|config|csv|yaml|md|md5|exe|dll|bin|ini|bat|sh|tar|deb|rpm|iso|img|apk|msi|env|dmg|tmp|crt|pem|key|pub|asc)$
```

## 🎯 Use Cases

- Bug Bounty Reconnaissance
- Historical URL Discovery
- OSINT Research
- Attack Surface Mapping
- Security Assessment

## ⚠️ Disclaimer

This tool is intended for educational purposes and authorized security research only. Always obtain proper permission before testing any website or domain.

## 👨‍💻 Author

Security Researcher | Bug Bounty Enthusiast

## ⭐ Support

If you find this project useful, don't forget to give it a star!
