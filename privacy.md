# CyberLens Privacy Policy

**Version:** CyberLens 3.0.7 for Chrome and Firefox

**Last updated:** December 28, 2026

CyberLens helps you look up IP addresses, domains, URLs and file hashes. It recognizes values in your browser. **Selecting text or opening the right-click menu does not start an external lookup.** When you choose a lookup, your browser opens one or more third-party services. The developer does not receive a copy of your searches.

## What happens in your browser

On pages where the extension is allowed to run, CyberLens checks selected text and right-clicked links or media for a supported value. It can automatically remember a recognized value for the toolbar popup, even if you never open a provider. The popup also processes text you type or paste.

For a right-click on plain text, CyberLens can recognize the single value under the pointer. To match it to the correct page, the page script temporarily holds the value, the page address and the time. This is separate from the popup record. The script stops using the value after 60 seconds, when the page address changes or when the page is hidden. A page-level lookup uses the page address only when the page script confirms a background click. If the script cannot respond, this lookup stops without sending the page address. Use the popup to check the exact value before sharing it.

## What is saved and how to clear it

CyberLens uses browser session memory (`storage.session`) for one recent recognized value. The record can include the original and normalized text, the indicator type and category, the hash algorithm and a timestamp. A new recognized selection or lookup can replace it. The extension does not maintain a persistent search history or sync this record across devices.

**Clear** empties the popup and removes the matching saved record. If you have edited the field or a newer selection has replaced it, that other record is not removed. The session record is also lost when the browser session ends or the extension is removed. CyberLens skips automatic capture in recognized editable fields and does not use this prefill record in private browsing. A lookup you choose in a private window still opens an external service.

## When information leaves your browser

- Selecting a provider in the popup or right-click menu opens that provider. Pressing Enter in the popup input opens VirusTotal.
- **Open All** requests a tab for each of the ten providers in the chosen category. This can share the value with multiple independent services at once.
- Depending on the category, CyberLens uses the IP address, domain, URL or MD5, SHA-1 or SHA-256 hash. It may normalize the value, restore a defanged address, or extract a host from a URL. Hash lookups do not upload the file.

The browser opens the provider's HTTPS address directly. The value may be included in the path, query string or URL fragment, sometimes in encoded form. Encoding does not make it private. A fragment is not sent in the initial HTTP request, but the destination page can read it. The browser may record lookup addresses in its history. Providers may receive your IP address and normal browser request information, use their own cookies, and process or retain lookups under their own privacy policies. Clearing CyberLens does not clear browser history or provider records.

### Services in version 3.0.7

Each category includes **VirusTotal, Cisco Talos and IBM X-Force**, plus the following seven services:

| Category | Additional services |
| --- | --- |
| IP | AbuseIPDB, urlscan.io, Shodan, LevelBlue OTX, MXToolbox, IPinfo, Spamhaus |
| URL | urlscan.io, Lookyloo, Google Safe Browsing, LevelBlue OTX, Wayback Machine, Norton Safe Web, URLQuery |
| Domain | MXToolbox, URLQuery, LevelBlue OTX, urlscan.io, Shodan, Whois.com, Spamhaus |
| Hash | VirScan, PolySwarm, Hybrid Analysis, Triage, LevelBlue OTX, Metalookup, URLQuery |

Some lookups use different parts of the input:

- **Whois.com** receives the domain, including a subdomain if supplied. It may display registration information for the parent domain.
- **Lookyloo (CIRCL)** receives the full URL in encoded form to find existing captures. A bare origin is searched with a trailing slash. This is a history search, not a safety verdict.
- **VirScan** receives the MD5, SHA-1 or SHA-256 digest in the address of an existing report. CyberLens does not upload a file or request a new scan.
- **urlscan.io** searches existing scans by primary IP address, domain, or page URL.
- **Cisco Talos** receives a SHA-256 hash to prefill its form. You must submit the form there for a result. For MD5 and SHA-1, CyberLens opens the Talos form without including the hash.
- **URLQuery** searches URLs without the scheme, domains by the submitted hostname, and hashes by observed content. Other providers may normalize addresses or omit fragments from their results.

**Do not look up confidential values or addresses you are not authorized to share.** URLs can contain personal details, credentials or private identifiers. CyberLens blocks recognized local hosts, private IP literals and some sensitive URL parameters. It does not resolve hostnames to detect private networks or remove every secret.

## Browser permissions and developer practices

- `contextMenus` adds right-click actions. `storage` supports session prefill.
- Site access (`*://*/*` and content script matches for `<all_urls>`) enables recognition on permitted pages. Chrome also uses the page's color preference for its toolbar icon. Firefox uses toolbar theme icons.
- Firefox declares browsing activity (`browsingActivity`), website content (`websiteContent`) and search terms (`searchTerms`) because user-initiated lookups may share page addresses, selected values and search inputs. CyberLens does not read your browser history or monitor unrelated searches.

CyberLens has no developer-operated lookup server, account system, advertising or analytics. It does not send telemetry to the developer, sell user information or use it for profiling. Fonts and icons are packaged locally. You can restrict site access or remove the extension in your browser's settings.

## Contact and updates

Questions about privacy: [mekvian@proton.me](mailto:mekvian@proton.me). Do not include confidential indicators or credentials in email or public issues.

Changes to this policy are posted in [the CyberLens privacy repository](https://github.com/mekvian/cyberlens-privacy) with an updated date.
