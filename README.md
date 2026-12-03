# defensive-osint-digital-footprint-audit
Defensive OSINT/SOCMINT self-audit mapped to MITRE ATT&amp;CK (TA0043), covering handle enumeration, false-positive triage, reverse-image provenance, and mobile OPSEC hardening.

# Defensive OSINT & SOCMINT Self-Audit: Personal Digital Footprint Assessment

## 1. Executive Summary

**Open-Source Intelligence (OSINT)** is the structured collection and analysis of publicly available information—including websites, search indexes, and social platforms (Social Media Intelligence, or **SOCMINT**)—using passive, non-intrusive techniques. In defensive cybersecurity, analysts use OSINT proactively to map an organization's or individual's exposed attack surface before adversaries can exploit it for phishing, pretexting, or credential targeting.

This project documents a structured, defensive OSINT and SOCMINT self-assessment conducted strictly against my own digital footprint. Using passive reconnaissance workflows aligned with **MITRE ATT&CK (TA0043 – Reconnaissance)**, the audit evaluated cross-platform handle exposure, reverse-image provenance, public profile leakage, historical location metadata, and mobile operating system permissions.

Rather than relying on raw automated tool output, this investigation emphasizes **manual alert verification, false-positive triage, and least-privilege remediation**. Key outcomes include:

* **Verification over automation:** Across 652+ enumerated platforms, manual validation dismissed **4 false positives** caused by distinct technical failure modes (OCR token splitting, empty `HTTP 200` search pages, soft-404 responses, and `/404` redirects) while catching **1 automated false negative** through search-engine cross-verification.
* **Corroborated image provenance:** Testing a solo profile photo across two independent engines (TinEye and Google Lens) confirmed zero openly crawled exact duplicates while demonstrating how visual-similarity engines introduce compositional noise and background geolocation clues.
* **Actionable OPSEC remediation:** Auditing historical posts (2019–2026) and Android permission logs uncovered high-risk occupational/location correlation and active foreground GPS queries, both of which were mitigated through archiving, tag removal, and OS-level permission hardening.

### Skills Demonstrated
* **OSINT Fundamentals:** Applying passive, ethical reconnaissance principles and SOCMINT data-layer classification (Content, Metadata, Interactions).
* **Tool Discovery via OSINT Framework:** Navigating the OSINT Framework taxonomy (`Username`, `Social Networks`, `Images / Videos / Docs`) to select vetted reconnaissance tools while avoiding unverified lookalike sites.
* **Hands-On Reconnaissance & Triage:** Operating WhatsMyName Web, Instant Username Search, Google Search indexing, TinEye, and Google Lens—and manually validating outputs to separate false positives and false negatives from real exposure.
* **Social Platform Auditing (Instagram & X/Twitter):** Assessing cross-platform handle presence, unauthenticated vs. authenticated profile visibility, indexed public interactions, geolocation metadata, and mobile OS permissions.

---

## 2. Ethics, Scope & Operational Hygiene

To reflect lawful, ethical security practice, strict boundaries were enforced throughout the engagement:

* **Authorized self-audit only:** All enumeration, reverse-image queries, and profile reviews targeted exclusively my own handle, photos, and accounts.
* **Zero third-party profiling:** Recurring likes, comments, and group photos were analyzed solely to assess *my* exposure; no external friends, family members, or commenters were investigated, pivoted on, or identified.
* **Browser & evidence hygiene:** All passive queries were executed in an unauthenticated **Incognito** session to simulate an external adversary's view and avoid contaminating signed-in search histories. All published screenshots are redacted with opaque black bars, and raw personal/family photographs from historical post reviews are intentionally excluded from this repository.

---

## 3. Methodology & Tooling

The assessment followed a six-stage defensive workflow structured around the **OSINT Framework** and the three core SOCMINT data layers (**User-Posted Content**, **Metadata**, and **Interactions**):

| Phase | Objective | Primary Tools & Sources |
| :--- | :--- | :--- |
| **1. Discovery** | Map structured reconnaissance categories and select vetted tools | OSINT Framework |
| **2. Handle Enumeration** | Identify cross-platform username reuse and manually validate hits | WhatsMyName Web, Instant Username Search, Google Search |
| **3. Image Provenance** | Test exact-copy reuse vs. visual-similarity exposure | TinEye, Google Lens (`Exact matches` & `Visual matches`) |
| **4. Profile & Feed Audit** | Classify unauthenticated vs. authenticated exposure across SOCMINT layers | Instagram (Incognito & logged-in views) |
| **5. Geolocation & Metadata** | Map historical location pins, timestamps, and pattern-of-life cues | Historical feed audit (2019–2026), Instagram Map |
| **6. Mobile OS Hardening** | Audit app-level GPS access logs and enforce least privilege | Android App Permissions |

![OSINT Framework tool taxonomy](images/01-osint-framework.png)
*Figure 1: Navigating the OSINT Framework taxonomy to scope social network and username reconnaissance tools.*

Using the **OSINT Framework** (`osintframework.com`), I navigated the **Username**, **Social Networks**, and **Images / Videos / Docs** branches to identify reputable, browser-based tools suitable for passive, zero-install reconnaissance.

<img width="1133" height="807" alt="Screenshot 2026-11-28 120438" src="https://github.com/user-attachments/assets/c38b1fee-90e5-407f-b96f-5ae9b3f6df2e" />

---

## 4. Phase 1: Cross-Platform Handle Enumeration & Verification

### 4.1 Automated Scan & Cross-Tool Comparison

The primary handle (`[REDACTED_HANDLE]`) was first scanned with **WhatsMyName Web** across **652 sites**. The scan reported very low cross-platform reuse—flagging only **2 hits**, both on the **Internet Archive**—and notably missed an active Instagram account (**false negative**).

![WhatsMyName Web scan showing 652 processed sites and 2 Internet Archive alerts](images/02-whatsmyname-handle-scan.png)
*Figure 2: WhatsMyName Web completed 652/652 checks, flagging two Internet Archive queries while missing the active Instagram profile.*


<img width="3198" height="1344" alt="Gemini_Generated_Image_6w7vc86w7vc86w7v" src="https://github.com/user-attachments/assets/0d130e48-cf8b-4381-a207-5dc41d91e5f6" />


Cross-verifying the handle via **Google Search** immediately caught the missed Instagram account. Even though the account is set to **Private**, search indexing exposed two distinct data leaks:

1. **Public profile header metadata:** Display name, follower/following/post counts, and public bio attributes.
2. **Public interaction leakage:** Comments left on public Instagram Reels remained indexed and searchable by handle, revealing personal interests and timestamps to unauthenticated viewers.

![Google Search results indexing private Instagram profile header and public Reel comments](images/03-google-indexing-exposure.png)
*Figure 3: Search-engine cross-verification exposed the automated false negative and confirmed that comments on public Reels remain indexed even for private accounts.*


<img width="940" height="394" alt="image" src="https://github.com/user-attachments/assets/a7482bf8-0daa-4ee8-b509-35ac31c12831" />


Running the same handle through a second enumeration tool, **Instant Username Search**, corroborated the live Instagram account (`Taken`), showed `Invalid` statuses on platforms/domains that disallow underscores, confirmed `X (Twitter)` as `Available`, and flagged two additional platforms—**HackerNews** and **ArtStation**—as `Taken`.

![Instant Username Search top panel confirming Instagram Taken status](images/05-instant-username-top.png)
*Figure 4: Instant Username Search confirmed the active Instagram account, verified `X (Twitter)` as `Available`, and flagged domain/platform underscore constraints.*


<img width="2994" height="1408" alt="Gemini_Generated_Image_q1ls9eq1ls9eq1ls" src="https://github.com/user-attachments/assets/781c9ab7-13de-404e-809c-63439c68488c" />


![Instant Username Search bottom panel flagging HackerNews and ArtStation as Taken](images/06-instant-username-bottom.png)
*Figure 5: Lower panel showing `Taken` flags for HackerNews and ArtStation requiring manual triage.*


<img width="940" height="285" alt="image" src="https://github.com/user-attachments/assets/b37f4ed7-220f-4418-ab9c-16c0293a2b8c" />


### 4.2 Manual Alert Triage & False-Positive Analysis

Every automated hit was manually visited and verified rather than accepted at face value. All four non-Instagram alerts proved to be **false positives** stemming from common automated-checker failure modes:

| Source Tool | Flagged Platform | Automated Status | Manual Verification Result | Classification & Root Cause |
| :--- | :--- | :--- | :--- | :--- |
| **WhatsMyName Web** | Internet Archive (`query=`) | Account Found | Returned a 1972 declassified CIA Reading Room scan | **False Positive** — Underscore token splitting matched garbled OCR text. |
| **WhatsMyName Web** | Internet Archive (`creator:`) | Account Found | Returned `0 Results` | **False Positive** — Search endpoint returned `HTTP 200 OK` on an empty result page. |
| **Instant Username Search** | Hacker News | Taken | Rendered plain text: `No such user.` | **False Positive** — Classic **soft 404** (`HTTP 200` status with error text in body). |
| **Instant Username Search** | ArtStation | Taken | Redirected to `artstation.com/404` | **False Positive** — Redirect/response handling misclassified a non-existent profile. |
| **WhatsMyName Web** | Instagram | Not Found | Confirmed live via Google & Instant Username Search | **False Negative** — Platform anti-scraping/login walls blocked direct automated probing. |

![Internet Archive 1972 CIA Reading Room OCR false positive](images/04-internet-archive-false-positive.png)
*Figure 6: Manual inspection of the Internet Archive hit confirmed a 1972 OCR text-matching false positive.*


<img width="940" height="545" alt="image" src="https://github.com/user-attachments/assets/c0c02298-5d79-433e-b5e1-207426d2471d" />


![Hacker News soft-404 returning No such user](images/07-hackernews-false-positive.png)
*Figure 7: Hacker News returned a `No such user.` soft-404 message, disproving the automated `Taken` alert.*


<img width="2219" height="480" alt="image" src="https://github.com/user-attachments/assets/44825f18-c694-4e78-bdda-de7585c5eaeb" />


![ArtStation 404 Page not found redirect](images/08-artstation-false-positive.png)
*Figure 8: Navigating directly to the flagged ArtStation profile redirected to `artstation.com/404`.*


<img width="940" height="484" alt="image" src="https://github.com/user-attachments/assets/1d918eed-100e-471a-b12c-2788335b81b4" />


**Analyst Takeaway:** Automated username checkers rely heavily on HTTP status codes and naive string matching. Treating raw output as ground truth introduces both wasted triage effort (false positives) and blind spots (false negatives); cross-tool corroboration and manual HTTP/page inspection are essential.

---

## 5. Phase 2: Reverse Image Provenance & Visual Context Analysis

To evaluate whether an adversary could pivot from a public profile picture to other accounts or websites, a solo photograph used as an account avatar was tested in an Incognito session across two different reverse-image architectures:

1. **TinEye (Exact File-Fingerprint Matching):** Returned **`0 matches`** across over **87 billion** indexed images. Sponsored stock-photo ads beneath the result block were discarded as non-evidence.
2. **Google Lens (Exact Matches & Visual Similarity):** Selecting the **`Exact matches`** tab corroborated TinEye with **`No exact matches found`**. Under the general `All` / `Visual matches` views, Google enforced privacy guardrails (*"For private individuals, personal details aren't identified"*) and returned unrelated hospitality photos matched solely on backlit bar composition.

![TinEye result showing 0 matches across over 87 billion images](images/09-tineye-zero-matches.png)
*Figure 9: TinEye returned zero exact-copy matches across more than 87 billion indexed images.*

<img width="2081" height="496" alt="image" src="https://github.com/user-attachments/assets/6cf26838-5a87-4979-84e9-34d18f12de00" />

![Google Lens Exact matches tab showing No exact matches found](images/10-google-lens-exact-matches.png)
*Figure 10: Google Lens corroborated the TinEye result under `Exact matches`, separating true provenance checks from visual lookalikes.*

<img width="1706" height="608" alt="image" src="https://github.com/user-attachments/assets/5642b8be-7bf9-4c8d-903b-19f7bdb0f690" />


**Limitations & Defensive Insight:**
* A verified negative result only confirms the file is not openly crawled by those two indexes; neither engine crawls behind login walls, private accounts, or closed apps.
* Even when facial identification is restricted, visual AI models immediately pivot to **environmental and object clues** (clothing, venue decor, signage). Maintaining unique avatars per platform and auditing photo backgrounds remain critical.

---

## 6. Phase 3: SOCMINT Data-Layer & Historical Location Audit

*Note: Raw screenshots from the internal profile review contain family members, friends, and personal locations and are intentionally withheld from this public repository in accordance with privacy and consent standards.*

### Cross-Platform Scope Note: Instagram vs. X (Twitter)
During Phase 1 enumeration (Figure 4), **`X (Twitter)` returned `Available`** for `[REDACTED_HANDLE]`, confirming no direct cross-platform handle reuse on X/Twitter and keeping the live profile audit scoped to Instagram. In a broader SOCMINT review, the exact same three-layer framework transfers directly to X/Twitter—evaluating public bios and pinned posts (**Content**), posting timestamps, client/location cues, and media backgrounds (**Metadata**), and public replies, reposts, and follower overlaps (**Interactions**).

Reviewing both the unauthenticated Instagram profile header and the full historical post feed (2019–2026) mapped exposure across all three SOCMINT layers:

| SOCMINT Layer | Key Observations | Security Implication |
| :--- | :--- | :--- |
| **User-Posted Content** | Public bio exposed age, regional home anchors, university abbreviation, and charity link despite Private status. Historical carousels (up to 10–20 images) exposed recognizable local interiors (e.g., gym layout), travel itineraries, and family milestones. | Enables high-trust pretexting and local venue identification without needing explicit location tags. |
| **Metadata** | Handle paired name + birth-year cue. Older posts (2022–2024) contained granular local venue tags (restaurants, convention venues, stadiums) and live holiday posting (Easter 2022). Uncropped mobile screenshots leaked OS navigation bars, local clocks, and active app notification icons. | Combines "where" and "when" into a historical **pattern of life**; live travel posts create physical "empty house" risk. |
| **Interactions** | Approved follower base (~629 accounts) broadens the trust boundary beyond close contacts. Identical accounts repeatedly liked and commented across multiple years, clearly demarcating an inner circle. | Adversaries map recurring engagement to identify high-trust targets for impersonation or social engineering. |

### Highest-Risk Finding: Occupational & Location Correlation
Auditing back to 2022 surfaced a **uniformed public-service passing-out ceremony post** tagged at a specific local venue and featuring a family member. Correlating a uniformed operational role with a real name, home region, local restaurant/venue tags, and family photographs across 600+ followers represented the most significant OPSEC exposure in the assessment.

### Positive Defensive Controls Already Observed
* **Improved posting cadence:** Shifted from real-time holiday posting in 2022 to **delayed posting** (weeks or months after events) across 2023–2025, effectively disrupting live movement tracking.
* **Comment controls:** Select older posts already had comments disabled, preventing third parties from adding names or locations in replies.

---

## 7. Phase 4: Mobile OS & Location Permission Audit

Checking platform privacy toggles alongside operating system permissions revealed a common security gap between **user-facing visibility** and **app-level data collection**:

* **Instagram Map:** Confirmed set to **`"Not sharing location"`** (opt-in real-time sharing disabled). However, manually tagged posts/Stories can still populate map views for followers for 24 hours.
* **Android Location Permission:** Configured as **`Allow only while using the app`**. Android's permission audit log recorded an active location access timestamp (**`26/11/26 20:58`**). Although Android restricts this setting to foreground use rather than silent background tracking, switching to Instagram while device GPS was active for navigation allowed the app to query device coordinates without prompting.
* **Remediation:** Revoked location permission for Instagram to **`Don't allow`**, enforcing OS-level least privilege so navigation apps retain GPS access while social apps cannot read coordinates. Residual risk (coarse city-level inference via network IP address unless using a VPN) was documented.

---

## 8. MITRE ATT&CK Mapping

All findings and mitigations map directly to **MITRE ATT&CK Reconnaissance (TA0043)**:

| MITRE ID | Technique / Mitigation | Relevance to This Audit |
| :--- | :--- | :--- |
| **T1593.001** | Search Open Websites/Domains: Social Media | Passive collection of bio PII, occupational context, venue tags, and inner-circle interactions. |
| **T1593.002** | Search Open Websites/Domains: Search Engines | Unauthenticated discovery of private profile metadata and indexed comments on public Reels. |
| **T1589** | Gather Victim Identity Information | Aggregation of real name, birth-year cues, home regions, education, and close relationships for pretexting. |
| **M1056** | Mitigation: Pre-compromise | Minimizing publicly exposed identity, occupational, and geolocation artifacts since passive recon cannot be blocked by perimeter controls. |

---

## 9. Risk Summary & Prioritized Remediation Plan

| Priority | Finding | Remediation Action | Status / Verification |
| :--- | :--- | :--- | :--- |
| **High** | Uniformed occupational ceremony post visible to 600+ followers with venue tag & family photo | **Archive post** to remove from follower grid while preserving privately | Prioritized for immediate execution |
| **High** | Android Location set to `Allow only while using the app` (foreground GPS logged) | Change Android permission to **`Don't allow`** | Verified under `Not allowed` |
| **High** | Granular historical venue tags (local restaurants, stadiums, towns) across 2022–2024 posts | Bulk-remove historical location tags via **Your Activity → Posts → Includes Location** | Actioned / in review |
| **Medium** | Public bio exposes age, regional anchors, and university on a Private account | Strip bio PII to minimal text; verify linked **Threads** visibility | Planned |
| **Medium** | Broad follower trust boundary (~629) & visible inner-circle engagement | Prune unknown followers; restrict family updates to **Close Friends** Stories | Planned |
| **Low** | Uncropped mobile screenshots, large carousels, and potential avatar reuse | Maintain delayed posting, limit carousels to 2–3 vetted photos, crop status bars, use unique avatars per platform | Ongoing OPSEC habit |

---

## 10. Key Takeaways

1. **Private does not mean invisible:** Even locked social accounts leak public header metadata, avatars, and indexed comments left on public posts.
2. **Never trust automated recon blindly:** Manual triage turned 6 raw tool alerts into 1 verified live account, 4 documented false positives, and 1 caught false negative.
3. **Old posts age into OPSEC debt:** Historical audits are essential—the highest-risk exposure (occupational context + granular venue pins) sat years down the feed, long after healthier posting habits had been adopted.
4. **Enforce least privilege at the OS layer:** Turning off in-app location sharing is not enough; revoking device-level GPS permissions closes the gap between UI settings and underlying telemetry.
