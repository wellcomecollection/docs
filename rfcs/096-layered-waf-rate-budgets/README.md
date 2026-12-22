# RFC 096: Layered rate budgets for the wellcomecollection.org WAF

## Purpose

This RFC proposes a four-layer design for the rate limiting rules in the wellcomecollection.org web ACL. The design replaces six of the nine existing rate rules and stays within the AWS WAF limits. All four regions use the same rules apart from an exception for the UK.

- The lists layer applies the allow and block lists and limits crawlers that identify themselves.
- The identity layer looks for signs of automation and limits requests by TLS fingerprint and network.
- The shared budgets limit total requests to work and concept pages from each region.
- The per-address layer limits requests from each IP address.

WAF checks every request for six distrust signals. Two are high signals.

- A browser User-Agent with no Accept-Language header (a fabricated User-Agent)
- A Chrome version below 100 on search pages

Four are low signals.

- A Chrome or Edge User-Agent with no `sec-ch-ua` client hint header
- A TLS fingerprint that does not match the browser named in the User-Agent
- An IP address on a hosting network
- An IP address on the AWS DDoS list

A high signal gives a request high distrust, and WAF blocks it with a 403 in every region. A low signal gives it low distrust and a stricter response when traffic exceeds a budget. We also plan to treat two low signals as high distrust once we have measured how many readers match them.

When traffic exceeds a budget, WAF issues a silent challenge, shows a CAPTCHA or refuses the request with a 429. The budgets give UK requests at most a silent challenge. The team needs to make two decisions, listed under [Open questions](#open-questions).

**Last modified:** 2026-12-22T14:30:00+00:00

**Status:** Draft for discussion.

**Related:**

- [platform-infrastructure#730](https://github.com/wellcomecollection/platform-infrastructure/issues/730) (private repository) contains the original plan to partition budgets by path and region.
- [`cache/modules/wc_org_cloudfront/waf.tf`](https://github.com/wellcomecollection/wellcomecollection.org/blob/cfcf1e5/cache/modules/wc_org_cloudfront/waf.tf) defines the production web ACL. This RFC describes it as of commit cfcf1e5.
- [wellcomecollection.org#13665](https://github.com/wellcomecollection/wellcomecollection.org/issues/13665) reviews the CAPTCHAs and challenges that readers see today.
- [Crawlers, floods and fleets](https://stacks.wellcomecollection.org/crawlers-floods-and-fleets-a-year-of-keeping-our-digital-collections-open-10af777199c4) is a Stacks post about the traffic that led to the current rules.

## Contents

The design sections explain the proposal. The engineering sections cover the implementation and assume you have read the design sections.

### Design sections

Read these to understand the architecture and approve this RFC in principle.

Reading time: ~12 minutes.

1.  [Purpose](#purpose)
2.  [Background](#background)
3.  [Goals and non-goals](#goals-and-non-goals)
4.  [Proposal](#proposal)
    - [Layers](#layers)
    - [Identity layer](#identity-layer)
    - [Shared budgets](#shared-budgets)
    - [Request grading](#request-grading)
    - [Rate rule allocation](#rate-rule-allocation)
5.  [Alternatives considered](#alternatives-considered)
6.  [Impact](#impact)
7.  [Open questions](#open-questions)
8.  [Next steps](#next-steps)

### Engineering sections

Read these to build and maintain the rules.

Reading time: ~12 minutes.

1.  [Terraform layout](#terraform-layout)
2.  [Label flow](#label-flow)
3.  [JA4 fingerprints](#ja4-fingerprints)
4.  [AWS WAF limits](#aws-waf-limits)
5.  [Stage tests](#stage-tests)
6.  [Maintenance](#maintenance)
7.  [Unconfirmed values](#unconfirmed-values)

The [glossary](#glossary) defines the technical terms.

## Background

Since July 2026 we have added a rule to the [production web ACL](https://github.com/wellcomecollection/wellcomecollection.org/blob/cfcf1e5/cache/modules/wc_org_cloudfront/waf.tf) for each traffic incident. The Stacks post [Crawlers, floods and fleets](https://stacks.wellcomecollection.org/crawlers-floods-and-fleets-a-year-of-keeping-our-digital-collections-open-10af777199c4) describes that traffic. Each rule was based on measurements and worked for its incident, but the combined effect of the rules is hard to predict. They also use nine of the ten rate-based rules that AWS allows in a web ACL ([AWS WAF quotas](https://docs.aws.amazon.com/waf/latest/developerguide/limits.html)). One rate rule is left, and the last few incidents have each needed one.

[platform-infrastructure#730](https://github.com/wellcomecollection/platform-infrastructure/issues/730) proposes splitting budgets by path and region and responding at set thresholds. This RFC extends that plan to use the TLS fingerprint, network and headers of each request.

| | Today | Proposed |
|---|---|---|
| Rate rules | Nine rules written for individual incidents | Nine rules, most generated from one policy table. One slot is kept free for incidents. |
| Regional protection | First visits from listed countries are always challenged ([wellcomecollection.org#13665](https://github.com/wellcomecollection/wellcomecollection.org/issues/13665)) | Requests are challenged only while work page traffic from their region is over a threshold |
| Evidence about the client | Each header check blocks requests independently | Six signals set a distrust level |
| Terraform | One file of 1,938 lines | A policy file and a file for each layer |

## Goals and non-goals

The design has to meet these goals.

- Every region uses the same rules apart from the UK exception.
- The shared budgets do not challenge readers while traffic in their region is normal.
- The identity and shared budgets give a UK reader at most a silent challenge.
- The rules fit the AWS limit of ten rate-based rules and leave one free.
- All of the policy settings are in one Terraform file.

These are out of scope.

- The web ACL for the IIIF distribution
- Fleets that keep every region, network and address under its limit. Caching is the way to handle these.
- The search fleet that has sent 17,000 to 24,000 search requests an hour since 8 December 2026, at about one request per address. Search keeps its challenge and Bot Control, and a signature rule for this fleet is separate work.
- Ways for bulk users to identify themselves, such as API keys, [Web Bot Auth](https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/) and [CC Signals](https://creativecommons.org/cc-signals/)

## Proposal

We propose to group the rules into four layers, give each request a trust level, and give each region a budget for work pages with two thresholds.

### Layers

Each layer is a group of rules with its own Terraform file and range of priorities.

| Layer | Why? | Terraform file |
|---|---|---|
| 1 Lists and named bots | Is this client on an allow or block list, or a crawler that identifies itself? | `waf_layer_1_lists.tf` |
| 2 Identity | Does this client look automated, and how many requests share its TLS fingerprint and network? | `waf_layer_2_identity.tf` |
| 3 Shared budgets | How many requests for work and concept pages is this region sending? | `waf_layer_3_shared_budgets.tf` |
| 4 Per-address limits | How many requests is this IP address sending? | `waf_layer_4_per_address.tf` |

The figure shows how six kinds of traffic pass through the layers. A hole means that the layer does not stop that kind of traffic.

![Six kinds of traffic travel down through four numbered layers. A reader passes every layer. A named crawler is stopped by layer 1, a single-network harvester by layer 2, a many-network fleet on the work pages by layer 3, and a single heavy address by layer 4. A fleet spread thinly under every threshold reaches the origin.](layers.svg)

1.  A reader using a browser passes every layer and reaches the origin.
2.  **Lists and named bots** stops a crawler that identifies itself and exceeds its budget.
3.  **Identity** stops a harvester that sends most of its requests from one network.
4.  **Shared budgets** stops a fleet that requests work pages from many networks.
5.  **Per-address limits** stops a single IP address that sends a very large number of requests.
6.  A fleet that stays under every limit reaches the origin. Caching reduces the cost of serving it.

### Identity layer

The identity layer checks each request for six distrust signals. Each signal is either high or low. High distrust requests are blocked. Low distrust requests get a stricter rate budget. We can record a new signal and measure it before it affects any request.

#### Distrust signals

| Signal | Level | Why? | Source | Status |
|---|---|---|---|---|
| Fabricated User-Agent (a browser User-Agent with no Accept-Language) | High | Every mainstream browser sends Accept-Language by default. HTTP libraries do not. | The existing `works-fabricated-ua-block` rule ([waf.tf](https://github.com/wellcomecollection/wellcomecollection.org/blob/cfcf1e5/cache/modules/wc_org_cloudfront/waf.tf)). It covers work, image and concept pages. | in use |
| Chrome version below 100 | High | Chrome updates itself, so readers very rarely use versions this old. | The existing `search-legacy-ua-block` rule ([waf.tf](https://github.com/wellcomecollection/wellcomecollection.org/blob/cfcf1e5/cache/modules/wc_org_cloudfront/waf.tf)). It covers search pages. | in use |
| Chrome or Edge User-Agent with no `sec-ch-ua` | Low | Chromium browsers send this client hint by default over HTTPS. Scripts that copy a Chrome User-Agent often leave it out. | A header check | needs measurement |
| JA4 prefix that does not match a browser User-Agent | Low | The TLS handshake comes from the client's network library. Changing the User-Agent header does not change it. | A match on the start of the fingerprint (see [JA4 fingerprints](#ja4-fingerprints)) | needs testing |
| Hosting network | Low | Readers usually browse from home, mobile and office networks. Requests from a data centre are more likely to be automated. | The hosting provider list in the AWS Anonymous IP group. That list omits AWS's own networks, so we need an extra network match for them ([IP reputation rule groups](https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups-ip-rep.html)). | documented |
| Address on the AWS DDoS list | Low | AWS has identified the address as a source of DDoS activity. The AWS rule only counts these requests by default. | A label that the IP reputation group already adds ([IP reputation rule groups](https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups-ip-rep.html)) | documented |

A genuine reader can match a low signal. Privacy extensions and corporate proxies both change what a browser sends.

Honest bots often include a browser name in their User-Agent. The fabricated User-Agent rule already ignores any User-Agent that contains a contact URL (`+http`) or `compatible;`. The client hint and JA4 signals will do the same. Without this exemption, a crawler such as Bingbot could match two low signals.

#### Pairs of low signals

Two low signals together are stronger evidence than one, so we plan to treat a pair as high distrust. Some readers could still match a pair. For example, a corporate web gateway may send traffic from a hosting network and replace the browser's TLS fingerprint. WAF will label pairs at first and treat them as low distrust. We will start blocking them when the data shows that readers rarely match.

#### Trust levels

| Level | Condition | Identity layer response |
|---|---|---|
| Trusted | Allowed by a rule in the lists layer | None. The request skips all later rules. |
| Ordinary | No distrust signals | Standard budget. Each pair of fingerprint and network has its own limit. |
| Low distrust | One low signal, or a pair that we are still measuring | Low distrust budget. Each network has one lower limit. |
| High distrust | One high signal, or a pair of low signals once we block pairs | Blocked with a 403 in every region |

A request over an identity budget is challenged in the UK and refused with a 429 elsewhere. The standard limit must be higher than the per-address limit. If it were lower, the identity layer would stop a single busy address before the per-address layer could count it.

Challenge tokens and verified-bot labels do not affect the trust level. AWS WAF adds these labels only to requests that Bot Control inspects ([token labels](https://docs.aws.amazon.com/waf/latest/developerguide/waf-tokens-labeling.html)). In production, Bot Control inspects only `/search`. It will also run after the identity layer.

### Shared budgets

Each region has one counter for its work pages and one for its concept pages. The work counter covers `/works/<id>`, `/works/<id>/items` and `/works/<id>/images`, so a crawler that requests a work and then its items adds to the same counter. Concept pages (`/concepts/<id>`) have their own path class because the crawler waves that `concepts-budget` handles today send about one request per address from countries with no regional rule, so only a shared budget sees them. A path class needs no extra rate rule. At first both path classes use their region's thresholds. If concept pages have different normal peaks, they get their own sizes. Each counter has a lower and an upper threshold. Regions with similar traffic belong to the same size class and use the same thresholds.

| Region | Size class | Strongest response to an ordinary request |
|---|---|---|
| UK | large | challenge |
| EMEA | large | 429 |
| Americas | large | 429 |
| APAC | small | 429 |

These size classes are examples. We will set them from traffic measured in count mode. *(estimate, [to confirm](#unconfirmed-values))*

#### Response matrix

Three things determine the response to a request for a work page.

- The trust level of the request
- Whether the region is under both thresholds, over the lower one, or over the upper one
- Whether the request comes from the UK

**EMEA, Americas and APAC**

| Level | Under | Over lower | Over upper |
|---|---|---|---|
| Trusted | pass | pass | pass |
| Ordinary | pass | challenge | **429** |
| Low distrust | pass | CAPTCHA | **429** |

**UK**

| Level | Under | Over lower | Over upper |
|---|---|---|---|
| Trusted | pass | pass | pass |
| Ordinary | pass | challenge | challenge |
| Low distrust | pass | challenge | challenge |

The identity budget can still stop a request marked as a pass.

WAF blocks high distrust requests before they reach the shared budgets. Trusted requests do not count towards the budgets, so an allowed crawler cannot cause readers to be challenged. Items pages keep their existing challenge while we tune the budgets.

### Request grading

WAF works out the trust level from the request itself. The budget state depends on recent traffic and is the same for every request that shares a counter. High distrust requests are blocked whatever the budget state. For other requests, the response rules combine the two.

```mermaid
flowchart TD
    R["<b>Request</b><br/>its headers, TLS fingerprint, network and country"]
    S["<b>Signals</b><br/>the high and low distrust signals that match"]
    T["<b>Trust level</b><br/>trusted, ordinary, low distrust or high distrust"]
    C["<b>Counters</b><br/>recent requests from the same<br/>fingerprint and network, and from<br/>the same region to work pages"]
    B["<b>Budget state</b><br/>under, over the lower threshold,<br/>or over the upper threshold"]
    O(["<b>Outcome</b><br/>pass, challenge, CAPTCHA or 429,<br/>depending on the trust level, budget state and region.<br/>High distrust is always a 403."])
    R -->|from the request alone| S
    R -->|from recent traffic| C
    S --> T
    C --> B
    T --> O
    B --> O
```

#### Worked examples

| Request | Signals | Trust level | Budget state | Outcome |
|---|---|---|---|---|
| A reader in Leeds using current Chrome opens a work page. The UK is over its lower threshold. | no signals | ordinary | UK, over lower | **silent challenge** |
| A script on a French home network claims to be Chrome but sends no client hints. EMEA is over its lower threshold. | 1 low signal | low distrust | EMEA, over lower | **CAPTCHA** |
| The same script runs on a hosting network. We have started blocking pairs of low signals. | 2 low signals | high distrust | any | **403** |
| A script in the UK claims to be Chrome but sends no Accept-Language. The UK is under its thresholds. | 1 high signal | high distrust | any | **403** |
| A reader in Paris opens a work page. EMEA is under its thresholds, but the reader's fingerprint and network are over the standard identity budget. | no signals | ordinary | identity budget over | **429** |
| Googlebot requests work pages. Its region is over the upper threshold. | allow list | trusted | not counted | **pass** |

### Rate rule allocation

AWS WAF allows ten rate-based rules in a web ACL and lists this as a fixed quota ([AWS WAF quotas](https://docs.aws.amazon.com/waf/latest/developerguide/limits.html)). The design uses nine.

<details>
<summary>Allocation of the ten rate rules</summary>

1.  Per-address limit, all paths (kept)
2.  Per-address limit, expensive paths (kept)
3.  Shared budget for declared bots (kept)
4.  Standard identity budget, per fingerprint and network
5.  Low distrust identity budget, per network
6.  Shared budget for large regions, lower threshold
7.  Shared budget for large regions, upper threshold
8.  Shared budget for small regions, lower threshold
9.  Shared budget for small regions, upper threshold
10. Free for incidents

</details>

A single rate rule can cover every region in a size class because WAF counts each combination of region and path class separately ([rate-based rule aggregation](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based-aggregation-options.html)). We can add a region or path class without using another rate rule. The design replaces six rules: `concepts-budget`, `bot-fleet-rate-limit`, `apac-works-budget` and the three `geo-rate-limit` rules.

## Alternatives considered

- A separate web ACL for each region is not possible because a CloudFront distribution can have only one ([web ACL association](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-associating-aws-resource.html)).
- Each rule group can contain four rate rules. The AWS documentation does not say whether these count towards the limit of ten ([AWS WAF quotas](https://docs.aws.amazon.com/waf/latest/developerguide/limits.html)). We decided not to depend on rule groups for this reason.
- A rate rule for each region and threshold would be simpler to read. It would need eight rules for the four regions. With the three rate rules we are keeping, that already exceeds the limit of ten.
- The [OWASP Core Rule Set](https://coreruleset.org/docs/concepts/anomaly_scoring), [Anubis](https://anubis.techaro.lol/blog/release/v1.20.0) and [Cloudflare Bot Management](https://developers.cloudflare.com/bots/concepts/bot-score/) give each request a numeric score and act on score thresholds. AWS WAF cannot add numbers, but it can attach labels. We use labels for low and high distrust, then act on them in later rules. AWS recommends the same pattern of labelling first and [acting on labels later](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rate-based-example-limit-labels.html).
- We considered trusting requests that hold a challenge token. WAF labels tokens only on requests that Bot Control inspects ([token labels](https://docs.aws.amazon.com/waf/latest/developerguide/waf-tokens-labeling.html)). In production that is limited to `/search`.
- We considered keeping the challenge on first visits from listed countries ([wellcomecollection.org#13665](https://github.com/wellcomecollection/wellcomecollection.org/issues/13665)). It affects every new reader in those countries even when traffic is normal.
- We ruled out CAPTCHAs for UK requests because we do not want UK readers to have to solve one.

## Impact

- The shared budgets have no effect on readers while traffic from their region is under the lower threshold. Above it, most readers pass one silent challenge and receive a token for later requests.
- When a region outside the UK is over its upper threshold, WAF refuses all but trusted requests for work pages from that region. This includes genuine readers. Other pages are unaffected. The first open question covers this trade-off.
- The two high signals already block requests on the same pages today. Blocking pairs of low signals will be new and will apply even when traffic is normal.
- A silent challenge reloads the page, so GA4 reports the landing as Direct rather than from its search engine or referring site. Removing the challenge on first visits from listed countries stops this while traffic is normal. It still happens to readers who land while their region is over its lower threshold.
- One rate rule is available for the next incident.
- The design adds about 330 WCU to the 1,500 to 1,900 that the web ACL uses today. The limit is 5,000. *(estimate, [to confirm](#unconfirmed-values))*
- The team will need to maintain the signals and thresholds. [Maintenance](#maintenance) describes two alarms and a monthly review.
- The 1,938-line Terraform file is split into a policy file and a file for each layer. Every rule gets a new priority number.

## Open questions

We need the team to decide the following.

1.  Should WAF refuse ordinary requests when a region outside the UK is over its upper threshold? The proposal refuses them with a 429, so genuine readers lose access to work pages for as long as the traffic lasts. A CAPTCHA would let readers through, along with any fleet that can solve CAPTCHAs.
2.  Should Bot Control inspect more than `/search`? Extending it would let the shared budgets exempt verified bots on work pages. Bingbot, for example, may be on a hosting network and get low distrust. We have not estimated the cost.

## Next steps

1.  Split the Terraform file by layer without changing behaviour. Check that `terraform plan` shows only priority changes.
2.  Add labels for regions, paths, low signals and pairs of low signals. These do not affect any request. Measure how often readers match each signal and pair.
3.  Add the shared budgets in count mode. Set the size classes and thresholds from a week of data.
4.  Enforce the shared budgets. Remove the challenges on first visits from listed countries, the three `geo-rate-limit` rules, `concepts-budget` and `apac-works-budget`.
5.  Add the identity budgets in count mode and then enforce them. Remove `bot-fleet-rate-limit`.
6.  Start blocking pairs of low signals if the measurements show that readers rarely match them.

The limit of ten rate rules affects steps 3 to 5. Each new rate rule has to replace an old one in the same change, unless we first compare them on the stage distribution.

---

*These sections are for engineers who will build and maintain the rules. Long code samples and tables are collapsed.*

## Terraform layout

The web ACL remains a single Terraform resource because its rules must be declared inside it. One file holds the policy settings. The layer files build rules from those settings. Each file has its own range of priorities, so you can find a rule's file from its priority number.

The identity layer runs before the page checks. AWS charges for Bot Control and for each challenge, so blocking high distrust requests first avoids that cost. The current header blocks also run before both.

`waf_policy.tf` holds the settings for regions, path classes, thresholds, distrust signals and the shared budget mode. Most changes will touch only this file.

| Priorities | File | Layer | Contents | Rate rules |
|---|---|---|---|---|
| 0 to 99 | `waf_layer_1_lists.tf` | 1 | Allow and block lists, the host check, robots.txt, User-Agent lists and the budget for declared bots. These rules are unchanged. | 1 |
| 100 to 199 | `waf_classify.tf` | | Rules that label each request with its region and label work pages. They do not affect the outcome. | 0 |
| 200 to 299 | `waf_layer_2_identity.tf` | 2 | Distrust signals, the high distrust block and the two identity budgets. | 2 |
| 300 to 399 | `waf_page_checks.tf` | | The search and items challenges, Bot Control, and the existing block on search requests with no Accept-Language. These rules are unchanged. | 0 |
| 400 to 499 | `waf_layer_3_shared_budgets.tf` | 3 | Four rate rules generated from the policy settings, and the response rules for each trust level and region. | 4 |
| 500 to 599 | `waf_layer_4_per_address.tf` | 4 | The two existing per-address limits. | 2 |
| 600 to 699 | `waf_managed.tf` | | AWS managed rule groups and their exemptions. | 0 |

`waf_incidents.tf` contains temporary rules for incidents and is normally empty. `waf.tf` contains the web ACL. It uses a `dynamic "rule"` block for each type of rule (labelling, rate and response).

<details>
<summary>Example <code>waf_policy.tf</code> (34 lines)</summary>

```hcl
# waf_policy.tf (example values)
locals {
  regions = {
    uk       = { size = "large", strongest_response = "challenge" }
    emea     = { size = "large", strongest_response = "refuse" }
    americas = { size = "large", strongest_response = "refuse" }
    apac     = { size = "small", strongest_response = "refuse" }
  }

  path_classes = {
    works    = "^/works/[^/]+(/(items|images))?$"
    concepts = "^/concepts/[^/]+$"
  }

  # Requests a minute for one region's work pages
  sizes = {
    large = { lower = 1200, upper = 2400 }
    small = { lower = 150, upper = 300 }
  }

  # observe: adds a label only. active: sets the distrust level.
  distrust_signals = {
    fabricated_browser_ua            = { level = "high", mode = "active" }
    legacy_chrome_ua                 = { level = "high", mode = "active" }
    hosting_network                  = { level = "low", mode = "active" }
    aws_ddos_list                    = { level = "low", mode = "active" }
    chromium_ua_without_client_hints = { level = "low", mode = "observe" }
    ja4_prefix_mismatch              = { level = "low", mode = "observe" }
  }

  # observe: adds a label only. active: two low signals become high distrust.
  low_signal_pairs = "observe"

  shared_budget_mode = "count" # off, count or enforce
}
```

</details>

## Label flow

The layers use labels to share information. A label is a string that WAF attaches to a request during evaluation. WAF runs rules in priority order, and each rule can read the labels added by earlier rules. Evaluation stops at the first matching rule with a terminating action. See the AWS documentation on [web request labeling](https://docs.aws.amazon.com/waf/latest/developerguide/waf-labels.html) and [label naming](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-label-requirements.html).

### Label operations

A rule adds the labels in its `rule_label` blocks to every request it matches. With a count action, WAF then continues to the next rule.

<details>
<summary>Rule that adds the UK region and size labels (28 lines)</summary>

```hcl
rule {
  name     = "region-uk"
  priority = 110

  action {
    count {}
  }

  statement {
    geo_match_statement {
      country_codes = ["GB"]
    }
  }

  rule_label {
    name = "region:uk"
  }

  rule_label {
    name = "size:large"
  }

  visibility_config {
    cloudwatch_metrics_enabled = true
    metric_name                = "region-uk"
    sampled_requests_enabled   = true
  }
}
```

</details>

A later rule can match on a label, either alone or with other conditions.

```hcl
statement {
  label_match_statement {
    scope = "LABEL"
    key   = "region:uk"
  }
}
```

A rate rule can use a label namespace as a counting key. WAF then keeps a separate counter for each label in that namespace ([rate-based rule aggregation](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based-aggregation-options.html)). These two keys create a counter for each combination of region and path class.

```hcl
custom_key {
  label_namespace {
    namespace = "region:"
  }
}

custom_key {
  label_namespace {
    namespace = "path:"
  }
}
```

### Labels by priority band

<details>
<summary>Labels read and added by each group of rules</summary>

| Band | Rules | Labels read | Labels added |
|---|---|---|---|
| 100s | Classification | None | `region:*`, `size:*`, and `path:works` or `path:concepts` on work and concept pages |
| 200s | Signals | `distrust:low` | `signal:*` for each match. `distrust:high` for a high signal, `distrust:low` for the first low signal and `distrust:pair` for a second |
| 200s | Pairs, when active | `distrust:pair` | `distrust:high` |
| 200s | High distrust block | `distrust:high` | None. This rule blocks |
| 200s | Identity budgets | `distrust:low` | `id:over_standard` or `id:over_low` on requests over the limit |
| 200s | Identity responses | `id:over_*`, `region:uk` | None. These rules challenge or refuse |
| 400s | Shared budgets | `size:*`, with `region:*` and `path:*` as keys | `over:lower` or `over:upper` on requests over the limit |
| 400s | Shared responses | `over:*`, `distrust:low`, `region:uk` | None. These rules challenge, show a CAPTCHA or refuse |

</details>

Each high signal has a rule that adds `distrust:high`. Each low signal has two rules because WAF cannot add numbers. The first adds `distrust:pair` if `distrust:low` is already present. The second adds `distrust:low` if it is not. The order matters. If the second rule ran first, a single low signal would count as a pair.

The rate rules use a count action, so they add labels without affecting the request. The response rules match those labels and apply the outcomes in the response matrix. Rules for regions outside the UK also check that `region:uk` is absent. Over the upper threshold, ordinary and low distrust requests share a rule because their responses are the same.

<details>
<summary>Response rule for requests outside the UK, over the upper threshold (40 lines)</summary>

```hcl
rule {
  name     = "respond-upper"
  priority = 465

  action {
    block {
      custom_response {
        response_code = 429
      }
    }
  }

  statement {
    and_statement {
      statement {
        label_match_statement {
          scope = "LABEL"
          key   = "over:upper"
        }
      }

      statement {
        not_statement {
          statement {
            label_match_statement {
              scope = "LABEL"
              key   = "region:uk"
            }
          }
        }
      }
    }
  }

  visibility_config {
    cloudwatch_metrics_enabled = true
    metric_name                = "respond-upper"
    sampled_requests_enabled   = true
  }
}
```

</details>

### Example request

This example follows a request from a script on a French home network. The script claims to be Chrome but sends no client hints. Work page traffic from EMEA is over the lower threshold. The diagram shows the labels that each group of rules adds.

```mermaid
flowchart TD
    N0["<b>100s Classification</b><br/>The request comes from France and is for a work page.<br/>adds region:emea, size:large, path:works"]
    N1["<b>200s Signals</b><br/>The client hints signal matches. This is a low signal, and the request has no distrust label yet.<br/>adds signal:client_hints, distrust:low"]
    N2["<b>200s Identity budget</b><br/>The low distrust budget counts the request. The network is under its limit, so no label is added."]
    N3["<b>400s Shared budget</b><br/>shared-large-lower counts the request. EMEA is over the limit for work pages.<br/>adds over:lower"]
    N4["<b>400s Response</b><br/>respond-lower-low-distrust matches because the request has over:lower and distrust:low but not region:uk."]
    OUT(["<b>Outcome: CAPTCHA</b>"])
    N0 --> N1 --> N2 --> N3 --> N4 --> OUT
```

### Evaluation order

Four features of WAF evaluation affect the order of the rules.

- A rule can read only the labels added by rules with a lower priority number.
- Labels do not persist between requests. A client keeps only its challenge token.
- A request with a valid token passes a challenge or CAPTCHA rule and continues to later rules. General CAPTCHA and 429 rules that come after a UK challenge rule must therefore exclude the UK.
- A rate rule adds its label only to requests over the limit ([rate-based rule statements](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based.html)). It ignores requests that are missing any of its counting keys ([rate-based rule aggregation](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based-aggregation-options.html)). The shared budgets use this to count only work pages.

The Terraform samples parse with HashiCorp's HCL parser. Their block and argument names all exist in the [AWS provider's WAF schema at v6.34.0](https://github.com/hashicorp/terraform-provider-aws/blob/v6.34.0/internal/service/wafv2/schemas.go), the oldest version that the repository allows. We have not run `terraform validate` or a plan on them.

## JA4 fingerprints

A JA4 fingerprint has three parts ([JA4 technical details](https://github.com/FoxIO-LLC/ja4/blob/main/technical_details/JA4.md)). This example is a Chrome fingerprint from the current [`locals.tf`](https://github.com/wellcomecollection/wellcomecollection.org/blob/cfcf1e5/cache/modules/wc_org_cloudfront/locals.tf). Identity layer rules match only on the first part.

| Part | Use in the identity layer | What it holds |
|---|---|---|
| `t13d1517h2` | Matched by prefix | TLS over TCP, TLS 1.3 as the highest version offered, a server name, 15 cipher suites, 17 extensions, and `h2` as the first ALPN value. This part is readable. |
| `8daaf6152771` | Counted, not matched | The first 12 characters of a hash of the sorted cipher suites. |
| `dcad5a053991` | Counted, not matched | The first 12 characters of a hash of the sorted extensions and the signature algorithms. |

The identity layer uses the fingerprint in two ways.

- The standard budget uses the whole fingerprint as part of its counting key. No rule lists specific fingerprints.
- The JA4 prefix signal matches on the first part. For example, current Chrome offers TLS 1.3. A request that claims to be current Chrome with a fingerprint starting `t12` offers only TLS 1.2 and does not match its User-Agent.

The prefix describes the type of client and should stay the same across browser releases. Full fingerprints change about once a year as TLS libraries are updated ([JA4+ README](https://github.com/FoxIO-LLC/ja4)). Some proxies and antivirus products intercept TLS and replace the reader's fingerprint with their own. We will run this signal in observe mode first to see how many readers it affects.

## AWS WAF limits

The main constraint is the fixed limit of ten rate-based rules in a web ACL. We expect to use less than half of the 5,000 WCU capacity limit.

<details>
<summary>AWS WAF limits</summary>

| Limit | Value | Effect on the design |
|---|---|---|
| Rate-based rules per web ACL ([AWS WAF quotas](https://docs.aws.amazon.com/waf/latest/developerguide/limits.html)) | 10, fixed | This is the main constraint. The pricing page lists no charge for extra rules ([AWS WAF pricing](https://aws.amazon.com/waf/pricing/)). |
| Rate-based rules per rule group ([AWS WAF quotas](https://docs.aws.amazon.com/waf/latest/developerguide/limits.html)) | 4, fixed | AWS does not document whether these count towards the ten, so we do not use rule groups. |
| Web ACLs per resource ([web ACL association](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-associating-aws-resource.html)) | 1 | We cannot use a separate web ACL for each region. |
| Capacity per web ACL ([AWS WAF quotas](https://docs.aws.amazon.com/waf/latest/developerguide/limits.html), [AWS WAF pricing](https://aws.amazon.com/waf/pricing/)) | 5,000 WCU | Until 31 January 2027, AWS charges for use above 1,500 WCU in steps of 500. From 1 February 2027 the price includes 2,500 WCU. |
| Rate rule cost ([rate-based rule statements](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based.html)) | 2 + 30 per key | A rule with two keys costs about 62 WCU plus its scope-down statement. |
| Country codes per geo statement ([AWS WAF quotas](https://docs.aws.amazon.com/waf/latest/developerguide/limits.html)) | 50, fixed | A region with more than 50 countries needs several statements. We label the region once and reuse the label. |
| Label match ([match rule statements](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statements-match.html)) | 1 WCU | Matching on labels uses little capacity. |
| Label size ([label naming](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-label-requirements.html)) | 5 namespaces | AWS does not document a maximum number of labels on a request. |

</details>

The web ACL uses roughly 1,500 to 1,900 WCU today. The five managed rule groups account for 1,175 of that. The design adds about 330. *(estimate, [to confirm](#unconfirmed-values))*

## Stage tests

- Check that a rate rule with a count action labels the requests over its limit, as the developer guide says ([rate-based rule statements](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based.html)). If it does not, the responses need their own rate rules and the design needs more than nine.
- Check that a rule can match a label from the same web ACL by its short name, without the account and web ACL prefix ([label naming](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-label-requirements.html)).
- Check that every request has exactly one region label and at most one path label. An extra label in either namespace would start another counter ([rate-based rule aggregation](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based-aggregation-options.html)).
- Check that a string match on the JA4 fingerprint supports a starts-with constraint. Matching the ALPN value at the end of the first part would need a regex.
- Check that WAF accepts gaps between priority numbers and that Terraform renumbers existing rules in place.

## Maintenance

The identity layer will need the most maintenance because browsers and crawlers change. This section covers the likely causes of drift, the settings that limit their effect, and the alarms and monthly review that detect them.

### Causes of drift

<details>
<summary>Causes of drift and their symptoms</summary>

| Change | Effect | Symptom |
|---|---|---|
| A browser release changes a header | A signal starts matching genuine readers and lowers their trust level | The label count for that signal rises on the day of the release |
| Readership on one network grows | Readers on a large ISP exceed the standard identity limit | Identity challenges in the UK, or refusals for a fingerprint and network with many addresses |
| A fleet changes fingerprint or network | The identity layer still works. Any incident rule for the old fingerprint stops matching. | The match count for the incident rule falls to zero |
| An incident ends | Its temporary rule still uses the free rate rule | `terraform plan` shows a warning after the removal date |
| Traffic to work pages grows or shrinks | The thresholds for a region are too close to normal traffic, or too far above it | Normal peaks exceed the lower threshold, or waves never reach it |

</details>

### Signal modes

Each distrust signal has a level and a mode in `waf_policy.tf`. A signal in `observe` mode adds its own label but does not affect the trust level. We can read its match rate from the label metric. A signal in `active` mode sets the level. We will make a low signal active when two weeks of data show that it matches fewer than 1% of requests with a challenge token. *(estimate, [to confirm](#unconfirmed-values))* High signals and pairs block readers outright, so they need a much lower match rate. If an active signal starts to match readers, we will return it to observe mode the same day.

### Incident rules

The identity layer does not contain specific fingerprints, browser versions or IP addresses. A rule that needs one of these is an incident rule and belongs in `waf_incidents.tf`. Each incident rule has a removal date. A `check` block compares that date with the date of each Terraform plan. The sample below describes the current `bot-fleet-rate-limit` rule.

<details>
<summary>Incident rule entry with a removal date check (19 lines)</summary>

```hcl
# waf_incidents.tf
locals {
  incident_rules = {
    bot_fleet = {
      remove_by = "2027-03-01"
      reason    = "Headless Chrome fleet on HK, SG and CN proxies, matched again on its new JA4s on 2026-12-18"
    }
  }
}

check "incident_rules_not_overdue" {
  assert {
    condition = alltrue([
      for rule in local.incident_rules :
      timecmp(plantimestamp(), "${rule.remove_by}T00:00:00Z") < 0
    ])
    error_message = "An incident rule has passed its removal date. Remove it, or move its logic into a signal."
  }
}
```

</details>

On the removal date we delete the rule or extend it using new measurements. If the incident revealed a general property of automated clients, we can add that property as a signal in observe mode.

### Limit metadata

Each limit in the policy file records its measurement date and the saved query that produced it. Treat a limit without a date as a placeholder.

```hcl
sizes = {
  large = {
    lower    = 1200
    upper    = 2400
    measured = "2027-01-20"
    query    = "waf/works-requests-per-region-peak"
  }
}
```

### Alarms

- The first alarm fires when the high distrust block refuses more than 0.5% of UK requests over 15 minutes. The cause is either an incident or a signal that has started to match readers.
- The second alarm fires when the identity layer acts on more than 5% of all requests for an hour. The cause is either a large wave of automated traffic or a signal that has started to match readers.

Both percentages are initial values. *(estimate, [to confirm](#unconfirmed-values))*

### Monthly review

WAF logs cover every request that was counted, challenged or refused, and we keep them for 30 days. The monthly review uses the query below and the label metrics.

<details>
<summary>Logs Insights query for identity layer actions in the last 30 days (7 lines)</summary>

```
# Logs Insights: who the identity layer acted on in the last 30 days
fields ja4Fingerprint, httpRequest.country, terminatingRuleId
| filter terminatingRuleId like /^identity-/
| stats count() as acted_on, count_distinct(httpRequest.clientIp) as addresses
    by ja4Fingerprint, httpRequest.country, terminatingRuleId
| sort acted_on desc
| limit 25
```

</details>

<details>
<summary>Review findings and actions</summary>

| Finding | Action |
|---|---|
| A fingerprint and network often exceeds the standard limit from thousands of addresses | These are probably readers. Raise the limit and update its date. |
| A fingerprint and network often exceeds the standard limit from a few hundred addresses | None. The budget is working as intended. |
| A signal matches a larger share of requests than last month | Sample the matches. Return the signal to observe mode if they are readers. |
| More requests have low distrust and no signal was added | Check the signals for a change caused by a browser release. |
| An incident rule matched no requests | Remove it early. |
| A normal daily peak exceeded a threshold | Measure traffic for that size class again and update the thresholds. |

</details>

The `check` block parses, but we have not evaluated its functions in Terraform. We have not run the Logs Insights query.

## Unconfirmed values

These figures are estimates or examples. Replace each one with a measured value and remove the markers in the text that link here.

<details>
<summary>Unconfirmed values and how to measure them</summary>

| Value | Current figure | Method |
|---|---|---|
| Capacity the web ACL uses today | 1,500 to 1,900 WCU | The `Capacity` field from `aws wafv2 get-web-acl --scope CLOUDFRONT --region us-east-1` for the production web ACL |
| Capacity added by the new layers and freed by the replaced rules | +450 and -120 WCU | `aws wafv2 check-capacity --scope CLOUDFRONT --region us-east-1` for the generated rules and for the seven rules being removed |
| Whether the rate rule quota can be raised | 10, fixed | The `Adjustable` flag from `aws service-quotas list-service-quotas --service-code wafv2`. The February 2027 pricing lists unlimited rules in base protection ([AWS WAF pricing](https://aws.amazon.com/waf/pricing/)). |
| Size class of each region | APAC small, others large | Peak requests per minute to work pages from each region over at least a week, using the shared budgets in count mode |
| Lower and upper thresholds of each size class | 1,200 and 2,400, 150 and 300 | The same measurement. Set each threshold as a multiple of the normal peak. |
| Standard and low distrust identity limits | Not yet stated | Peak requests per minute for the busiest pairs of fingerprint and network, and for low distrust requests from each network, using the identity budgets in count mode |
| Share of genuine readers that each signal matches | Unknown | The label metric for each signal over two weeks in observe mode, limited to requests with a challenge token |
| Share of genuine readers that match each pair of low signals | Unknown | WAF logs for requests with `distrust:pair`, grouped by their `signal:` labels and limited to requests with a challenge token |
| Maximum match rate for an active low signal | Under 1% | A team decision after measuring the match rates |
| Maximum match rate for a high signal or a blocked pair | Not yet stated | A team decision after measuring the match rates |
| Alarm thresholds | 0.5% over 15 minutes, 5% over an hour | A month of both metrics during normal traffic |
| Number of networks that share a fleet's fingerprint | Unknown | The number of distinct networks for the fingerprints that the identity budgets label most often |

</details>

## Glossary

| Term | Meaning |
|---|---|
| Bot Control | An AWS managed rule group that recognises known bots and checks tokens. In production it inspects only `/search`. |
| CAPTCHA | A WAF action that asks the visitor to solve a puzzle before continuing. |
| Challenge | A WAF action that runs a check in the browser without involving the visitor. The client must run JavaScript to pass. |
| Count action | A WAF action that records a match, adds the rule's labels and lets the request continue. A budget in count mode measures traffic without limiting it. |
| Distrust signal | One of six checks for signs of automation. Each signal is high or low. WAF records signals in observe mode but uses only active signals to set the trust level. |
| JA4 | A fingerprint of a client's TLS handshake. It depends on the client's network library and not on its headers. |
| Label | A string that a rule attaches to a request for later rules to read. |
| Rate-based rule | A WAF rule that counts requests by key over a time window and matches when the count exceeds a limit. |
| Token | A cookie that WAF sets when a client passes a challenge or CAPTCHA. Later requests with the cookie pass those actions. |
| Trust level | One of trusted, ordinary, low distrust or high distrust. |
| WCU | Web ACL capacity unit. AWS uses it to measure the cost of evaluating rules. |
| Web ACL | The ordered list of WAF rules attached to a CloudFront distribution. |
