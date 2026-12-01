# Anti DDoS VPS: How Much Protection Comes Free, What an Attack Does to Your Bill, and Which Plan Fits Your Workload (With a Pre-Order Checklist)

Free DDoS protection on a VPS usually means the provider filters bandwidth floods up to a ceiling it doesn't publish, and leaves everything above that ceiling to you. The ceiling is the number that decides whether the plan is worth buying.

FranTech does not publish a plan grid with specs, prices and mitigation limits that could be confirmed line by line for this article, so nothing below quotes a FranTech figure. What this page does instead is give you the published numbers from providers that do state theirs, so you know what a straight answer looks like, and a short list of what to confirm on FranTech's order page before you pay.

> **Short version:** if you run a game server, a checkout page or a public API and you have already been hit, buy the cheapest plan that includes network-level filtering on from provisioning, then measure. 👉 [Check FranTech's current VPS plans and pricing](https://my.frantech.ca/aff.php?aff=7343)

## What "included DDoS protection" actually stops

One host that puts numbers on its tiers is Liquid Web. As listed on its site at the time of writing (the page carries a February 2025 date), the free tier covers "small targeted attacks" and Layer 4 volumetric traffic "up to 2 Gbps." Large targeted attacks moving up to 10 Gbps require the Advanced tier at $99 per month per server. Complex or sustained attacks, described as "complete protection," sit on the Premium tier at $499 per month per account.

That is a useful calibration point. A hosting company selling DDoS protection as a product line is telling you its free filter handles floods below roughly 2 Gbps. Anything above that is a paid upgrade, and the jump from free to $99 is not small.

OVHcloud takes the other common position: every VPS includes mitigation at no extra cost, described as always-on and unmetered, with traffic analysis, rate limiting and blackholing listed as the techniques. Unmetered here means you aren't billed extra for scrubbing. It does not mean attacks fail. OVHcloud's own FAQ says no solution can guarantee 100% mitigation in all cases, and that results depend on the scale of the attack, the capacity of the mitigation system and the vulnerabilities of the targeted application.

Blackholing deserves a second look, since it appears in the same paragraph as "unmetered." It drops traffic aimed at the target IP. Good traffic arriving at that IP goes with it. When a provider advertises unlimited filtering, ask which techniques sit behind the word.

## Published market figures, for reference

These are the numbers you can compare a plan against. Every price is as listed on the provider's own site at the time of writing, and some of those pages are old enough that they should be re-checked before you rely on them. Competitor prices move.

| Provider | What the published figure covers | Price as listed | Page date |
| --- | --- | --- | --- |
| Liquid Web | 1 vCPU / 4 GB RAM / 120 GB storage / 2 TB bandwidth, with Standard protection (Layer 4 volumetric, up to 2 Gbps) | $17/mo | Feb 2025 |
| Liquid Web | 3 vCPU / 2 GB RAM / 60 GB storage / 2 TB bandwidth, same Standard protection | $22/mo | Feb 2025 |
| Liquid Web | Advanced DDoS tier: large targeted attacks, up to 10 Gbps, per server | $99/mo | Feb 2025 |
| Liquid Web | Premium DDoS tier: complex or sustained attacks, per account | $499/mo | Feb 2025 |
| OVHcloud | VPS line with mitigation included on every plan; no plan prices shown on the page reviewed | Not published on that page | Undated |
| vShield | Anti-DDoS VPS and VDS, "from $12.99"; no per-plan specs listed | From $12.99 | Undated |
| Herza Cloud | Anti-DDoS VPS in Singapore, "from US$ 17.00"; no per-plan specs listed | From US$ 17.00 | Nov 2025 |

Read the first column of that last group carefully. A "from $12.99" and a "from $17.00" tell you where the range starts, not what you get for it. Liquid Web's $17 buys a defined 1 vCPU / 4 GB box; the other two publish a starting price without a configuration attached, so the two numbers can't be compared as if they were the same product.

## Port speed is a different number from filtering capacity

VPS listings mix up two measurements. vShield lists 1 Gbps on its plans, and Herza Cloud's FAQ says all plans come with a 1 Gbps port plus bandwidth allocated per plan. Both figures describe the network interface. Neither is a scrubbing capacity, and neither tells you how large a flood the filter will absorb before it stops helping.

The only mitigation thresholds in the sources reviewed here are Liquid Web's 2 Gbps and 10 Gbps tiers. If a provider advertises a 1 Gbps port and stays quiet about filter capacity, you know the pipe size and nothing about the defence. Ask directly, in writing, before you order.

## What an attack does to your invoice

Liquid Web's own write-up on VPS DDoS protection names the costs that rarely make it onto a product page: bandwidth overage charges, metered billing where you pay for traffic you never wanted, and account suspension. On the last point the wording is that some hosting providers "may also temporarily suspend your account if your VPS is causing strain on their network."

So a successful attack can cost you three ways at once. The service goes down, the traffic counts against your quota, and the provider may decide your box is a liability. Three questions to ask before paying:

1. Does inbound attack traffic count against the monthly bandwidth allowance?
2. What is the overage rate per GB or TB, and is it billed automatically or only with notice?
3. Does the acceptable-use policy allow the provider to suspend the account during an attack, and what happens to the data if it does?

Get the overage answer in writing. It is the difference between a $17 month and a bill several times that. 👉 [See FranTech's plan terms and order page](https://my.frantech.ca/aff.php?aff=7343)

## Which attacks network filtering doesn't stop

DDoS traffic arrives in three shapes, and a bandwidth filter only handles one of them well.

**Volumetric attacks** push raw traffic until the pipe fills. UDP floods fire packets at random ports and force the server to process each one; ICMP floods do the same with ping requests. These generate obvious spikes, which is why traffic filtering and rate limiting catch them.

**Protocol attacks** go after how the server handles connections rather than how much bandwidth it has. A SYN flood sends connection requests and never completes the TCP handshake, so the server keeps waiting and burns memory. Slowloris opens many connections and sends data extremely slowly, holding them open; Liquid Web's description calls it especially effective against Apache and Nginx. These attacks don't necessarily produce large traffic spikes, so a filter watching for volume may not register them at all. Firewall rules, rate limiting and connection timeouts do the work here.

**Application-layer attacks** target the service itself. HTTP floods bury a web server in requests; DNS query floods overwhelm the resolver so nobody can find your domain. Volume can stay low. Intrusion detection, a web application firewall and rate limiting are the relevant defences.

Network-level scrubbing solves the bandwidth problem. It does not fix your application, and it will not stop a slow HTTP flood that looks like ordinary traffic. Run a CDN or WAF in front of anything with a login form or a checkout, and set rate limits in the application itself. Liquid Web's own guidance is that no single layer is enough on its own.

## Managed or unmanaged changes who fixes things at 2 a.m.

Herza Cloud spells out the standard definition: an unmanaged VPS moves responsibility for managing the server from the provider to the customer. The provider supplies infrastructure and guarantees uptime; installation, configuration and maintenance belong to you.

Most cheap anti-DDoS VPS plans are unmanaged. The filter protects the network, and everything above the network layer is your problem, including patching, firewall rules and the application code that an HTTP flood is trying to break. If you want someone else to handle that, you're shopping in a different price bracket, and you should confirm which side of the line a plan sits on before ordering.

## Matching the plan to what you run

**Game servers.** Minecraft, FiveM and Rust servers get attacked because their IPs are public and grudges are cheap. What matters is mitigation that is active from provisioning with no configuration step, plus a provider willing to tune rules for your game's protocol. vShield's approach is worth copying as a question: it invites tickets for uncommon game protocols. Ask FranTech the same thing about yours.

**Online stores.** The checkout is the target, and a takedown during a sale event costs real revenue. Volumetric filtering helps, but an HTTP flood against the checkout needs a WAF and rate limiting in front. Budget for both, not just the VPS.

**Public APIs.** Internet-facing endpoints without an in-house proxy are the third common case. Filtering keeps the endpoint reachable; application-level rate limiting keeps one client from consuming everything.

**Which tier.** If you cannot name the largest attack you have actually seen, start with the included filter and watch the graphs. Upgrade when a real attack exceeds what the free tier handles. At Liquid Web's prices, that upgrade runs $99 per month per server against a $17 base plan, so it is a budget line, not a rounding error. Don't buy the top tier speculatively.

## What to confirm on the order page before you pay

The plan page is the only source that counts, and these are the items to read there:

- **Price and billing cycle.** Monthly or annual, and what the renewal charges after any introductory rate ends.
- **Mitigation scope.** Volumetric only, or application layer as well, and whether any Gbps ceiling is stated.
- **Bandwidth quota and overage rate.** Plus whether attack traffic counts against it.
- **Port speed versus filter capacity.** Two numbers, and providers often publish only the first.
- **Managed or unmanaged.** Who patches the OS and who writes firewall rules.
- **Refund window or trial.** FranTech's refund and trial terms were not confirmed for this article; check them before paying, and treat a short refund window as a deadline for your own testing.
- **OS options, root access and backups.** Whether backups are included or an add-on, and how restore works.

Two facts decide most of this. The filter's ceiling tells you what you're actually buying, and the bandwidth policy tells you what an attack costs after it's over. Everything else is configuration.

If you're replacing a host after an attack, get the new box running and tested while the old one still holds your data. 👉 [Start with FranTech's current plans here](https://my.frantech.ca/aff.php?aff=7343)
