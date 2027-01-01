<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/data-shield-hero-dark.svg">
    <img src="assets/data-shield-hero-light.svg" alt="Data-Shield IPv4 Blocklists: a shield with a centered D and four IPv4 nodes" width="100%">
  </picture>
</div>

<br>

<div align="center">
  <a href="https://github.com/duggytuxy/Data-Shield_IPv4_Blocklist/actions/workflows/cia-integrity.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/duggytuxy/Data-Shield_IPv4_Blocklist/cia-integrity.yml?branch=main&amp;style=flat-square&amp;logo=githubactions&amp;logoColor=white&amp;label=Integrity" alt="Blocklist integrity workflow status">
  </a>
  <a href="#format-and-updates">
    <img src="https://img.shields.io/badge/Scheduled-every%202%20hours-006b61?style=flat-square" alt="Generation scheduled every two hours">
  </a>
  <a href="https://github.com/duggytuxy/Data-Shield_IPv4_Blocklist/commits/main/">
    <img src="https://img.shields.io/github/last-commit/duggytuxy/Data-Shield_IPv4_Blocklist?style=flat-square&amp;logo=github&amp;logoColor=white&amp;label=Repository%20commit&amp;color=122936" alt="Latest repository commit">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-GPLv3-006b61?style=flat-square&amp;logo=gnu&amp;logoColor=white" alt="GNU GPLv3 license">
  </a>
  <a href="https://github.com/duggytuxy/syswarden">
    <img src="https://img.shields.io/badge/SYSwarden-Linux%20defense-122936?style=flat-square" alt="Explore SYSwarden Linux defense">
  </a>
  <a href="https://ko-fi.com/laurentmduggytuxy">
    <img src="https://img.shields.io/badge/Ko--fi-Support-ff5e5b?style=flat-square&amp;logo=kofi&amp;logoColor=white" alt="Support Data-Shield on Ko-fi">
  </a>
</div>

# Data-Shield IPv4 Blocklists

**Community Standard is free. Data-Shield Pro supports the project and includes Critical.**

Data-Shield provides maintained IPv4 blocklists for inbound filtering on firewalls, gateways and web application firewalls. Choose the policy that fits your environment, use the access method below, and review its effect on legitimate traffic.

[Get free Standard](https://raw.githubusercontent.com/duggytuxy/Data-Shield_IPv4_Blocklist/refs/heads/main/prod_data-shield_ipv4_blocklist.txt) · [Compare Standard and Pro](#choose-your-list) · [Set up Pro access](#data-shield-pro-access) · [Open subscriber portal](https://feeds.data-shield.eu/) · [Report a false positive](https://github.com/duggytuxy/Data-Shield_IPv4_Blocklist/issues/new/choose)

## Choose your list

| | Community Standard | Data-Shield Pro |
| :--- | :--- | :--- |
| **Inbound filtering** | A starting point for Internet-facing services, with reviewed exceptions. | Critical includes Standard coverage and additional blocked sources for stricter inbound filtering. Both profiles apply the shared whitelist. |
| **Access and price** | Free through public downloads and mirrors. No account required. | New subscriptions cost €35 per month or €350 per year through PayPal. The subscription supports project maintenance. |
| **Feed format** | Complete IPv4 TXT file and all splits, up to 30,000 addresses per part. | Same format and split size. Both billing options include the complete Critical file and all its splits. |
| **Updates and verification** | Public files, commit history and SHA-256 checksums. | An authenticated manifest identifies one generation and gives the URL, count, byte size and SHA-256 for every file. |

Choose Critical when additional blocking coverage is worth the higher risk of blocking legitimate traffic. Start in a monitored policy and review matches for your services before broad enforcement. One complete profile covers your chosen policy.

[View 20 source IPs from the Pro Critical blocklist](https://data-shield.eu/#observed-sources). Each refresh selects a sample from a verified Critical release. It shows the reported attack types, vectors when available, associated CVEs and the last report time in UTC.

The entry count changes over time. Check your product's capacity against the actual file, including whether it silently truncates oversized imports. There is no fixed 100,000-entry cap.

## Split feeds

Use the complete file if it fits your device. Otherwise, import **every current part of one profile** into the same inbound policy. Each part holds up to 30,000 addresses.

### Community Standard

The table lists the first four public Standard parts. The publisher commits all parts and the complete Standard file together. Check [Standard downloads](https://data-shield.eu/#split-downloads) for the current set. Joining the parts in suffix order reproduces the complete Standard file from the same commit.

| Part | Standard |
| :--- | :--- |
| aa | [Raw Standard aa](https://raw.githubusercontent.com/duggytuxy/Data-Shield_IPv4_Blocklist/main/prod_aa-data-shield_ipv4_blocklist.txt) |
| ab | [Raw Standard ab](https://raw.githubusercontent.com/duggytuxy/Data-Shield_IPv4_Blocklist/main/prod_ab-data-shield_ipv4_blocklist.txt) |
| ac | [Raw Standard ac](https://raw.githubusercontent.com/duggytuxy/Data-Shield_IPv4_Blocklist/main/prod_ac-data-shield_ipv4_blocklist.txt) |
| ad | [Raw Standard ad](https://raw.githubusercontent.com/duggytuxy/Data-Shield_IPv4_Blocklist/main/prod_ad-data-shield_ipv4_blocklist.txt) |

### Critical Pro

**If the [current authenticated manifest](#test-the-private-manifest) lists `ae`, Critical has a fifth part.** A firewall configured only for `aa`, `ab`, `ac` and `ad` will miss the addresses in `ae`. Your subscription includes all parts at no extra charge.

Use this stable **Split ae** URL for scheduled firewall updates when the manifest lists it. It requires the same device credentials as the other Critical parts.

```text
https://feeds.data-shield.eu/feeds/critical/prod_critical_ae_data-shield_ipv4_blocklist.txt
```

- **Fixed split URLs.** Add one connector per part listed in [Critical Pro downloads](https://feeds.data-shield.eu/language/en/downloads). Include each new connector in the same inbound policy and verify its imported count.
- **Complete file.** Keep your existing full-feed URL. It already covers every part.
- **Automated relay.** [Read the manifest at each refresh](https://data-shield.eu/docs/#split-updates) and verify all parts using the versioned URLs from that generation before switching.

### Optional Critical split alerts

Alerts are off by default. If you opt in, we send one email listing the new parts in a generation to the email address on your active, paid PayPal subscription. Routine updates and parts already available when you sign up do not trigger alerts.

1. Open [Manage split email alerts](https://feeds.data-shield.eu/language/en/alerts). Use your checkout browser during the 24-hour session. If prompted, enter just your active device token in **Device bearer token**, without the `Bearer` prefix or Device ID.
2. Select **Email me when a new Critical split is added**. The portal confirms **Email alerts are on for new Critical split files.**
3. To stop alerts, choose **Turn off split alerts** on the same page or enter the code from an alert email in the [unsubscribe form](https://feeds.data-shield.eu/language/en/alerts/unsubscribe) and confirm.

[Alert guide in English](https://data-shield.eu/docs/#split-alerts) · [Alert guide in French](https://data-shield.eu/fr/docs/#split-alerts)

## Stable download URLs

| Destination | Standard |
| :--- | :--- |
| **[GitHub](https://github.com/duggytuxy/Data-Shield_IPv4_Blocklist)** | [Raw file](https://raw.githubusercontent.com/duggytuxy/Data-Shield_IPv4_Blocklist/refs/heads/main/prod_data-shield_ipv4_blocklist.txt) |
| **[GitLab](https://gitlab.com/duggytuxy/Data-Shield-IPv4-Blocklist)** | [Raw file](https://gitlab.com/duggytuxy/Data-Shield-IPv4-Blocklist/-/raw/main/prod_data-shield_ipv4_blocklist.txt?ref_type=heads) |
| **[Codeberg](https://codeberg.org/duggytuxy21/Data-Shield_IPv4_Blocklist)** | [Raw file](https://codeberg.org/duggytuxy21/Data-Shield_IPv4_Blocklist/raw/branch/main/prod_data-shield_ipv4_blocklist.txt) |

For automatic firewall updates, use the GitHub Raw links above. GitLab also distributes the complete Community Standard list and mirrors it to Codeberg. Use the raw text files in the firewall configuration.

### Versioned jsDelivr downloads

For a fixed snapshot, open [Standard downloads on jsDelivr](https://data-shield.eu/#standard-cdn). Choose the complete file or every part from the same edition. Each URL contains the full GitHub commit ID and keeps serving that edition. To update a pinned configuration, replace all its URLs together.

Verify the SHA-256 values displayed for that edition before importing it. If you have older jsDelivr URLs containing `@main` or `@refs/heads/main`, switch to GitHub Raw for automatic updates. Cached branch URLs can serve files from different editions.

## Format and updates

- Plain text, with one public IPv4 address per line.
- No headers, comments, ports, CIDR ranges or IPv6 entries.
- Duplicate addresses removed and addresses sorted numerically.
- Generation scheduled **every two hours**. A new commit appears only when published file content changes.
- The complete Standard file and all its parts are validated before publication on GitHub and GitLab. Downstream mirrors and CDN caches can differ until they refresh.
- Failed generation checks preserve the last validated files. Failed publication is retried independently.

The public repository distributes Community Standard and its usage documentation. Review a file's commit history to check when its content last changed. Neither a successful download nor an unchanged commit proves that your firewall has applied the latest available data.

## Deployment strategy

1. **Start with the standard profile.** Check the number of entries and your device's import limits.
2. **Apply the list to inbound Internet traffic.** Match the remote source address on traffic reaching the gateway or your published services. Do not apply the feed as a blanket outbound destination blocklist.
3. **Review rule ordering and local exceptions.** Preserve required administration and business access. A whitelist must take precedence according to your firewall's own rule model.
4. **Observe before broad enforcement.** Use logging or a limited deployment to inspect matches and identify legitimate services that need exceptions.
5. **Refresh and monitor.** Configure automatic retrieval where supported. Check fetch failures, truncation warnings and the number of entries actually loaded. Keep the last working rules if a download or import fails.

### Platform integration guides

The [Data-Shield website documentation](https://data-shield.eu/docs/) provides setup instructions, copyable feed URLs and commands, capacity checks, and verification steps for eighteen platforms.

| Platform | Integration method |
| :--- | :--- |
| **[FortiOS / FortiGate](https://data-shield.eu/docs/fortios/)** | Native HTTPS IP address external feed. |
| **[UniFi](https://data-shield.eu/docs/unifi/)** | Dynamic IPv4 Network List with zone-based firewall policies. |
| **[Zyxel USG FLEX](https://data-shield.eu/docs/zyxel/)** | Check shared capacity across splits and use a private HTTPS relay for Critical Pro. |
| **[Palo Alto / PAN-OS](https://data-shield.eu/docs/palo-alto/)** | IP External Dynamic List with certificate validation. |
| **[OPNsense](https://data-shield.eu/docs/opnsense/)** | Regularly refreshed URL table alias. |
| **[pfSense CE / Plus](https://data-shield.eu/docs/pfsense/)** | Native URL Table (IPs), with daily refresh and capacity checks. |
| **[Sophos Firewall](https://data-shield.eu/docs/sophos/)** | SFOS 22.0 third-party threat feeds, with entitlement and polling checks. |
| **[VyOS](https://data-shield.eu/docs/vyos/)** | Native remote groups, with release-specific refresh settings. |
| **[MikroTik RouterOS](https://data-shield.eu/docs/routeros/)** | RouterOS v7 with a Linux controller for verified complete-feed updates. |
| **[OpenWrt](https://data-shield.eu/docs/openwrt/)** | OpenWrt 25.12 with native banIP feeds and scheduled two-hour reloads. |
| **[Stormshield / SNS](https://data-shield.eu/docs/stormshield/)** | Validated CSV conversion and manual custom web services import. |
| **[IPFire](https://data-shield.eu/docs/ipfire/)** | Locally maintained source definitions with native two-hour update eligibility and Core Update persistence checks. |
| **[F5 BIG-IP / AFM](https://data-shield.eu/docs/f5-big-ip/)** | AFM custom IP Intelligence feeds with two-hour HTTPS polling and scoped source-address enforcement. |
| **[Barracuda CloudGen](https://data-shield.eu/docs/barracuda/)** | External feeds through Control Center, with capacity and distribution checks. |
| **[OpenCTI](https://data-shield.eu/docs/opencti/)** | Headerless CSV feeds for IPv4 observables, with hourly ingestion and explicit provenance. |
| **[MISP](https://data-shield.eu/docs/misp/)** | Freetext feed caches for attribute correlation, refreshed by dedicated two-hour jobs. |
| **[CrowdSec](https://data-shield.eu/docs/crowdsec/)** | Verified two-hour LAPI imports with three-hour ban decisions, local allowlists and bouncer enforcement checks. |
| **[nftables](https://data-shield.eu/docs/nftables/)** | Verified atomic replacement of dedicated IPv4 sets, with two-hour refresh and persistent last-successful state. |

OpenCTI and MISP provide investigation workflows. Raw IP feeds do not automatically import CVE associations or establish successful exploitation; the guides explain how to preserve dated evidence and verify current membership.

The [UniFi guide in this repository](docs/unifi.md) also remains available. Check the guide for your release and appliance model. Product refresh intervals can be longer than Data-Shield's generation interval; the Stormshield workflow requires a manual import.

IP-based blocking is one layer of protection. It complements application security, patching, authentication, rate limiting and monitoring. It cannot identify every attack, and shared or reassigned addresses can produce false positives.

## False positives and corrections

[Open a false-positive report](https://github.com/duggytuxy/Data-Shield_IPv4_Blocklist/issues/new/choose) with:

- The affected IPv4 address and the list you use.
- The legitimate service affected and the time of the observed block.
- A concise explanation and sanitized evidence that helps reproduce the issue.

Do not post credentials, private logs or personal information in a public issue. For sensitive evidence or security vulnerabilities, follow the [security policy](SECURITY.md). If access must be restored immediately, apply a narrowly scoped local exception while the report is reviewed.

## Data-Shield Pro access

1. **Choose a subscription.** Open the [subscriber portal](https://feeds.data-shield.eu/) and choose **€35 per month** or **€350 per year**. Both recurring PayPal plans include the same Critical feed and support community maintenance. If you already started an order, [resume your existing checkout](#resume-an-interrupted-pro-checkout).
2. **Approve and confirm.** Approve the subscription in PayPal and return to Data-Shield. The portal verifies the payment. If it shows **Confirming your payment**, use **Check payment status again** on the existing order. After confirmation, the browser opens the [integration guide](https://data-shield.eu/docs/#subscriber-setup).
3. **Collect your device credential.** Reopen the portal in the same browser used for checkout and claim your token promptly. The checkout browser session lasts 24 hours from when it starts. Choose **Check payment and issue or replace device token**, then **Show device credential**. Save the **Device ID** and **Bearer token** in a password manager. Issuing a replacement invalidates the previous token issued through this browser. **Verify my feed downloads** checks that this device can fetch the feed.
4. **Connect a device.** Create a named token for each firewall or relay under [Manage firewall and relay tokens](https://feeds.data-shield.eu/language/en/devices). Authenticate over HTTPS with the token in the `Authorization: Bearer <device-token>` header. For HTTP Basic, use the Device ID as the username and the device token as the password. For appliances that accept only a URL, use a relay on your own network that authenticates upstream and allows access only from your appliance. Keep credentials out of feed URLs, logs and public tickets.
5. **Choose full or split and verify.** The [Critical Pro downloads page](https://feeds.data-shield.eu/language/en/downloads) lists the stable `.txt` URLs for the complete list and every current split. Use the complete file if it fits, or import every split into the same inbound policy. If you operate a manifest-aware relay, use the versioned URLs from one manifest generation and verify the byte sizes, record counts and SHA-256 before switching. Concatenating the parts in order reproduces the complete file byte for byte. For fixed connectors, [enable optional split alerts](#optional-critical-split-alerts) to learn when to add a part.
6. **Migrate and monitor.** Replace previous public Critical URLs with authenticated downloads. Configure a refresh schedule appropriate for your appliance. Monitor the last successful generation and imported count, and retain the previous validated rules if a refresh fails. Standard and its splits keep their public URLs.

### Connect a FortiGate to Critical Pro

1. Open [Critical Pro downloads](https://feeds.data-shield.eu/language/en/downloads). If the feed fits your FortiGate, choose **Copy** beside **Full list** to copy the following stable URL.

   ```text
   https://feeds.data-shield.eu/feeds/critical/prod_critical_data-shield_ipv4_blocklist.txt
   ```

   If you need smaller lists, copy the URL of **each** current split and create one connector per split. If the current manifest includes **Split ae**, add it as a fifth connector in the same inbound policy. The URL for split **aa** is shown below.

   ```text
   https://feeds.data-shield.eu/feeds/critical/prod_critical_aa_data-shield_ipv4_blocklist.txt
   ```

   FortiOS imports the IPv4 addresses from these `.txt` files. The separate `manifest.json` provides a file inventory and checksums for compatible tools.

2. In FortiOS, open **Security Fabric > External Connectors > Create New** and choose **IP Address**. Enable **Status**, enter a **Name** such as `Data-Shield-Critical`, choose **External Feed** under **Update method** if shown, and paste the chosen `.txt` URL into **URL of external resource**.
3. Enable **HTTP basic authentication**. Enter this FortiGate's **Device ID** in **Username** and its **Device token** in **Password**, then click **OK**. Use the same pair for all split connectors on this FortiGate. Give each other firewall or relay its own token.
4. After the first refresh, go back to **Security Fabric > External Connectors**, select the connector and click **Edit**. Check **Last Update** for a recent successful fetch, then click **View Entries** and confirm IPv4 addresses are present. Repeat for every configured split. A bare browser request can return an empty **HTTP 401** response because it sends no device credentials. If the FortiGate itself reports **401**, recheck **HTTP basic authentication**, the Device ID and the current token.

[FortiOS guide in English](https://data-shield.eu/docs/fortios/) · [FortiOS guide in French](https://data-shield.eu/fr/docs/fortios/) · [Fortinet configuration and update history](https://docs.fortinet.com/document/fortigate/7.4.10/administration-guide/379433/configuring-a-threat-feed)

### Resume an interrupted Pro checkout

For either plan, reopen the [subscriber portal](https://feeds.data-shield.eu/) within **24 hours of first opening checkout**, using the same browser profile and cookies on the same device. Select **Resume PayPal checkout** to continue. If you already approved in PayPal, select **Check payment status again** on the existing order.

If PayPal cannot find the subscription, **your order stays pending**. If it is still missing or the 24-hour session has expired, choose [Have my order checked](https://feeds.data-shield.eu/support/order). The private form works from another browser, even without a PayPal receipt. Include your `DS-` order reference if you have it, then save the `DSC-` case reference shown after submission. Wait for the review before starting another purchase to avoid paying twice.

If you already paid, support can verify your payment and ownership, then send you a one-use code to recover access on the new device. [Enter your recovery code](https://feeds.data-shield.eu/support/recover) · [Full recovery steps](https://data-shield.eu/docs/#resume-pro-checkout).

### Test the private manifest

With curl, replace `YOUR_DEVICE_ID` below with the ID shown by the portal. At curl's password prompt, enter the device token. This keeps the token out of the URL and shell history.

```sh
curl --fail --silent --show-error --proto '=https' \
  --user 'YOUR_DEVICE_ID' \
  --output critical-manifest.json \
  https://feeds.data-shield.eu/feeds/critical/manifest.json
```

The JSON contains `generation` and an ordered `files` array. Each `url` is a versioned path on `https://feeds.data-shield.eu` and requires the same device authentication. A scheduled appliance download needs a stable URL so it can move to newer generations. For each desired file, append its `name` to `https://feeds.data-shield.eu/feeds/critical/`. To refresh several parts together, fetch a fresh manifest each time and use its versioned URLs. See the [subscriber integration guide](https://data-shield.eu/docs/#subscriber-setup) for setup and platform instructions.

## Project and support

Maintained by **Laurent Minne / Duggy Tuxy**. You can support the project's maintenance with an [optional donation on Ko-fi](https://ko-fi.com/laurentmduggytuxy). Donations are separate from Pro subscriptions.

For Linux host protection, explore [SYSwarden](https://syswarden.io) and its [repository](https://github.com/duggytuxy/syswarden).

See [contributing](CONTRIBUTING.md), the [code of conduct](CODE_OF_CONDUCT.md), and the [GNU GPLv3 license](LICENSE).

Copyright 2023-2026 Laurent Minne / Duggy Tuxy.
