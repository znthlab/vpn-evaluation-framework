# VPN EVALUATION FRAMEWORK

**Last Reviewed:** December 24, 2026

> **Maintainer's Note:**
> Most VPN recommendations are affiliate marketing disguised as objective advice, perpetuating the false premise that VPNs provide "anonymity." They do not. A VPN merely shifts trust from your ISP to the provider. This framework is designed for security researchers and high-risk users who require verifiable evidence of architectural and legal integrity, discarding all marketing fluff.

---

## Scope and Valid Use Cases

VPNs do not provide anonymity. They do not hide visited websites from the provider, nor do they protect against endpoint compromise, browser fingerprinting, or state-level adversaries capable of correlating traffic at both ends of a tunnel. 

This framework evaluates VPNs strictly for three valid use cases:
1. **Hostile Network Mitigation:** Securing traffic on public Wi-Fi or networks with documented ISP MitM attacks, DNS hijacking, or traffic manipulation.
2. **IP Obfuscation:** Hiding a user's true IP address from peer-to-peer trackers, web scrapers, and basic corporate surveillance.
3. **Geo-Blocking Circumvention:** Accessing region-locked content (acknowledged as an ongoing arms race, not a privacy feature).

*Rule:* Any provider marketing "total anonymity" or "military-grade secrecy" is immediately disqualified. State-level threat models require anonymity networks (e.g., Tor, Whonix), not commercial VPNs.

---

## Selection Methodology

Solutions are evaluated on four primary criteria, prioritizing verifiable evidence over marketing assertions:

1. **Verifiable Privacy Architecture:** No-logs policies must be validated by independent third-party audits that explicitly cover both server infrastructure and client applications (including cryptographic dependencies), or real-world legal/physical stress tests (e.g., court orders, hardware seizures) where the provider was demonstrably unable to produce user data. *Note: "Warrant canaries" alone are legally contested and insufficient; they must be supplemented by granular, regularly published transparency reports detailing the exact volume and nature of all legal requests.*
2. **Security Infrastructure:** Mandatory 100% RAM-only (diskless) servers with full-disk encryption to ensure data volatility upon power loss. Tunneling protocols must be modern and strictly configured (e.g., WireGuard with disciplined `PersistentKeepalive` and proactive key rotation to mitigate its static key architecture, or OpenVPN with TLS 1.3). Emerging support for hybrid post-quantum key exchange (e.g., X25519 hybridized with NIST-standardized ML-KEM / FIPS 203) is a strong positive differentiator for forward secrecy against "harvest now, decrypt later" threats. Clients must feature system-level kill switches and verified protection against DNS, IPv6, and WebRTC leaks.
3. **Client Health and Maintenance:** Regular, documented security updates across all major platforms. A lapse exceeding six (6) months without a client security update is classified as a critical vulnerability risk. Given that VPN clients operate with elevated system privileges, providers must also demonstrate secure build pipelines (e.g., reproducible builds, SLSA compliance, or cryptographically signed CI/CD artifacts) to mitigate supply chain compromise.
4. **Transparency of Ownership and Jurisdictional Reality:** Clear, public disclosure of corporate structure and beneficial ownership to prevent opaque acquisitions or jurisdictional arbitrage. Additionally:
   - **De-emphasis of "Eyes" Alliances:** Avoidance of providers based solely on "Five/Nine/Fourteen Eyes" intelligence alliances is a misunderstanding of operational reality; intelligence services are primarily limited from operating *within* their own borders, not outside them. Verifiable, technically enforced no-logs architecture (e.g., RAM-only, cryptographic non-retention) supersedes jurisdictional geography.
   - **Provider-Native DNS Preference:** The framework explicitly rewards VPN providers that operate their own hardened, no-logs DNS resolvers. Chaining a VPN with third-party commercial DNS filtering services (e.g., NextDNS, Cloudflare 1.1.1.1) is discouraged, as it introduces an unnecessary, unvetted trust boundary and potential metadata leakage point.

---

## Battle-Tested Provider Analysis

Providers must empirically prove they cannot betray the user under legal or physical duress. The following represent the current baseline for verifiable integrity:

1. **Mullvad VPN**
- **Verification Event:** April 2023. Swedish authorities (NOA) executed a search warrant at Mullvad's headquarters demanding customer data. Swedish law does not compel the creation of data that does not exist; authorities seized hardware and left empty-handed.
- **Architecture:** 100% RAM-only servers. No email required (randomized 16-digit account numbers). Accepts physical cash and Monero.
- **Assessment:** The gold standard for verifiable no-logs architecture. It is logistically impossible for the provider to tie an account to a real-world identity.

2. **Windscribe**
- **Verification Events:** 
  - *Early 2024 Dutch Server Seizure & April 2025 Greek Court Dismissal:* Dutch authorities physically seized a server without a warrant, finding only a stock OS due to RAM-only architecture. Subsequently, a Greek court dismissed criminal charges against Windscribe's co-founder because the demanded user data did not exist.
  - *December 2026 Jurisdictional Relocation:* Following the royal assent of Canada's Bill C-22 (Lawful Access Act) on December 16, 2026—which grants the government powers to mandate up to 6 months of metadata retention and impose gag orders—Windscribe announced it is relocating its headquarters out of Canada to avoid being forced to log user data.
- **Architecture:** 100% RAM-only servers. Fully open-source clients.
- **Assessment:** Elite, battle-tested privacy architecture. The proactive decision to abandon its home jurisdiction rather than risk compromising its no-logs policy under new surveillance laws strongly reinforces its commitment to user privacy. Requires an email for account recovery (a minor anonymity trade-off), but its technical and legal precedents prove it withstands state-level pressure.

3. **Proton VPN**
- **Verification Event:** 2022 Swiss Legal Proceeding. Swiss authorities compelled Proton to log *forward-looking* connection timestamps for a specific account, as historical data did not exist. Proton complied with the narrow mandate (providing zero browsing activity) and subsequently re-architected systems to eliminate even this residual metadata.
- **Architecture:** RAM-only servers with full-disk encryption. "Secure Core" multi-hop routing. Active deployment of post-quantum resistant tunnels.
- **Assessment:** Highly secure, audited architecture backed by strong Swiss privacy laws. Ideal for jurisdictional safety, though it lacks anonymous payment options.

4. **IVPN**
- **Verification Event:** Rigorous, recurring independent audits of its no-logs policy and infrastructure (e.g., by Cure53), coupled with a public transparency report history that has never folded to external pressure.
- **Architecture:** 100% RAM-only servers. No email required. Accepts physical cash and Monero.
- **Assessment:** Operates with a level of corporate transparency and ethical commitment mirroring Mullvad, serving as a highly viable alternative outside of Sweden.

---

## Notable Exclusions and Critiques

- **OVPN:** Explicitly excluded. While its historical server architecture and legal precedents were once exemplary, it was acquired in May 2023 by Pango, a U.S.-based entity that also owns consumer VPNs (e.g., Hotspot Shield) and VPN review websites. This introduces severe conflicts of interest and jurisdictional arbitrage, invalidating its previous European privacy assurances.
- **Mainstream Commercial Offerings (e.g., NordVPN, ExpressVPN, CyberGhost):** Excluded. Despite strong marketing, their "audits" are frequently limited in scope (e.g., auditing only a browser extension). They often operate under complex, layered corporate entities (e.g., Kape Technologies) that obscure ultimate beneficial ownership.
- **Telemetry-Monetized "Free" VPNs:** Services relying on data brokering, ad injection, or bandwidth resale (e.g., Hola, Betternet) are fundamentally hostile to user privacy and automatically disqualified.

---

## Client Integrity and Security Caveats

- **The Stale Client Vulnerability:** VPN clients operate with elevated system privileges (modifying routing tables, managing TUN/TAP adapters). Unmaintained clients are susceptible to local privilege escalation, memory corruption, or protocol downgrade attacks.
- **Kill Switch Reliability:** Application-level kill switches can be bypassed by OS-level network resets or user-space process termination. This framework mandates providers implementing kernel-level packet filtering (e.g., eBPF/nftables on Linux, WHQL-signed Windows Filtering Platform [WFP] callouts on Windows) that persist across reboots and cannot be bypassed by killing the VPN client process.
- **macOS/iOS Client Architecture:** Clients must exclusively utilize Apple’s modern Network Extension (NE) framework (`NEPacketTunnelProvider`). Any reliance on deprecated kernel extensions (kexts) or requirements to disable System Integrity Protection (SIP) is an immediate disqualification. Furthermore, clients should actively block or restrict mDNS (`.local`) responses to prevent WebRTC-based fingerprinting via mangled IP addresses.
- **WebRTC, DNS, and Local Network Leaks:** Modern browsers can leak the host's true IP via WebRTC. Providers must explicitly block mDNS (Multicast DNS) from bypassing the tunnel, and enforce strict IPv6 routing policies to prevent the OS from preferring native IPv6 routes over the tunneled connection.

---

## Deployment and Migration Considerations

Transitioning network routing requires precise handling to avoid degrading the system's security posture:

- **Residual Artifact Mitigation:** Standard OS uninstallation is frequently insufficient. Utilize the vendor's dedicated removal utility or manually verify the removal of residual TUN/TAP virtual adapters and Windows Filtering Platform (WFP) callouts to prevent post-migration network anomalies.
- **HVCI / VBS Compatibility:** On Windows 11, ensure the chosen VPN client is explicitly compatible with Virtualization-Based Security (VBS) and Hypervisor-Protected Code Integrity (HVCI). Legacy kernel-mode drivers will trigger immediate BSOD events when Memory Integrity is enforced.
- **Linux DNS Routing Enforcement:** On Linux deployments, verify that the VPN client correctly interfaces with `systemd-resolved` (via D-Bus `SetLinkDNS`/`SetLinkDomains` methods) or `NetworkManager`. Clients that merely overwrite `/etc/resolv.conf` without proper integration frequently cause silent DNS leaks to the ISP resolver despite the tunnel appearing active. DNSSEC validation should be enforced to prevent resolver spoofing.
- **Pre-Deployment Verification Checklist:**
  1. Verify the vendor's client update cadence (must be updated within the last 6 months) and check for signed build artifacts.
  2. Confirm the VPN tunnel is the active default route in OS network settings.
  3. Empirically test for DNS, IPv6, and WebRTC leaks via independent platforms (e.g., dnsleaktest.com, ipleak.net) before transmitting sensitive data.
