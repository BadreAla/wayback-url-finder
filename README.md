# wayback-url-finder
A Chrome extension for discovering archived URLs using the Wayback Machine. Useful for Bug Bounty Hunters, Security Researchers, and OSINT Enthusiasts.
Features
Instant URL Lookup – Quickly fetch archived URLs from the Wayback Machine.
Four Search Modes:
Main Domain URLs (https://example.com/*)
Wildcard Domain URLs (*.example.com/*)
Specific Path URLs (https://example.com/path/*)
Sensitive File Extensions (.pdf, .sql, .json, .env, .bak, etc.)
Installation
Download or clone this repository:

git clone https://github.com/coffinxp/wayback-url-finder.git
Open Chrome and navigate to chrome://extensions/

Enable "Developer mode" in the top-right corner

Click "Load unpacked" and select the folder where you saved the project

The Wayback URL Finder icon should now appear in your Chrome toolbar

Usage
Navigate to any webpage
Click the Wayback URL Finder icon in your Chrome toolbar
Choose one of the following options:
Main Domain URLs
Wildcard Domain URLs
Specific Path URLs
Sensitive File Extensions
The extension will open the corresponding Wayback Machine results in a new tab
Example Queries
Main Domain
https://web.archive.org/cdx/search/cdx?url=example.com/*&collapse=urlkey&output=text&fl=original
Wildcard Domain
https://web.archive.org/cdx/search/cdx?url=*.example.com/*&collapse=urlkey&output=text&fl=original
Specific Path
https://web.archive.org/cdx/search/cdx?url=https://example.com/path/*&collapse=urlkey&output=text&fl=original
Sensitive File Extensions
https://web.archive.org/cdx/search/cdx?url=*.example.com/*&collapse=urlkey&output=text&fl=original&filter=original:.*\.(xls|xml|xlsx|json|pdf|sql|doc|docx|pptx|txt|zip|tar\.gz|tgz|bak|7z|rar|log|cache|secret|db|backup|yml|gz|git|config|csv|yaml|md|md5|exe|dll|bin|ini|bat|sh|tar|deb|rpm|iso|img|apk|msi|env|dmg|tmp|crt|pem|key|pub|asc)$
