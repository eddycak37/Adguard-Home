# AdGuard Home in my homelab

This is my personal, hands-on guide to installing and configuring AdGuard Home in a Proxmox homelab. It records what I learned, the settings I explored, and the places where your own network may call for a different choice. It is not official AdGuard documentation.

## Table of contents

- [Why AdGuard Home?](#why-adguard-home)
- [What is AdGuard Home?](#what-is-adguard-home)
- [My homelab and installation environment](#my-homelab-and-installation-environment)
  - [My current guest allocation](#my-current-guest-allocation)
  - [The original helper-script defaults](#the-original-helper-script-defaults)
  - [Installation walkthrough](#installation-walkthrough)
- [First-time setup](#first-time-setup)
- [Configuration notes](#configuration-notes)
  - [General settings](#general-settings)
  - [DNS settings and upstream resolvers](#dns-settings-and-upstream-resolvers)
  - [Encryption settings](#encryption-settings)
  - [Client settings](#client-settings)
  - [DNS blocklists and filters](#dns-blocklists-and-filters)
- [Connecting your devices](#connecting-your-devices)
- [Troubleshooting](#troubleshooting)
- [Security and privacy](#security-and-privacy)
- [Where AdGuard Home fits in my homelab](#where-adguard-home-fits-in-my-homelab)
- [Official resources](#official-resources)
- [Conclusion](#conclusion)

## Why AdGuard Home?

I first installed AdGuard Home because I wanted to read manhua on my iPad without intrusive ads appearing whenever I tapped the screen. Network-wide filtering is also useful for general browsing, but stopping those interruptions was my main motivation.

I already used the AdGuard browser extension with Firefox, so AdGuard Home felt like a natural next step. [Pi-hole](https://pi-hole.net/) is also a perfectly valid network-wide DNS filtering solution. I chose AdGuard Home because I was familiar with its ecosystem and wanted to keep things simple—not because one product is universally better. The configuration took me more research than I expected; I watched videos and read Reddit threads and community discussions before I had a setup that worked for me.

## What is AdGuard Home?

AdGuard Home is software you run on your own network that provides DNS filtering for devices configured to use it. DNS is the system that looks up a domain name and returns the address a device needs to connect. AdGuard Home checks each DNS request against its filtering rules and blocklists:

- If a request is allowed, AdGuard Home forwards it to an upstream DNS resolver and returns the answer to the device.
- If a request matches a blocking rule, AdGuard Home returns the configured blocking response instead of resolving it normally.

This can reduce connections to known advertising, tracking, phishing, or otherwise unwanted domains. It also supports client-specific settings, so different devices can use different policies.

```mermaid
flowchart LR
    D[Device] -->|DNS question| A[AdGuard Home]
    A -->|Allowed request| U[Upstream DNS resolver]
    U -->|DNS answer| A
    A -->|Resolved address| D
    D -->|Connects to the resolved address| I[Internet service]
    A -->|Blocked by a rule| B[Configured block response]
    B --> D
```

DNS filtering does not remove every ad. Some ads are served from the same domains as legitimate content, so blocking the domain can break the content too. DNS filtering complements, rather than replaces, browser-level protection and endpoint security.

## My homelab and installation environment

I run AdGuard Home in an LXC container on Proxmox VE. It provides DNS filtering for my network and runs separately from my Docker applications.

### My current guest allocation

| Component | My setup |
|---|---|
| Hypervisor | Proxmox VE |
| Guest type | LXC container |
| Guest ID | 100 |
| Service | AdGuard Home |
| CPU allocation | 2 CPUs |
| Memory | 1.75 GB RAM |
| Swap | 512 MB |
| Boot disk | 5.82 GB |
| Role | Network-wide DNS filtering |

These are the allocations for my current guest, not minimum requirements. Choose resources appropriate to your own host and workload.

### The original helper-script defaults

My original walkthrough recorded these resource values for the helper script's default installation:

| Resource | Original walkthrough |
|---|---:|
| CPU | 1 core |
| RAM | 512 MB |
| Disk | 2 GB |

Those are historical example values, not universal requirements. The current community script offers OS choices and may use different defaults for different choices. When I reviewed it, the Debian preset used 1 CPU, 512 MB RAM, and 2 GB disk, while the Alpine preset used 1 CPU, 256 MB RAM, and 1 GB disk. Review the live script and resource selections before creating your container.

### Installation walkthrough

I used the [Proxmox VE Community Scripts](https://community-scripts.github.io/ProxmoxVE/) project and chose its Default installation. It is community-maintained, not an official AdGuard or Proxmox installer. AdGuard Home also documents other installation methods in its [Getting Started guide](https://adguard-dns.io/kb/adguard-home/getting-started/).

1. Sign in to your Proxmox host and open its shell.
2. Visit the current [AdGuard Home script page](https://community-scripts.org/scripts/adguard?id=adguard) and use its current **Install** flow. The project can update its installation command, so I avoid keeping a potentially stale command here.
3. Review the available choices, including the container operating system and the default or advanced setup options.
4. Check the proposed CPU, memory, swap, and disk allocations against your host before continuing.
5. Complete the installation and wait for the container to be created.
6. Find the container's assigned address in the Proxmox interface or your router. I do not publish my own address here.
7. Open the initial AdGuard Home setup page in a browser and continue with the wizard.

> [!WARNING]
> A helper script runs on your Proxmox host and creates a guest. Read the current script and its prompts, and make sure you understand the choices before running it.

## First-time setup

On first start, AdGuard Home presents a browser-based setup wizard. The initial page is commonly available on port `3000`; use the address shown by your installation, not an address copied from another homelab.

For example only, a lab might open `http://192.0.2.10:3000`. `192.0.2.10` is a documentation-only example address and will not point to your container.

The wizard configures two different services: the web administration interface is where you manage AdGuard Home in a browser, while the DNS listener receives lookups from your devices (commonly on port `53`). The initial setup page on port `3000` is only the wizard; it is not necessarily the port you will use for the dashboard afterward. Keep these addresses and ports distinct when configuring devices or checking for conflicts.

1. Open the setup address shown by your installation.
2. Choose the web administration interface and port that fit your network and the services already using those ports.
3. Choose the interface and port on which DNS should listen. Select an interface reachable by the devices you want to serve; avoid exposing it on interfaces you do not intend to use.
4. Create an administrator account with a strong, unique password.
5. Review and complete the wizard, then sign in to the dashboard.

The interface names, ports, and available options depend on your host and network. Check for port conflicts and firewall rules before changing them. The screenshots in this guide are from my environment; their browser bars and sensitive details have been removed or redacted.

![AdGuard Home dashboard with client and DNS-history details redacted](adguarddashboard.PNG)

*My dashboard overview. Client identities, queried domains, and upstream statistics are redacted for privacy.*

## Configuration notes

The settings below describe what I explored and explain options you can adapt. They are not a claim that every optional feature is enabled in my current installation.

### General settings

Open **Settings → General settings** to review overall filtering preferences. Depending on your AdGuard Home version, this area includes options such as Safe Search, supported search services, and other protection or filtering preferences.

Safe Search is optional. When enabled, AdGuard Home can apply the supported search provider's Safe Search behavior to compatible requests. Select from the supported search engines and services shown in your interface; this is not a setting that applies identical protection to every browser. Other filtering preferences may include Safe Browsing or parental controls, depending on your version. Support and enforcement differ by provider, browser, application, and version.

I recommend reading each setting's description and exploring the page before changing options. Make one change at a time so it is easier to understand its effect.

### DNS settings and upstream resolvers

An upstream DNS resolver is the service AdGuard Home asks to resolve requests that pass its filters. You can choose a resolver based on your privacy expectations, reliability, features, location, and observed performance. A provider you do not trust may learn which domains your network looks up.

I configured upstream DNS servers in **Settings → DNS settings**. My original screenshot shows that list; I have not copied its values into this guide as a recommended configuration. Pick providers that suit your own needs, and avoid mixing resolvers without understanding where your queries will go.

![My AdGuard Home upstream DNS settings](adguard_dnsupstream.PNG)

*My saved upstream list and request strategy. The resolver entries are shown as they appeared in my screenshot; they are examples of my setup, not a recommendation.*

Depending on the AdGuard Home version, the upstream request strategies include:

| Strategy | What it does | Trade-off |
|---|---|---|
| Load-balancing | Sends a request to one upstream at a time and uses observed failures and response times to choose servers. | Queries are not sent to every upstream for each request, but the selected resolver still receives the query. |
| Parallel requests | Sends a request to all configured upstreams at once. | May return an answer sooner if one resolver is slow, but increases traffic and shares each query with every configured upstream. It does not guarantee faster browsing. |
| Fastest IP address | Waits for resolver answers and compares the connection speed to returned IP addresses. | Adds extra work and may not improve the experience for every site or network. |

Use the explanation shown in your installed version if the available choices differ. The mode is a trade-off, not a universal speed setting.

My original walkthrough chose **Null IP** as its blocking mode. Null IP returns a non-routable zero address for a blocked lookup. Other modes can return a DNS error such as `NXDOMAIN` or `REFUSED`, depending on the options available in your version. Clients may react differently to these responses, so Null IP is a personal choice rather than a blanket recommendation. Test the behavior with your own devices.

> [!NOTE]
> Change advanced DNS settings only after checking what each option does. If you have problems, return to a known configuration and change one setting at a time.

### Encryption settings

AdGuard Home can serve encrypted DNS protocols, but enabling an option does not automatically make your server reachable from anywhere.

- **HTTPS** protects the web administration connection when configured with TLS. This is separate from DNS requests.
- **DNS-over-HTTPS (DoH)** carries DNS queries over HTTPS.
- **DNS-over-TLS (DoT)** carries DNS queries over a TLS connection.

For clients to use an encrypted DNS service, they need a reachable endpoint and matching client configuration. A public deployment may require a domain name, valid TLS certificates, correct DNS and network routing, an accessible service endpoint, firewall and router rules, and appropriate access controls. Exposing a DNS resolver to the public internet without those safeguards can create security and abuse risks.

I did not document a public endpoint, domain, or certificate setup for my homelab. See the [AdGuard Home DNS encryption guide](https://adguard-dns.io/kb/adguard-home/encryption/) before planning one.

### Client settings

A client is a device or source of DNS requests that AdGuard Home can identify. Depending on your network and version, identification can use an address, a client ID, or information learned from the network. You can give a client a name and tags to make it easier to organize.

Client-specific settings can override global choices. These may include filtering settings, blocked services, pausing service blocking, and a client-specific upstream DNS resolver. For example, you could give a household tablet one filtering policy and a work computer another. This is useful when devices need different DNS behavior.

![AdGuard Home client settings with device records redacted](adguard_clientsettings.PNG)

*Client settings page. Device names, addresses, and runtime client records are redacted.*

### DNS blocklists and filters

A DNS blocklist is a set of domain-matching rules that AdGuard Home checks when handling DNS requests. You can enable built-in lists or subscribe to custom filter lists. Start with a small, reliable set—adding many overlapping lists can make it harder to diagnose a block and does not guarantee better results.

I started simply and selected lists from the options available in AdGuard Home. The screenshot shows the lists I had configured at the time; it is a visual reference, not a list I recommend copying.

![My DNS blocklists in AdGuard Home](adguard_dnsblocklists.PNG)

*My filter subscriptions as shown in the original screenshot. Review list contents and update activity before enabling any list.*

Filters can occasionally block a legitimate service. When something stops working, check the query log to identify the matching rule, confirm the domain is needed, and add a narrow allowlist exception if appropriate. Review and remove exceptions you no longer need.

## Connecting your devices

Open AdGuard Home's **Setup Guide** for device-specific instructions. The available steps vary by operating system and version. You can also refer to the [official device configuration guide](https://adguard-dns.io/kb/adguard-home/getting-started/#configure-devices).

![AdGuard Home Setup Guide showing the device and router configuration section](adguard_setupguide.PNG)

*The server-address list and first router instruction are omitted from this screenshot to avoid publishing LAN addresses.*

### Configure individual devices

Use the Setup Guide to configure each supported device manually. Follow the instructions for that operating system and connection type. Some mobile platforms only allow custom DNS on Wi-Fi, and the exact controls change between releases.

### Configure DNS through your router

If your router allows custom DNS settings, you can often advertise AdGuard Home as the DNS server through the router's DHCP or LAN settings. This can cover multiple devices without configuring each one separately. The location and behavior of these settings depend on your router model; consult its documentation and test the result.

> [!WARNING]
> Some devices, browsers, VPNs, and applications use their own DNS settings or encrypted DNS services. They may bypass the DNS server advertised by your router. Check query logs and test devices instead of assuming every device is using AdGuard Home.

## Troubleshooting

For a problem device, start with this sequence:

1. Check that the device is using the intended DNS server.
2. Look for its request in AdGuard Home's query log.
3. Check filtering rules and enabled blocklists.
4. Check that the configured upstream resolver can be reached and is responding.
5. Review the settings for the identified client.
6. Recheck the device or router DNS configuration.

| Symptom | A practical place to start |
|---|---|
| A device is not using AdGuard Home | Verify its DNS setting, VPN, private-DNS mode, and browser or application DNS options. Confirm a test request appears in the query log. |
| DNS requests fail | Confirm AdGuard Home is running and listening on a reachable interface and port. Check its query log, upstream settings, and network access to those resolvers. |
| A website stops loading after filtering | Find the affected request in the query log and check which rule or list matched. Test a narrow allowlist exception rather than disabling protection broadly. |
| A legitimate service is blocked | Verify the domain and reason in the query log, then add a specific exception only if you trust the service. |
| A client is identified incorrectly | Review persistent and runtime client records, the request source address, and how your router handles DNS traffic. Check client-specific rules as well. |
| Upstream resolution is unreliable | Review upstream protocol and spelling, resolver status, and network/firewall access. Test a resolver you trust and compare results before changing the full list. |
| Router DNS changes do not affect every device | Confirm the router's DHCP/DNS settings were saved and devices renewed their network configuration. Check for per-device DNS, VPN, or encrypted-DNS overrides. |

## Security and privacy

The recommendations in this section are general advice, not a claim that I have implemented each item in my own network:

- Use a strong, unique administrator password and keep AdGuard Home updated.
- Keep the administration interface reachable only by the people and networks that need it.
- Do not expose DNS ports or the administration interface publicly unless you understand the risks and have appropriate access controls.
- Keep a backup of important configuration so you can recover after a change or failure.
- Review client access and filtering policies periodically.
- Treat query logs and dashboard screenshots as private: they can reveal devices and browsing activity.

This repository is public. Do not copy private LAN addresses, internal hostnames, Tailscale addresses, client identifiers, query history, credentials, or private administration URLs into issues, screenshots, examples, or documentation. Use documentation-only addresses such as `192.0.2.10` when an example is needed.

## Where AdGuard Home fits in my homelab

My physical host is a Lenovo ThinkPad T480 running Proxmox VE. AdGuard Home runs in guest 100, independently of the Docker applications in a separate Debian 13 LXC. I use Tailscale for secure remote access; this guide does not describe a public AdGuard Home endpoint.

- [Homelab Journey](https://github.com/eddycak37/Homelab-Journey) — an overview of my homelab and how it has evolved.
- [Proxmox VE](https://github.com/eddycak37/Proxmox-VE) — my Proxmox installation and configuration notes.
- [Docker Media Server](https://github.com/eddycak37/Docker-Media-Server) — Docker applications, media services, networking, and maintenance.
- [Tailscale](https://github.com/eddycak37/Tailscale) — my remote-access documentation.

## Official resources

- [AdGuard Home](https://adguard.com/en/adguard-home/overview.html)
- [AdGuard Home Knowledge Base](https://adguard-dns.io/kb/adguard-home/overview/)
- [AdGuard Home Getting Started guide](https://adguard-dns.io/kb/adguard-home/getting-started/)
- [AdGuard Home on GitHub](https://github.com/AdguardTeam/AdGuardHome)
- [AdGuard Home DNS encryption guide](https://adguard-dns.io/kb/adguard-home/encryption/)
- [Proxmox VE](https://www.proxmox.com/en/products/proxmox-virtual-environment/overview)
- [Proxmox VE Community Scripts](https://community-scripts.github.io/ProxmoxVE/)
- [AdGuard Home Community Script](https://community-scripts.org/scripts/adguard?id=adguard)

## Conclusion

AdGuard Home became one of the first important services in my homelab. Setting it up gave me a practical way to learn about DNS, filtering, network configuration, and self-hosted infrastructure. Experiment carefully, read the current documentation, and make changes with your own network in mind.
