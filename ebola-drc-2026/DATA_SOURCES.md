---
title: "Ebola DRC 2026 — data sources"
project: ebola-drc-2026
type: sources
generated_by: sources_list.py
updated: 2026-12-11 15:00 UTC
---

# Data sources — Ebola (Bundibugyo) DRC 2026

> Generated automatically from the dashboard's data files; lists only sources in current use. Interactive dashboard: [outbreak.loew-beer.at](https://outbreak.loew-beer.at). The May 2026 initial source scan is archived separately.

## Core data sources

| Source | Provides | How collected | Latest data | Status |
|---|---|---|---|---|
| [INSP situation reports via INRB-UMIE](https://github.com/INRB-UMIE/Ebola_DRC_2026) | National and health-zone confirmed cases, deaths, recoveries, suspected cases in isolation, PCR machine list, WorldPop population by zone. Primary source for all case series and charts. Notification dates, not onset dates. Code MIT; data reused with attribution. | Automatic, hourly (digitised INSP sitreps; INRB-UMIE build files). | 2026-12-09 | current |
| [CDC Ebola situation summary](https://www.cdc.gov/ebola/situation-summary/index.html) | Confirmed cases and deaths by country (DRC, Uganda, Kenya, France). Used for headline totals across countries and as a cross-check of INSP. | Automatic, hourly, through a public reader proxy (r.jina.ai) because CDC blocks server requests. | 2026-12-09 | current |
| [WHO Disease Outbreak News](https://www.who.int/emergencies/disease-outbreak-news) | Official situation updates: totals, provinces, contact follow-up, risk assessment. Ebola DONs in this outbreak: DON602, 603, 605, 606, 615–619 (DON604 is hantavirus, DON620 is not Ebola). | New DONs detected automatically (RSS); figures entered after review. | 2026-12-04 | current |
| [Africa CDC situation reports (Knowledge Hub)](https://khub.africacdc.org) | Contact follow-up (national and by province), treatment-centre bed occupancy, health-worker infections, province totals. Publication is irregular; see the data freshness table. | Automatic, hourly (PDF parsed). | 2026-11-04 | stale |
| [Pathoplexus (ebola-bdbv)](https://pathoplexus.org/ebola-bdbv) | Counts of 2026 genomes by collection week, province and release delay. Most 2026 genomes are under restricted-use terms; no sequences or accessions are republished. | Automatic, hourly (LAPIS API, aggregates only). | 2026-12-10 | current |
| Curated humanitarian indicators | Displacement, food insecurity, orphans, collateral health impact, funding, access incidents. Figures older than 45 days are flagged on the dashboard. | By hand from published UN, NGO and peer-reviewed reports (each listed below). | 2026-10-06 | late |

## Latest documents used

- [Africa CDC Sitrep #164, November 4 2026](https://khub.africacdc.org/records/resource/bundibugyo-virus-disease-outbreak-situational-report-november-4-2026)
- [WHO DON622](https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON622), 2026-10-23
- [WHO DON625](https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON625), 2026-11-06
- [WHO DON630](https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON630), 2026-11-20
- [WHO DON632](https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON632), 2026-12-04
- Kenya cases: WHO DON630 (2026-11-20)

## Contact follow-up figures

Published snapshots only; definitions differ by source, so they are not joined into a trend.

| Date | Follow-up | Source | Definition |
|---|---|---|---|
| 2026-06-10 | 75.5% | Africa CDC Sitrep #24 | under follow-up / listed (DRC + Uganda) |
| 2026-08-10 | 83.5% | Africa CDC Sitrep #85 | under follow-up / listed (DRC + Uganda) |
| 2026-09-25 | 83.4% | [WHO DON618 (publication date)](https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON618) | monitored / requiring follow-up |
| 2026-10-02 | 73.1% | [Africa CDC Sitrep #132](https://khub.africacdc.org/records/resource/bundibugyo-virus-disease-outbreak-situational-report-october-2-2026) | seen that day / due that day (DRC) |
| 2026-10-06 | 80.4% | [WHO DON619](https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON619) | monitored / requiring follow-up |
| 2026-10-20 | 79.7% | [WHO DON622](https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON622) | seen in last 24 h / under follow-up (six provinces) |
| 2026-12-02 | 81% | [WHO DON632](https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON632) | average daily proportion seen over the previous 21 days |

## Humanitarian and response figures (curated; last reviewed 2026-10-18)

| Figure | Value | As of | Source |
|---|---|---|---|
| People displaced in Ituri | 1.1 million+ | 2026-09-28 | [UN News / OCHA](https://news.un.org/en/story/2026/09/1168465) |
| Displaced people in the five provinces with confirmed cases | 4.4 million | 2026-08-06 | [UN News / UNHCR](https://news.un.org/en/story/2026/08/1168092) |
| People in Ituri facing crisis-level hunger or worse | 1.7 million | 2026-10-06 | [WFP](https://www.wfp.org/stories/eastern-drc-ebola-outbreak-threatens-deepen-hunger-wfp-ramps-emergency-support) |
| Children orphaned or separated by Ebola | 1,900+ | 2026-09-28 | [UNICEF](https://www.unicef.org/press-releases/more-1900-children-orphaned-or-separated-their-families-ebola-eastern-dr-congo) |
| Drop in use of essential health services in hotspots | -42% | 2026-08-05 | [UNICEF](https://www.unicef.org/press-releases/dr-congo-ebola-child-deaths-pass-300-unicef-warns-outbreak-also-threatens-essential) |
| Drop in first-dose measles vaccination, Mongbwalu | -69% | 2026-08-05 | [UNICEF](https://www.unicef.org/press-releases/dr-congo-ebola-child-deaths-pass-300-unicef-warns-outbreak-also-threatens-essential) |
| Suspected measles cases nationally, Jan-Jul 2026 | 108,643 | 2026-07-19 | [MSF](https://www.doctorswithoutborders.org/latest/ebola-disease-response-continues-other-health-needs-dr-congo-must-not-be-neglected) |
| DRC humanitarian response plan funded | 48% | 2026-09-01 | [OCHA](https://www.unocha.org/publications/report/democratic-republic-congo/mr-tom-fletcher-under-secretary-general-humanitarian-affairs-and-emergency-relief-coordinator-virtual-briefing-member-states-ebola-outbreak-democratic-republic-congo-1-september-2026) |
| UNFPA Ebola appeal funded | 9% | 2026-10-01 | [UNFPA](https://ifp.nyu.edu/2026/grey-literature/unfpa-ebola-outbreak-democratic-republic-congo-appeal-june-november-2026/) |
| Insecurity restricts humanitarian access to Fataki, Drodro and Lita health zones; some aid organisations suspe | Ituri | 2026-10-01 | [UN News / OCHA](https://news.un.org/en/story/2026/10/1168499) |
| Ebola transit centre burned down in Kigonze displacement camp (about 19,000 people) after soldiers entered the | Ituri | 2026-09-30 | [UN News](https://news.un.org/en/story/2026/10/1168499) |
| More than 3,000 people fled Rhoe displacement camp (Djugu) after clashes intensified on 27 September. | Ituri | 2026-09-27 | [UN News / OCHA](https://news.un.org/en/story/2026/10/1168499) |
| Fighting in Masisi displaced more than 24,000 people since mid-September. | Nord-Kivu | 2026-09-15 | [UN News / OCHA](https://news.un.org/en/story/2026/10/1168499) |
| PARTNERS trial (MBP134, remdesivir) | Enrolling since 2026-07-02; no results published |  | [Science](https://www.science.org/content/article/first-ever-treatment-trial-ebola-bundibugyo-kicks-congo) |
| Ervebo ring-vaccination trial (cross-protection) | Phase 3, 70,000 doses made available; no efficacy results published. Evidence for cross-protection is limited |  | [Al Jazeera; medRxiv meta-analysis](https://www.aljazeera.com/news/2026/8/7/ebola-cases-top-4000-in-drc-as-who-urges-ervebo-vaccine-trial) |

## Reviewed literature and reports (90 approved)

Found by the twice-weekly scan (UN News, MSF, Europe PMC) and approved by a person before use.

- 2026-12-08: [Ebola patients treated under gunfire as violence threatens DR Congo response](https://news.un.org/feed/view/en/story/2026/12/1168959) — UN News
- 2026-12-07: [Responding to the 2026 Ebola Outbreak Caused by Bundibugyo Virus](https://doi.org/10.1177/00333549261502719) — Public health reports (Washington, D.C. : 1974)
- 2026-12-04: [Anticipatory discovery of entry inhibitors against emerging viruses guided by viral phylogeny](https://doi.org/10.1126/sciadv.aej0992) — Science advances
- 2026-12-03: [Uptake and Associated Factors of the Second Dose of Measles-Rubella Vaccine Among Children Aged 18-23 Months with Documented Vaccination Cards in Uganda, August-September 2024](https://doi.org/10.1007/s44197-026-00663-3) — Journal of epidemiology and global health
- 2026-11-26: [Ebola disease survivors share their stories](https://www.msf.org/ebola-disease-survivors-share-their-stories) — MSF
- 2026-11-26: [DR Congo: Peacekepers step up civilian protection amid fighting in Ituri](https://news.un.org/feed/view/en/story/2026/11/1168883) — UN News
- 2026-11-25: [Ebola virus-based antibody products cross-neutralize 2026 Bundibugyo virus glycoprotein](https://doi.org/10.1038/s41564-026-02563-5) — Nature microbiology
- 2026-11-25: [Short-term changes following Ebola prevention training among Chinese Nationals in the Democratic Republic of the Congo: a single-group pre-post evaluation](https://doi.org/10.1186/s41182-026-01122-2) — Tropical medicine and health
- 2026-11-24: [DR Congo: Concern for trapped Ebola workers as violence against women and girls deepens](https://news.un.org/feed/view/en/story/2026/11/1168865) — UN News
- 2026-11-23: [Heavy fighting in Ituri traps DR Congo Ebola responders: WHO](https://news.un.org/feed/view/en/story/2026/11/1168858) — UN News
- 2026-11-20: [Potential Neurotropism of Epidemic and Pandemic Viruses: Are We Prepared?](https://doi.org/10.3390/v18111292) — Viruses
- 2026-11-20: [Bundibugyo virus disease outbreak in the Democratic Republic of the Congo and Uganda at day 100: an ESCMID Emerging Infections Subcommittee update](https://doi.org/10.1016/j.cmi.2026.10.042) — Clinical microbiology and infection : the official publication of the European Society of Clinical Microbiology and Infectious Diseases
- 2026-11-18: [Slow to see, slower to stop-Bundibugyo virus disease in 2026](https://doi.org/10.1016/j.lanmic.2026.101593) — The Lancet. Microbe
- 2026-11-18: [Beyond human cases: reducing Ebola spillover risk in the Democratic Republic of the Congo](https://doi.org/10.1186/s44263-026-00334-2) — BMC global and public health
- 2026-11-17: [Beyond Viral Pathogenesis: Climate Change, Zoonotic Spillover, and the Evolving Epidemiology of Viral Hemorrhagic Fevers](https://doi.org/10.3390/pathogens15111208) — Pathogens (Basel, Switzerland)
- 2026-11-17: [World News in Brief: Ebola cases double in DR Congo, chemical exposure starts before birth, Türk concern over EU-Rwanda transfer plan](https://news.un.org/feed/view/en/story/2026/11/1168827) — UN News
- 2026-11-17: [Viral persistence and post-acute outcomes following high-consequence negative-sense RNA virus infections](https://doi.org/10.1080/21505594.2026.2757948) — Virulence
- 2026-11-16: [Situation Analysis of the 17th Ebola Disease Outbreak Caused by Bundibugyo Virus in the Democratic Republic of the Congo: Feasibility and Acceptability of a Ring-Based Infection-Prevention and -Control Approach](https://doi.org/10.3390/idr18060135) — Infectious disease reports
- 2026-11-16: [Evaluation of published Filovirus RT-PCR assays for the detection of Bundibugyo virus, 2026](https://doi.org/10.1016/j.jcv.2026.106025) — Journal of clinical virology : the official publication of the Pan American Society for Clinical Virology
- 2026-11-12: [Travelers and Human-Animal Pathogen Transmission: A One Health Review of Zoonotic and Reverse Zoonotic Diseases](https://doi.org/10.3390/tropicalmed11110323) — Tropical medicine and infectious disease
- 2026-11-10: [Ebola: IOM urges wider surveillance beyond formal routes in DR Congo](https://news.un.org/feed/view/en/story/2026/11/1168781) — UN News
- 2026-11-09: [A Clearer Strategy for Responding to the Ebola Bundibugyo Outbreak Is Needed](https://doi.org/10.3390/vaccines14110965) — Vaccines
- 2026-11-05: [National Ebola preparedness policy architecture and health system readiness in the Democratic Republic of the Congo and Uganda: a scoping review anchored in the 2026 Bundibugyo outbreak](https://doi.org/10.1186/s40249-026-01521-x) — Infectious diseases of poverty
- 2026-11-05: [Two new Ebola vaccines to join DR Congo clinical trial](https://news.un.org/feed/view/en/story/2026/11/1168742) — UN News
- 2026-11-04: [Centers for Disease Control and Prevention Public Health Science Priorities for the 2026 Ebola Outbreak Caused by Bundibugyo Virus](https://doi.org/10.1177/00333549261496865) — Public health reports (Washington, D.C. : 1974)
- 2026-11-03: [Bundibugyo Ebola outbreak: DRC cases climb to more than 10 000](https://doi.org/10.1136/bmj-2026-101314) — BMJ (Clinical research ed.)
- 2026-11-01: [Emerging and Re-Emerging Viruses: Global Threats, Virological Mechanisms, and Preparedness Strategies](https://doi.org/10.1002/rmv.70231) — Reviews in medical virology
- 2026-11-01: [Hope for efficacious vaccines for Bundibugyo virus](https://doi.org/10.1016/s1473-3099(26)00535-9) — The Lancet. Infectious diseases
- 2026-10-30: [Bundibugyo Ebola in 2026: outbreak control must include research](https://doi.org/10.1080/23744235.2026.2757747) — Infectious diseases (London, England)
- 2026-10-30: [Nigeria responds to Ebola Bundibugyo virus case](https://doi.org/10.1016/j.lanmic.2026.101589) — The Lancet. Microbe
- 2026-10-30: [DR Congo: Hunger deepens for millions amid conflict, Ebola and climate shocks](https://news.un.org/feed/view/en/story/2026/10/1168708) — UN News
- 2026-10-28: [DR Congo: WHO urges sustained efforts as Ebola cases top 10,000](https://news.un.org/feed/view/en/story/2026/10/1168689) — UN News
- 2026-10-27: [Ebola: First people vaccinated in phase 2/3 Bundibugyo jab trial as health worker killed](https://doi.org/10.1136/bmj-2026-101250) — BMJ (Clinical research ed.)
- 2026-10-27: [Ebola: 20 contacts released from quarantine in Kenya, amid vaccine ‘hope’ in DR Congo](https://news.un.org/feed/view/en/story/2026/10/1168676) — UN News
- 2026-10-26: [Ebola: UN officials condemn killing of nurse in DR Congo](https://news.un.org/feed/view/en/story/2026/10/1168667) — UN News
- 2026-10-23: [Ebola: Nigeria announces first Bundibugyo case, as numbers continue to rise in Kenya and DRC](https://doi.org/10.1136/bmj-2026-101225) — BMJ (Clinical research ed.)
- 2026-10-23: [‘Burden and loss’ builds in DR Congo, as Kenya strengthens Ebola containment](https://news.un.org/feed/view/en/story/2026/10/1168655) — UN News
- 2026-10-22: [Vaccine trial is a ray of hope in Congo's Ebola epidemic](https://doi.org/10.1126/science.aen4280) — Science (New York, N.Y.)
- 2026-10-22: [DR Congo: Ebola responders under pressure as outbreak expands](https://news.un.org/feed/view/en/story/2026/10/1168647) — UN News
- 2026-10-21: [WHO supports Nigeria after first Ebola case confirmed](https://news.un.org/feed/view/en/story/2026/10/1168637) — UN News
- 2026-10-20: [Ebola Virus Disease in Pregnancy: Maternal-Fetal Outcomes, Vertical Transmission, and Implications for Vaccination-A Narrative Review](https://doi.org/10.3390/jcm15208169) — Journal of clinical medicine
- 2026-10-19: [Targeted Medical Interventions for the Prevention and Treatment of Viral Hemorrhagic Fever: A Rapid Systematic Review of Updated Intelligence from the 74th Annual Meeting of the American Society of Tropical Medicine and Hygiene](https://doi.org/10.3390/tropicalmed11100296) — Tropical medicine and infectious disease
- 2026-10-16: [Early detection of immunoglobulin A against a vaccine backbone protein enables fast, durable, and objective identification of individuals vaccinated against Ebola virus](https://doi.org/10.1016/j.ebiom.2026.106515) — EBioMedicine
- 2026-10-16: [WHO scales up Ebola readiness in 22 countries across three continents](https://news.un.org/feed/view/en/story/2026/10/1168613) — UN News
- 2026-10-15: [The Storm We Chose: Bundibugyo Virus, Preparedness Injustice, and the Pathogens We Decline to Fight](https://doi.org/10.1111/dewb.70058) — Developing world bioethics
- 2026-10-15: [Cross-neutralisation of authentic Ebola virus and Bundibugyo virus following natural infection or Ervebo vaccination](https://doi.org/10.1016/s1473-3099(26)00544-x) — The Lancet. Infectious diseases
- 2026-10-15: [Children are being left behind in the Ebola disease response](https://www.msf.org/children-are-being-left-behind-ebola-disease-response) — MSF
- 2026-10-15: [WHO urges vigilance after Kenya confirms second Ebola case](https://news.un.org/feed/view/en/story/2026/10/1168602) — UN News
- 2026-10-14: [DR Congo: Cholera cases spike amid fight against Ebola](https://news.un.org/feed/view/en/story/2026/10/1168595) — UN News
- 2026-10-13: [Antiviral Agents, 2024](https://doi.org/10.3390/ph19101621) — Pharmaceuticals (Basel, Switzerland)
- 2026-10-13: [Case of Bundibugyo Virus Disease in Goma, Democratic Republic of the Congo with Lack of Transmission to Breastfeeding Infant](https://doi.org/10.4269/ajtmh.26-0480) — The American journal of tropical medicine and hygiene
- 2026-10-13: [Cross-reactive T-cell responses against BDBV in humans after rVSVΔG-ZEBOV-GP vaccination](https://doi.org/10.1016/s1473-3099(26)00529-3) — The Lancet. Infectious diseases
- 2026-10-12: [Building equitable epidemic response: the Interdisciplinary Consortium for Epidemics Research (ICER) position on Bundibugyo ebolavirus and regional preparedness in sub-Saharan Africa](https://doi.org/10.1016/j.ijid.2026.109163) — International journal of infectious diseases : IJID : official publication of the International Society for Infectious Diseases
- 2026-10-12: [Bundibugyo Ebola virus disease re-emergence: lessons from earlier outbreaks](https://doi.org/10.1080/23744235.2026.2736028) — Infectious diseases (London, England)
- 2026-10-10: [Beyond viral species: the increasing mortality burden of the ongoing Bundibugyo ebolavirus outbreak in the Democratic Republic of the Congo](https://doi.org/10.1016/j.imj.2026.100289) — Infectious medicine
- 2026-10-09: [Beyond Hemorrhagic Fever: Hepatic and Endothelial Dysfunction in Ebola Virus Disease](https://doi.org/10.3390/biology15201798) — Biology
- 2026-10-09: [Immunomodulatory RIG-I Agonist SLR14 Confers Protection Against a Range of Highly Pathogenic Negative Sense RNA viruses](https://europepmc.org/article/PMC/PMC13692271) — bioRxiv : the preprint server for biology
- 2026-10-08: [The WHO interim Medical Countermeasures Network for public health emergencies](https://doi.org/10.2471/blt.26.295961) — Bulletin of the World Health Organization
- 2026-10-08: [Bundibugyo virus: coordinating a cross-border response](https://doi.org/10.1016/s0140-6736(26)01980-x) — Lancet (London, England)
- 2026-10-08: [Sixteen Days Undetected: Growth Dynamics and the Case for Pre-Positioned Response Capacity in the 2026 Bundibugyo Virus Disease Outbreak, Democratic Republic of the Congo](https://doi.org/10.1016/j.ijid.2026.109170) — International journal of infectious diseases : IJID : official publication of the International Society for Infectious Diseases
- 2026-10-08: [Ebola: Kenya marks first case and fatality in Bundibugyo strain outbreak](https://doi.org/10.1136/bmj-2026-101091) — BMJ (Clinical research ed.)
- 2026-10-08: [Filovirus reactive antibodies in wildlife hunting communities suggest ongoing zoonotic spillover in forested Guinea](https://doi.org/10.1038/s41467-026-77653-3) — Nature communications
- 2026-10-07: [Kenya races to trace all contacts after first Ebola death, WHO official says](https://news.un.org/feed/view/en/story/2026/10/1168542) — UN News
- 2026-10-06: [Rapid Geographic Expansion, Decelerating Growth, and Six-Month Scenario Projections of Bundibugyo Virus Disease in the Democratic Republic of the Congo: Analysis of Situation Reports 1-61](https://doi.org/10.3390/v18101104) — Viruses
- 2026-10-06: [‘Ebola takes the people children depend on’: UNICEF](https://news.un.org/feed/view/en/story/2026/10/1168531) — UN News
- 2026-10-05: [Species Breadth Is a Preparedness Metric: Lessons from the 2026 Bundibugyo Virus Disease Outbreak](https://doi.org/10.1080/22221751.2026.2744490) — Emerging microbes & infections
- 2026-10-05: [Ebola disease outbreak spreads like a megafire in North Kivu](https://www.msf.org/ebola-disease-outbreak-spreads-megafire-north-kivu) — MSF
- 2026-10-01: [Beyond Hemorrhagic Fever: Hepatic and Endothelial Dysfunction in Ebola Virus Disease](https://europepmc.org/article/PMC/PMC13701807) — Biology
- 2026-10-01: [Rapid Geographic Expansion, Decelerating Growth, and Six-Month Scenario Projections of Bundibugyo Virus Disease in the Democratic Republic of the Congo: Analysis of Situation Reports 1–61](https://europepmc.org/article/PMC/PMC13709745) — Viruses
- 2026-10-01: [Early Action Review of Detection, Notification, and Response Timeliness during Cross-Border Bundibugyo Virus Disease Outbreak, Uganda, 2026](https://doi.org/10.3201/eid3210.261411) — Emerging infectious diseases
- 2026-10-01: [Bundibugyo virus disease and the unfinished countermeasure agenda](https://doi.org/10.2471/blt.26.296654) — Bulletin of the World Health Organization
- 2026-10-01: [In this month’s Bulletin](https://europepmc.org/article/PMC/PMC13626523) — Bulletin of the World Health Organization
- 2026-10-01: [MSF staff tests positive for Ebola disease and medically evacuated](https://www.msf.org/msf-staff-tests-positive-ebola-disease-and-medically-evacuated) — MSF
- 2026-10-01: [Ebola response faces setback as transit centre burns down in DR Congo camp](https://news.un.org/feed/view/en/story/2026/10/1168499) — UN News
- 2026-09-30: [What will it take to end the Ebola disease outbreak in DRC](https://www.msf.org/what-will-it-take-end-ebola-disease-outbreak-drc) — MSF
- 2026-09-29: [DRC: Early access to care and oxygen decisive for Ebola patients’ survival – WHO](https://news.un.org/feed/view/en/story/2026/09/1168481) — UN News
- 2026-09-29: [Security Council LIVE: DRC peace deals fail to halt fighting as Ebola deepens crisis](https://news.un.org/feed/view/en/story/2026/09/1168482) — UN News
- 2026-09-28: [How mistrust emerged in real time in the Bundibugyo virus disease outbreak: 'Ebola business', social media and the history of mistrust in Ebola epidemics in eastern Congo](https://doi.org/10.1136/bmjgh-2026-025522) — BMJ global health
- 2026-09-28: [DR Congo Ebola emergency: Calls grow for urgent humanitarian access](https://news.un.org/feed/view/en/story/2026/09/1168465) — UN News
- 2026-09-25: [From isolation to burial: dignity in the Bundibugyo virus disease response](https://doi.org/10.1016/s0140-6736(26)01905-7) — Lancet (London, England)
- 2026-09-18: [Re-emergence of Bundibugyo Ebola virus disease in Central Africa: A critical threat to regional health security and the imperative for cross-border surveillance and epidemic preparedness in East Africa](https://doi.org/10.1016/j.nmni.2026.101852) — New microbes and new infections
- 2026-09-16: [Implementing an intra outbreak ring vaccination clinical trial for Sudan Ebola virus disease within four days of outbreak notification in Uganda](https://doi.org/10.1080/22221751.2026.2731496) — Emerging microbes & infections
- 2026-09-08: [Community event-based surveillance as trust infrastructure for Bundibugyo Ebola response](https://doi.org/10.1016/j.ijid.2026.109109) — International journal of infectious diseases : IJID : official publication of the International Society for Infectious Diseases
- 2026-09-06: [Integrating mathematical modelling and artificial intelligence to combat emerging viral syndemics: A systematic review](https://doi.org/10.1016/j.nmni.2026.101843) — New microbes and new infections
- 2026-08-31: [An urgent opportunity to ensure children's access to oral post-exposure prophylaxis trials for Bundibugyo virus disease](https://doi.org/10.1016/s2352-4642(26)00238-5) — The Lancet. Child & adolescent health
- 2026-08-27: [Epidemiology of Sudan ebolavirus disease cases in Uganda, January-April, 2025](https://doi.org/10.1016/j.ijid.2026.109075) — International journal of infectious diseases : IJID : official publication of the International Society for Infectious Diseases
- 2026-08-27: [Surveillance for Asiatic filoviruses and zoonotic paramyxoviruses at a perceived wildlife-human interface](https://doi.org/10.1080/22221751.2026.2713324) — Emerging microbes & infections
- 2026-08-16: [Governance frameworks, not just products: Overcoming surveillance blind spots in the 2026 Bundibugyo virus outbreak](https://doi.org/10.1016/j.ijid.2026.109065) — International journal of infectious diseases : IJID : official publication of the International Society for Infectious Diseases
- 2026-08-09: [Underinvestment in diagnostic and vaccine research &amp; development has put the world at greater risk from the Bundibugyo virus epidemic in 2026](https://doi.org/10.1080/21505594.2026.2710544) — Virulence
- 2026-08-03: [Development and characterization of a recombinant Bundibugyo virus expressing a fluorescent reporter protein](https://doi.org/10.1080/22221751.2026.2709847) — Emerging microbes & infections

## Methods and reference values

- [Historical Bundibugyo fatality (pooled 2007 Uganda and 2012 DRC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC5124280/): Pooled 32.8% (25.8–40.2%); reference lines and the deaths-based ascertainment model.
- Rt method: Cori and colleagues, 2013 (EpiEstim): Instantaneous reproduction number from the INSP national series, 7-day window.
- Serial interval: mean 11.4 days, SD 5.0: Bundibugyo-specific value used by the Rt pipeline (attributed to MacNeil and colleagues, 2010).
- Onset-to-death delay: mean 11.4 days: McCabe and colleagues, 2026, Lancet Infectious Diseases; used to lag deaths in the ascertainment model.
- Rt-to-growth conversion: Wallinga and Lipsitch, 2007: Used for the 4-week projection (gamma serial interval).
- [Nextstrain ebola/bdbv](https://nextstrain.org/ebola/bdbv): Live phylogeny embedded on the Genomics tab.
- [WorldPop](https://www.worldpop.org): Modelled population for attack rates (via INRB-UMIE).
- [OpenStreetMap](https://www.openstreetmap.org): Map tiles.

## Not available publicly

- Case-level linelist (age, sex, onset, outcome)
- Share of new cases already on a contact list
- Testing cascade (samples collected, tested, positive, turnaround)
- Location below health-zone level
