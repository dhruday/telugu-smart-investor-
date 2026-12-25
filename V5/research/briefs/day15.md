### Day 15 — Rooftop Solar Under PM Surya Ghar: The Electricity Bill That Pays You Back (Sunday 03 Jan 2027)
**Category:** Rental (asset that saves/earns) · **Class:** Passive (after one-time install and net-metering approval; panels need only occasional cleaning) · **Capital band:** Low–Mid (net ₹0.9–1.1 lakh for 3 kW after subsidy, before any loan) · **Audience:** Salaried and retired owners of a house with their own roof; not tenants or flat-dwellers without roof rights · **Data status:** B

1. **Topic and unique angle:** Treat rooftop solar as an investment with an IRR, not a "free electricity" slogan. The angle that changes with the facts: the portal froze on 18 Dec 2026 at the 1-crore target and reopens **4 Jan 2027, 4 pm** (the day after this airs) with 7-day/30-day deadlines and a 31 Mar 2027 cut-off. Return depends almost entirely on how many units the house uses, and state billing rules (AP non-telescopic proposal, Telangana Gruha Jyothi) can change it.
2. **Suspenseful Telugu hook (0–5 sec):** "₹78,000 subsidy ఇచ్చే scheme కే ప్రభుత్వం 'stop' బోర్డ్ పెట్టింది, ఎందుకంటే applications ఒక కోటి దాటాయి! రేపు జనవరి 4న మళ్లీ తెరుస్తున్నారు, కానీ ఈసారి 30 రోజుల deadline తో."  
   *Hook support:* Pause on 18 Dec 2026 at 1-crore active applications [S3]; reopening 4 Jan 2027 4 pm, new deadlines [S2]. (If the video is moved, change "రేపు".)
3. **Core concept:** MNRE gives central financial assistance (CFA): ₹30,000 (1 kW), ₹60,000 (2 kW), ₹78,000 (3 kW+); this is 60% of benchmark cost for first 2 kW and 40% for the next kW, nothing above 3 kW [S1][S2]. The household buys a system from an empanelled vendor, gets net-metered, and the grid bill falls. Collateral-free loan up to ₹2 lakh at 6.75% (PIB, Mar 2025) is available but fresh loan applications stop **28 Feb 2027** [S1][S2].
4. **How money is generated:** Not rent. It is avoided bill at your top tariff slab. Solar units knock out the most expensive slab units (AP: ₹8.75/unit at 226–400 units; ₹1.90 for the first 30) [S7]. Surplus is credited under net metering; AP's ULA scheme pays ₹2.09/unit for surplus [S8]. A 3 kW plant gives about 300+ units/month [S1].
5. **Entry requirements:** Capital ≈ ₹1.65–1.80 lakh gross for 3 kW [S6][S8 implies ₹60k/kW], minus ₹78,000 subsidy (paid after installation and verification, ~15 days after redemption request [S1]) · Own residential roof, valid discom connection · Empanelled vendor only; apply on pmsuryaghar.gov.in, vendor within 7 days, install within 30 days (no loan) [S2] · Discom net-metering approval (Telangana waived fee till 31 Mar 2027 [S9]).
6. **What to investigate before scripting:**
   1. Did the portal actually reopen on 4 Jan and how many slots? (✔ date [S2]; slot count [UNVERIFIED]).
   2. Is the scheme extended beyond 31 Mar 2027, and with batteries? (Bernstein expects tighter rules [S5]; no official decision found.)
   3. Did APERC approve non-telescopic billing for 2027-28? (✔ proposal [S7]; outcome pending.)
   4. Real installed price per kW in AP/Telangana from vendor quotes (✔ ₹55–60k/kW [S6][S8]).
   5. Inverter replacement cost and year ([ASSUMPTION]; get an OEM warranty sheet).
   6. Whether net-metering export is credited as units or ₹ in the discom's current rule ([UNVERIFIED] for APSPDCL/TGSPDCL non-ULA).
7. **Financial model** (3 kW, AP telescopic tariff [S7], 300 units/month generation [S1], 0.7%/yr degradation [ASSUMPTION], tariff flat):

| Item | Value | Tag |
|---|---|---|
| Gross cost 3 kW | ₹1,80,000 (₹1,65,000 in Ember model) | [S8]/[S6] |
| Central subsidy | ₹78,000 | [S1][S2] |
| Net investment | ₹1,02,000 (₹87,000 at Ember price) | derived |
| Recurring costs | O&M ₹1,000/yr; inverter ₹25,000 in year 12 | [ASSUMPTION] |
| Bill before solar @300 units/month | ₹1,673/month (AP slabs) | [S7] calc |
| Bill avoided, 300-unit home | ≈ ₹19,100/yr net of O&M (year 1) | calc |
| Bill avoided, 200-unit home | ≈ ₹11,900/yr (surplus at ₹2.09) | calc |
| Taxes | Bill savings are not taxed as income | [UNVERIFIED], confirm with CA |
| Payback | 300-unit: ~6 yrs; 200-unit: ~9 yrs | calc |
| 25-yr IRR (no resale, tax-free) | 300-unit: 17.5%; 200-unit: 9.3%; no-subsidy 300-unit: 8.6% | calc |
| 10-yr IRR | 300-unit: 13.2%; 200-unit: 2.6% | calc |
| Worst case | Net billing/non-telescopic raises bill; ₹ battery mandate; vendor failure | [S5][S7] |
| Liquidity | None; roof asset cannot be sold separately | — |

   Cross-check: Ember models 3.3-year payback for a 350-unit home [S6]; Bernstein says 2–3 years in most states [S5]. Both use favourable tariffs; my conservative AP case is 4–6 years for 300–400 units.
   *Subsidy-adjusted return* is explained fully on Day 19 (PMEGP); here note that the ₹78,000 cuts the 300-unit IRR from 8.6% to 17.5%.
8. **Hidden costs:** inverter replacement; roof strengthening, shadow-free area; discom/ meter fees; panel cleaning; vendor "extras" above the benchmark; battery if rules change (a 5 kWh battery stretched payback from 3.3 to 9+ years in Ember's model [S6]); loan interest if borrowed.
9. **Risks:** *Financial:* savings shrink if tariff slabs or net-metering change. *Operational:* poor vendor, wrong DCR (domestic-content) modules. *Regulatory:* 31 Mar 2027 deadline, 25%-of-past-installs cap on vendor activity, auto-archive if deadlines missed [S2]; AP non-telescopic proposal affects more than 8 lakh solar consumers [S7]. *Liquidity:* none. *Fraud/ due diligence:* apply only on pmsuryaghar.gov.in, pay only to empanelled vendors, never pay "registration fees" to agents; subsidy is credited by the portal to your bank account; MNRE itself says use only the official portal [S2].
10. **FD comparison:** Same ₹1,02,000 for 10 years, SBI card rate as of 25-12-2026, 5-year bracket 6.05% (general), quarterly compounding → effective 6.19% pre-tax; post-tax 4.26% (31.2%), 4.90% (20.8%), 6.19% (0%). Solar savings are reinvested at the same post-tax rate. **300-unit home:** solar ≈ ₹2.29 lakh vs FD ₹1.55 lakh (31.2%); ₹2.36 vs 1.65 (20.8%); ₹2.51 vs 1.86 (0%). **200-unit home:** solar ≈ ₹1.42 lakh vs FD ₹1.55 lakh at 31.2% (₹1.46 vs 1.65; ₹1.56 vs 1.86) so **FD wins over 10 years**, but solar wins by year 25 (₹4.49 vs 2.89 lakh at 31.2%). Panels still have value after year 10 (not counted). Flip: usage below ~200 units, free-power schemes (Telangana Gruha Jyothi covers ≤200 units [S10]) or a billing change.
11. **Final verdict direction:** Attractive for high-bill owners · money comes from avoided high-slab units plus subsidy · hidden cost: policy risk on billing and inverter replacement · misunderstanding: "free electricity"; it is a one-time capital cost with a payback · works if usage ≥~250–300 units and roof is shadow-free · benefits owners of independent houses · avoid: tenants, Gruha Jyothi zero-bill homes, people who cannot meet the 7/30-day deadlines · return worth the capital: yes for 300+ units · FD better only for low users · insight: the same plant is a 17% asset in one house and a 2.6% asset in another.
   **Telugu verdict:** "Rooftop solar లో డబ్బు వచ్చేది income గా కాదు, మీ electricity bill తప్పడం ద్వారా. నెలకు 300 units వాడే ఇంటికి ఈ లెక్కలో 25 ఏళ్లలో సుమారు 17% tax-free IRR వస్తుంది, కానీ 200 units వాడే ఇంటికి మొదటి 10 ఏళ్లలో FD కంటే తక్కువే. అసలు risk subsidy కాదు; net metering నుంచి net billing కి మారడం, AP లో non-telescopic proposal, inverter replacement. Telangana లో Gruha Jyothi తో బిల్లు ఇప్పటికే zero అయితే solar మీకు అవసరం లేదు. గుర్తుంచుకోండి, solar లాభం మీ bill ఎంత పెద్దదో దానిమీదే ఆధారపడుతుంది."
12. **Research sources:**

| # | Source | URL | Source date / as-of | Type | Used for |
|---|---|---|---|---|---|
| S1 | PIB MNRE, "PM Surya Ghar: India's Solar Revolution" | https://www.pib.gov.in/PressReleaseIframePage.aspx?PRID=2111106&reg=22&lang=13 | 13 Mar 2025; fetched 2026-12-25 | OFFICIAL | Subsidy slabs, 6.75% loan, 300 units/month, 25-yr life |
| S2 | Livemint, reopen on Jan 4 (quotes MNRE OM 21 Dec 2026) | https://www.livemint.com/money/personal-finance/pm-surya-ghar-portal-opening-date-fresh-applications-resume-on-january-4-check-eligibility-subsidy-and-new-rules-11798026105772.html | 23 Dec 2026; fetched 2026-12-25 | PRESS | Reopening, deadlines, 31 Mar 2027, loan stop 28 Feb 2027 |
| S3 | Economic Times, pause on target reached (quotes MNRE release) | https://m.economictimes.com/industry/renewables/government-pauses-fresh-applications-under-pm-surya-ghar-scheme-as-1-crore-target-reached/articleshow/136851802.cms | 18 Dec 2026; fetched 2026-12-25 | PRESS | Pause |
| S4 | The Hindu, 75 lakh households, ₹39,522 crore | https://www.thehindu.com/business/Industry/pm-surya-ghar-covers-75-lakh-households-subsidy-payout-tops-39522-crore/article71849851.ece | 23 Dec 2026; fetched 2026-12-25 | PRESS | Scale (minister: 75 lakh; website: 64 lakh) |
| S5 | Energetica India on Bernstein report | https://www.energetica-india.net/news/indias-rooftop-solar-growth-may-slow-after-march-2027-says-bernstein-report | 21 Dec 2026; fetched 2026-12-25 | INDUSTRY | Payback 2–3 yrs, net-billing/BESS risk |
| S6 | Ember, "Plugging storage into India's rooftop solar revolution" | https://ember-energy.org/latest-insights/plugging-storage-into-indias-rooftop-solar-revolution/ | 22 Oct 2026; fetched 2026-12-25 | INDUSTRY | 3 kW cost ₹1.65 lakh, 3.3-yr payback, battery effect |
| S7 | Deccan Chronicle, AP non-telescopic billing | https://www.deccanchronicle.com/southern-states/andhra-pradesh/proposed-non-telescopic-power-billing-undermines-solar-consumers-2015273 | 18 Dec 2026; fetched 2026-12-25 | PRESS | AP slabs, proposal, 8.07 lakh installs |
| S8 | Deccan Chronicle, AP BC 2 kW scheme | https://www.deccanchronicle.com/southern-states/andhra-pradesh/ap-plans-rooftop-solar-scheme-for-35-lakh-bc-families-2012673 | 10 Dec 2026; fetched 2026-12-25 | PRESS | ₹1.2 lakh for 2 kW, state ₹20k, ₹2.09 export |
| S9 | New Indian Express, Telangana ULA | https://www.newindianexpress.com/states/telangana/2026/Oct/11/telangana-targets-rooftop-solar-for-2033-lakh-households | 11 Oct 2026; fetched 2026-12-25 | PRESS | TG fee waiver, installs |
| S10 | Telangana Today, Gruha Jyothi | https://telanganatoday.com/gruha-jyothi-scheme-beneficiaries-to-pay-full-bill-if-usage-exceeds-200-units | 9 Mar 2024 (scheme still debated Jan 2026, The Hindu); fetched 2026-12-25 | PRESS | 200-unit zero bill |
| S11 | SBI term deposit rates | https://sbi.co.in/web/interest-rates/deposit-rates/retail-domestic-term-deposits | w.e.f. 15-12-2026; fetched 2026-12-25 | OFFICIAL | FD benchmark |

13. **One central takeaway:** A rooftop solar plant is a bill-avoidance asset whose return is set by your monthly units and your state's billing rules, not by the subsidy alone. *Telugu:* "Solar return మీ subsidy వల్ల కాదు, మీ bill సైజ్ వల్ల వస్తుంది."

**45-sec Short map:** 0–5 hook (portal stopped at 1 crore, reopens 4 Jan) · 5–15 ₹78,000 subsidy for 3 kW, how bill savings work · 15–28 ONE number: ~17% IRR for a 300-unit home vs 2.6% 10-yr IRR for a 200-unit home · 28–37 hidden risk: net billing/non-telescopic billing, inverter, Gruha Jyothi · 37–45 verdict + "your bill size decides".

**Verification checklist before scripting:** portal reopening and slot count on/after 4 Jan [UNVERIFIED]; MNRE OM text of 21 Dec 2026 (read on mnre.gov.in; only press quotes seen); APERC decision on non-telescopic billing; TGERC domestic slabs and Telangana net-metering export credit; any extension beyond 31 Mar 2027; SBI rates; confirm bill savings are not taxable; current ₹/kW quotes.
