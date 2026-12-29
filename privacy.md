# CyberLens Privacy Policy

**Version:** CyberLens 3.4 for Chrome and Firefox

**Last updated:** December 29, 2026

CyberLens helps you look up IP addresses, domains, URLs and file hashes. It recognizes values in your browser. **Selecting text or opening the right-click menu does not start an external lookup.** When you choose a lookup, your browser opens one or more third-party services. The developer does not receive a copy of your searches.

## What happens in your browser

**The toolbar reads the current selection only when you open it.** On a permitted HTTP or HTTPS page, CyberLens asks the main document of the active tab for one supported value. It does not listen for changes to your selection. If nothing is selected, or if the selection is unsupported, the field starts empty. The popup does not reuse an earlier selection, a right-clicked link or a previous lookup. You can also type or paste a value.

Automatic filling is disabled in private windows and skipped in recognized editable fields and on restricted pages. It does not read the clipboard in the background. Selecting, typing or pasting a value in CyberLens does not send it to a provider.

On permitted top-level web pages, right-clicking a recognized selection, a supported word or an embedded link opens CyberLens's Crystal panel. A valid selection under the pointer takes priority over an underlying link. With no selection, a link uses its destination, not its label. The panel previews the target locally, including any query or fragment. Compatible categories can use just the host instead. Shift + right-click keeps the browser menu. Protected input fields, private windows and unsupported values do not open the panel. The panel is temporary: you can dismiss it and it closes on tab changes or after one minute.

The browser's own menu can also use selected text, links, media addresses or a plain-text value under the pointer. To prevent a menu action from being applied to the wrong page, CyberLens can temporarily hold the target and the page address in that page's memory. This context is separate from the toolbar input. It expires after one minute and is discarded on tab hiding or navigation away. A page-level lookup requires a confirmed background click. If the page cannot confirm it, CyberLens does not send the page address.

Formatting such as paired quotes, surrounding direction marks and invisible wrap hints next to IP separators can be removed locally when recognizing a selection. If a right-click action fails, CyberLens can briefly display an explanation on the source page. This message does not repeat the selected text or page address.

## No saved selections or searches

CyberLens does not request the browser's storage permission. It does not save or sync selections, searches, results or a list of visited pages. Values are used in memory while the relevant menu, popup or requested action is active. The extension has no search history to clear.

**Clear** empties the current popup. It does not change the selection on the underlying web page. If the same text is still selected when you reopen the popup, CyberLens reads that selection again. A lookup you choose in a private window still opens a third-party service.

## When information leaves your browser

- Selecting a provider in the popup or right-click menu opens that provider. Pressing Enter in the popup input opens VirusTotal.
- **Open All** requests a tab for each supported lookup in the chosen category. This can share the value with up to 10 services at once, not the entire catalog.
- Depending on the category, CyberLens uses the IP address, domain, URL or MD5, SHA-1 or SHA-256 hash. It may normalize the value, restore a defanged address, or extract a host from a URL. Hash lookups do not upload the file.

The browser opens the provider's HTTPS address directly. The lookup value may appear in its path, query string or fragment. When you look up a URL, even the part after `#` in the original URL can be encoded into the provider's path or query string and sent to its server. Encoding does not make it private. If the lookup value is in the fragment of the provider's own address, the initial HTTP request omits that fragment, but the provider's page can read it.

The browser may record lookup addresses in its history. Providers may receive your IP address and normal browser request information, use their own cookies, and process or retain lookups under their own privacy policies. Clearing CyberLens does not clear browser history or provider records.

### Services in version 3.4

CyberLens offers 21 distinct tools across four categories. Each category has 10 tools: **VirusTotal, Cisco Talos and IBM X-Force**, plus the seven listed below.

| Category | Additional services |
| --- | --- |
| IP | AbuseIPDB, urlscan.io, Shodan, LevelBlue OTX, MXToolbox, IPinfo, RIPEstat |
| URL | urlscan.io, Lookyloo, Google Safe Browsing, LevelBlue OTX, Wayback Machine, Norton Safe Web, URLQuery |
| Domain | MXToolbox, URLQuery, LevelBlue OTX, urlscan.io, Shodan, Whois.com, Google Safe Browsing |
| Hash | VirScan, PolySwarm, Hybrid Analysis, Triage, LevelBlue OTX, Metalookup, URLQuery |

Some lookups use different parts of the input:

- **RIPEstat** receives the IP address. Its network and routing details may describe the enclosing prefix, not an individual host or a threat verdict.
- **MXToolbox** receives an IP address or hostname for its blocklist check. Hostname checks may include the resolved IP as well. A timeout is not a negative result.
- **Google Safe Browsing** receives the submitted hostname for domain checks or the URL for URL checks.
- **Whois.com** receives the domain, including a subdomain if supplied. It may display registration information for the parent domain.
- **Lookyloo (CIRCL)** receives the full URL in encoded form to find existing captures. A bare origin is searched with a trailing slash. This is a history search, not a safety verdict.
- **VirScan** receives the MD5, SHA-1 or SHA-256 digest in the address of an existing report. CyberLens does not upload a file or request a new scan.
- **urlscan.io** searches existing scans by primary IP address, domain, or page URL.
- **Cisco Talos** receives a SHA-256 hash to prefill its form. You must submit the form there for a result. For MD5 and SHA-1, CyberLens opens the Talos form without including the hash.
- **URLQuery** searches URLs without the scheme, domains by the submitted hostname, and hashes by observed content. Other providers may normalize addresses or omit fragments from their results.

**Do not look up confidential values or addresses you are not authorized to share.** URLs can contain personal details, credentials or private identifiers. CyberLens blocks recognized local hosts, private IP literals and some sensitive URL parameters. It does not resolve hostnames to detect private networks or remove every secret.

## Browser permissions and developer practices

- `contextMenus` adds right-click actions. CyberLens uses the browser's tab and window functions to identify the active tab, request its current selection when the popup opens and open lookup tabs. It does not request the `tabs` or `history` permission.
- Content scripts run on permitted HTTP and HTTPS pages to recognize a requested selection or right-click target and display the Crystal panel. Chrome also uses the local color preference for its toolbar icon. Firefox uses toolbar theme icons and requests `*://*/*` site access to check which native menu actions apply when the menu opens.
- Firefox declares browsing activity (`browsingActivity`), website content (`websiteContent`) and search terms (`searchTerms`) because user-initiated lookups may share page addresses, selected values and search inputs. CyberLens does not read your browser history or monitor unrelated searches.

CyberLens has no developer-operated lookup server, account system, advertising or analytics. It does not send telemetry to the developer, sell user information or use it for profiling. Fonts and icons are packaged locally. You can restrict site access or remove the extension in your browser's settings.

CyberLens uses data obtained through Chrome APIs in accordance with the Chrome Web Store User Data Policy, including its Limited Use requirements.

## Contact and updates

Questions about privacy: [mekvian@proton.me](mailto:mekvian@proton.me). Do not include confidential indicators or credentials in email or public issues.

Changes to this policy are posted in [the CyberLens privacy repository](https://github.com/mekvian/cyberlens-privacy) with an updated date.
