# CyberLens Privacy Policy

Effective date: December 27, 2026

## Overview

CyberLens is a browser extension for Chrome and Firefox that helps users investigate security artifacts such as IP addresses, domains, URLs, and file hashes by opening lookups in third-party security and OSINT services selected by the user.

CyberLens does not operate a backend service, require a user account, run analytics, show advertising, sell data, or track users.

## Information handled locally

CyberLens may handle the following information inside the user's browser:

- Text typed or pasted into the CyberLens popup.
- Text selected on a webpage.
- The single plain-text indicator directly under the pointer when right-clicking on a permitted page.
- Link, media, or page URLs available through the browser context menu.
- The detected indicator type, such as IP address, URL, domain, or hash.
- The most recent recognized indicator and timestamp, kept in browser session memory (`storage.session`) so the popup can restore the last workflow until the browser closes or the user clicks Clear.

This information remains in the user's browser unless the user chooses to open an external tool from CyberLens. Private/incognito contexts and editable fields are excluded from saving to session memory.

## Information CyberLens does not collect

CyberLens does not collect, store on developer servers, or transmit to the developer:

- Names, email addresses, account identifiers, or contact details.
- Passwords, payment information, or authentication tokens.
- Browsing history for tracking or profiling.
- Cookies or cross-site tracking identifiers.
- Analytics, telemetry, advertising, or marketing data.

CyberLens does not sell, rent, or monetize user data.

## Third-party security tools

CyberLens provides shortcuts to third-party security and OSINT services. When the user clicks a tool button, presses Enter, uses a context menu action, or chooses Open All, CyberLens opens the selected third-party website(s) and includes the chosen indicator in that website's URL, path, query string, or URL fragment.

Those requests are sent directly from the user's browser to the selected third-party service. CyberLens does not control those services, and their privacy practices are governed by their own policies.

Active third-party tools in CyberLens 3.0.3 are: VirusTotal, Cisco Talos, IBM X-Force, AbuseIPDB, Kaspersky OpenTIP, Shodan, LevelBlue OTX, MXToolbox, IPinfo, Spamhaus, urlscan.io, Google Safe Browsing, Wayback Machine, Norton Safe Web, URLQuery, Robtex, PolySwarm, Hybrid Analysis, Triage, and Metalookup.

Users should not submit sensitive, confidential, or private data to third-party tools unless they understand and accept the privacy policy of the selected service. Certain credential-bearing URL parameters are filtered locally, but this is not comprehensive redaction.

## Browser permissions

CyberLens requests browser permissions only to provide its extension features:

- `contextMenus`: to show CyberLens actions in the right-click menu.
- `storage`: to keep the most recent recognized indicator and timestamp in browser session memory (`storage.session`) for popup prefill.
- Host access (`*://*/*` and content script matches `<all_urls>`): to recognize selected text, right-clicked plain-text indicators, and right-clicked links on permitted webpages, and to update the toolbar icon theme.

These permissions are not used for advertising, analytics, tracking, or selling data.

## Data sharing

CyberLens does not automatically share user data with third parties. Data is sent to a third-party security tool only when the user chooses to open that tool from CyberLens. A URL may contain private query or fragment information.

## Retention and user control

The latest indicator is held in browser session memory until it is overwritten, cleared with the Clear button, cleared when the browser session ends, or CyberLens is removed.

Users can avoid sending data to third-party services by not opening those tools from CyberLens. Users can also remove the extension at any time through browser settings.

## Security

CyberLens does not operate a backend service and does not maintain a server-side database of user information. Interactions with third-party tools occur directly between the user's browser and the selected service.

## Changes to this policy

This privacy policy may be updated from time to time. Updates will be posted in this repository with a new effective date.

## Contact

For support, feedback, or collaboration, contact [mekvian@proton.me](mailto:mekvian@proton.me). Do not include private indicators, credentials, or confidential investigation data in email or public issues.

GitHub: [mekvian](https://github.com/mekvian).
