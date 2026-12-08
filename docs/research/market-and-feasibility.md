# Market and feasibility research

Research date: 7 December 2026. Scope: an LMS for private learning centers in Uzbekistan, with learning-risk analytics.

**Labels**

- **[F]** verified in the cited source (usually the law, official docs, code or paper).
- **[F-abs]** confirmed only from an abstract, a search extract or secondary coverage. Read the full source before quoting it.
- **[V]** vendor claim, not independently checked.
- **[I]** my inference.

So'm are converted at the Central Bank rate of 12,084.47 per USD, dated 5 December 2026 ([CBU](https://cbu.uz/uz/arkhiv-kursov-valyut/json/USD/)). This is not legal advice.

---

## Summary: findings that should change the plan

1. **"We show who is at risk of leaving" is already on sale locally.** LC-UP advertises a daily "Red list" with a risk score, showing consecutive absences, attendance, falling grades and whether someone contacted the student. It also advertises AI homework checking. Listed price: 200,000 so'm a month up to 200 students, then 1,000–1,200 so'm per student [V] ([LC-UP](https://landing.lc-up.com/)). The open space is *why, what to do, and did it work*, not the list itself [I].

2. **The price anchor is about $0.10–0.40 per student per month** (section 1.2). Premium AI models or routine lesson transcription can each cost more per student than a whole CRM subscription (section 4.4) [I].

3. **Data localization was relaxed in 2026.** Since 27 March 2026 only biometric data, genetic data and telecom-user data must stay in Uzbekistan ([Art. 27-1](https://lex.uz/ru/docs/4396428)). Other data may go to 49 listed countries and territories. **The US entry covers only companies in the EU-US Data Privacy Framework** ([Resolution 415](https://lex.uz/ru/docs/8369688)) [F]. The press list I read omits that footnote.

4. **The best Uzbek model family is contractually closed to a product for minors.** Gemini leads the public Uzbek benchmark, but Google bars its generative AI from services "directed towards or … likely to be accessed by" people under 18 ([Google Cloud terms](https://cloud.google.com/terms/service-terms?hl=en), [Gemini API terms](https://aistudio.google.com/docs/terms)) [F]. OpenAI and Anthropic allow such use with safeguards.

5. **Prediction alone does not improve outcomes; action sometimes does.** The evidence is mixed and includes large null results (section 3). Build around a follow-up workflow with recorded outcomes. Start with transparent rules, not machine learning [I].

6. **Time on page should not be a headline metric.** Findings change with the estimation method, and LMS logs add little once grades exist (section 3.2). Attendance, missed homework, scores and payment status come first.

7. **Parents need to be a first-class user.** Parent messaging has some of the better causal evidence, and the law routes consent for minors' data through parents. The vision has no parent role.

8. **A government program creates an integration opportunity.** Under "2+6", a language center receives subsidies only if its daily attendance system is integrated with the state platform yonda.uz ([Resolution 632](https://lex.uz/uz/docs/-7759309)) [F]. Serving that may matter more to an owner than AI [I].

9. **Universities are a separate, later market.** HEMIS is the national core system, and a state center is the "single integrator" ([PF-58](https://lex.uz/uz/docs/-8129755)) [F].

10. **Do not sell raw metered AI.** Include a visible allowance, then prepaid packs with a hard stop. In a vendor survey, 49% of small businesses that paid for AI got a bill higher than expected ([Pax8](https://www.pax8.com/en-us/?p=64797)) [V].

**Time-sensitive:** the Learning Centers Forum runs **11–13 December 2026** in Tashkent, with nearly 1,000 centers registered. Registration has closed, so access would need a contact ([forum site](https://markazlarforumi.uz/)) [F].

### Conflicts with the current vision

| Vision document | Conflict | Suggested change |
|---|---|---|
| 05: student memory used for "анализ личности" | Contradicts the no-profiling rule; may touch "special" data (private life, mental health) under Art. 25 | Delete it; store only dated observations and learning facts |
| 01, 08: time spent is central | Weak, unstable signal | Secondary context, never a score |
| 02: platform admin can read all organizations' data and edit important data | Concentrates breach and trust risk | No default access; time-limited, logged support access approved by the client |
| 08: teachers, parents and managers are alerted to a student's negative feedback | Conflicts with promised anonymity; may deter feedback | Separate anonymous feedback from identified requests for help |
| project_details: Telegram can be obtained from a phone number | Bots cannot start a conversation | The user presses Start, through a QR code or link |
| 05: rely on the agent's competence to check material | I found no evidence that this is safe in Uzbek | Named sources and teacher approval |
| 05: text only; the new brief adds recordings | Feasible, but costly and consent-heavy | Paid pilot, not a base feature |
| 02: no parent role; accountant and administrator only "possible" | Local rivals serve these users every day | Add them as role templates |

---

## 1. Uzbekistan market

### 1.1 Market size: sources disagree

| Figure | What it counts | Source |
|---|---|---|
| More than 38,000 | Private learning centers, after tripling (Feb 2026) | [Yuz.uz](https://yuz.uz/uz/news/-oquv-markazlari-uyushmasini-tashkil-qilinadi) [F: reported figure] |
| 9,060 | All business entities in education, 1 July 2026 | [Statistics committee](https://stat.uz/en/press-center/news-of-committee/69399-zbekistonda-talim-so-asidagi-tadbirkorlik-subektlari-soni-9-mingtaga-etdi-4) [F-abs] |
| About 10,000 companies, 3,000 of them potential clients | Modme's 2023 estimate | [Spot](https://www.spot.uz/ru/2023/03/07/modme-crm/) [V] |
| 576+ centers, 8,436+ students | "2+6" participants, undated | [2plus6.uz](https://2plus6.uz/) [V] |

The gap may reflect sole traders, branches or notifications versus legal entities; I could not confirm this. **Plan on 3,000–10,000, not 38,000** [I]. I found no reliable total for students or market revenue.

Policy is favorable. On 3 December 2026 Spot reported presidential plans for land and buildings at a 30% auction discount and partial loan-interest cover, aiming to train 300,000 young people a year in IT and languages. The resolution was still to be adopted ([Spot](https://www.spot.uz/oz/2026/12/03/learning-centers)) [F].

### 1.2 Products and published prices

Monthly prices unless stated. "Per student" assumes a center at the top of the tier, so most pay more [I].

| Product | Published price (so'm) | Approx. per student | Notable features [V] |
|---|---|---|---|
| [Modme](https://modme.uz/uz/prices) | Per 3 months: 1.5M (≤100), 3.12M (≤300), 4.68M (≤1,000), 9M (1,000+) | 5,000 / 3,467 / 1,560 | Leads, finance, payroll, apps, [coins and shop](https://modme.uz/uz/gamification) |
| [Soff CRM](https://soffcrm.uz/prices) | 300k (≤100), 500k (≤300), 800k (≤600), 1M (≤1,000) | 1,667 at 300 | CRM core |
| [LC-UP](https://landing.lc-up.com/) | 200k (≤200), then 1,000–1,200 per student | 1,200 at 300 | **Risk list**, AI homework check, AI speaking, leave reasons, AI connector (MCP) |
| [EduKit](https://edukit.uz/) | Free ≤50; 200k (≤150); 350k (≤300); 900k (≤1,000) | 1,167 at 300 | Four apps, API, MCP connector, XP and leagues |
| [Darslinker](https://darslinker.uz/) | 190k (≤100), 370k (≤250), 670k (≤600), 1.47M (≤1,500) | 1,480 at 250 | CRM and LMS, live quizzes, Telegram messages to parents |
| [JarvisX](https://jarvisx.uz/) | 400k flat, unlimited | varies | Face ID turnstiles, Payme and Click, one database schema per center |
| [UstozCRM](https://ustozcrm.uz/) | From 300k, any size | varies | AI Telegram chatbot for customer questions |
| [Edulog](https://edulog.uz/) | 200k / 450k / 600k | varies | SMS, bot, parent cabinet |
| Edutizim | On request ([directory](https://biznestizim.uz/uz/kategoriyalar/crm/oquv-markaz)) | not published | Not reviewed |
| [AlfaCRM](https://alfacrm.pro/) (Russia) | 2,600 ₽ (≤100 active), 3,900 ₽ (≤200), 5,400 ₽ (≤300) | 18–26 ₽ | Churn and LTV reports, AI call analysis |
| MoyKlass (Russia) | Official price not verified; third-party listings conflict | — | Priced by number of groups ([listing](https://crmindex.ru/products/moyklass)) |

Claimed customers: LC-UP 200+ centers, JarvisX 50+, Modme 330+ in 2023 [V]. Spot reported that UzVC invested $100,000 in Modme for 8%, and that amoCRM's founder became chief adviser with a 10% stake ([Spot](https://www.spot.uz/ru/2023/03/07/modme-crm/)).

### 1.3 Gaps

- **Operations are commoditized.** Leads, schedules, attendance, debts, payroll and parent messages are common.
- **Learning depth is thinner.** On the public pages I read, only LC-UP advertised a student risk score. None described tested accuracy, skill-level mastery or measured results of follow-up. A feature missing from a marketing page may still exist.
- **Cyrillic Uzbek and privacy controls** were rarely a selling point [I].

**Feature check, 8 December 2026 [V].** Main pages and, where separate, price pages only; "not mentioned" does not prove a feature is absent.

| Product | Mainly sells | Analysis of learning | AI |
|---|---|---|---|
| [LC-UP](https://landing.lc-up.com/) | CRM, LMS and apps | Daily risk score; exam quality by teacher. Causes, suggested actions and whether they helped: not mentioned | Homework checking, speaking practice, MCP connector |
| [EduKit](https://edukit.uz/) | Attendance, payments, payroll, parent messages | Not mentioned | MCP connector |
| [Soff CRM](https://soffcrm.uz/) | Student administration, Face ID attendance | Academic reports, no detail | Not mentioned |
| [Modme](https://modme.uz/uz) | Leads, finance, grades, apps | Student ranking table | Not mentioned |

**Switching is the main barrier [I].** A center already runs money and attendance in a CRM. Either replace those functions well, or import from the CRM and sit beside it. EduKit and LC-UP mention connectors, so an add-on is worth testing.

### 1.4 Customer complaints: thin evidence

I found no independent body of reviews by center owners. App-store evidence is sparse and partly off-target:

- LC-UP Student averaged about 3.8 from 27 ratings in the Uzbek App Store. One September 2026 review complains of freezing ([listing](https://apps.apple.com/uz/app/id6642658870)) [F].
- InTalim, which appears to serve driving-school students, had about 4.1 from 645 ratings. Recent reviews cite slow images, repeated logins, poor Russian translation, **wrongly recorded absences** and losing access after the course ([listing](https://apps.apple.com/uz/app/id6504232456)) [F].

Vendors themselves name scattered payment records, scattered branch data and noticing departures too late as the main problems ([Darslinker](https://darslinker.uz/), [Soff](https://soffcrm.uz/blog/oquv-markaz-filiallarini-qanday-boshqarish-kerak)) [V].

**A risk score built on wrong attendance will damage trust, so students and parents need a correction path** [I].

### 1.5 The "2+6" subsidy and Face ID

Resolution 632 of 8 October 2025 supports language students aged 14–30. The student pays for two months. The state then covers part of the cost for up to six more, in proportion to attendance, for up to 20,000 people a year. Eligible centers must integrate daily electronic attendance with the platform ([text](https://lex.uz/uz/docs/-7759309)) [F]. The program site adds a 70% attendance minimum, confirmed by Face ID ([2plus6.uz](https://2plus6.uz/)) [F].

I found no public integration specification. If you store face data yourself, it must stay in Uzbekistan and the database must be registered (section 4.1). **Prefer to receive only the attendance result from an external device or platform** [I].

### 1.6 Universities and HEMIS

- Enrolment was 1,625,529 in 2025/26, in a report based on HEMIS data ([quality agency](https://nqaae.uz/uploads/structure_inside/55c8b5464bad65304985504a602c79fa.pdf)) [F].
- Private universities must have a system that manages teaching, research and administration, and must integrate it with HEMIS ([Resolution 403, point 3](https://lex.uz/uz/docs/-7609624)) [F].
- The Digital Education and AI Development Center is the single integrator for creating information systems and introducing AI in higher, vocational and secondary specialized education ([PF-58, annex 2, point 5](https://lex.uz/uz/docs/-8129755)) [F].
- HEMIS already has resources, assignments and tests, and no public API description, according to a local developer ([Avada, Oct 2026](https://avada.uz/en/qollanma/lms-hemis)) [V].
- HEMIS keeps absorbing functions. The June 2026 update added thesis-defense protocols, contract tracking and activity ratings ([Ta'lim xabarlari](https://talimxabarlari.uz/73818/)) [F].

**Implication [I]:** use university contacts for a research pilot or a single faculty. Do not compete with HEMIS as the system of record, and do not let its requirements shape the first release.

---

## 2. Worldwide solutions

### 2.1 What worked, what failed, and why

| Case | Result | Lesson [I] |
|---|---|---|
| **MAAPS advising / Georgia State** | A trial at 11 universities (10,037 students) found no overall effect on graduation or persistence after six years. Georgia State, the only one to run it for all six years, showed +7 points in graduation (68% vs 61%) in a subsample analysis ([Ithaka S+R](https://sr.ithaka.org/publications/maaps-advising-experiment-evaluation-6-years)) [F] | Sustained human follow-up may matter more than the alert |
| **Purdue Course Signals** | A claimed 21% graduation gain was challenged: students who stay longer simply take more Signals courses ([THE](https://www.timeshighereducation.com/news/student-retention-software-comes-under-microscope/2008904.article), [EDUCAUSE](https://er.educause.edu/blogs/2013/11/what-the-course-signals-kerfuffle-is-about-and-what-it-means-to-you)) [F-abs] | Never claim retention gains from simple user vs non-user comparisons |
| **Wisconsin DEWS** | Ranked risk well, but any graduation effect was small and could be zero ([Perdomo et al.](https://arxiv.org/abs/2304.06205)). Of students predicted not to graduate on time, 74% did. False alarms were more common for Black and Hispanic students, and many administrators had little training ([The Markup](https://themarkup.org/machine-learning/2023/04/27/false-alarm-how-wisconsin-uses-race-and-income-to-label-students-high-risk)) [F] | Publish false-alarm rates; exclude demographic inputs; train users |
| **inBloom** | Announced closure in 2014 after about $100M in backing, as parents and districts objected to its handling of student data ([EdWeek](https://www.edweek.org/technology/inbloom-to-shut-down-amid-growing-data-privacy-concerns/2014/04), [later review](https://www.edweek.org/technology/autopsy-of-inbloom-sparks-old-debates-about-sharing-student-data/2017/02)) [F-abs] | Show parents a benefit, limits and deletion before collecting data |
| **AllHere / "Ed" in Los Angeles** | The district had spent about $3M of a $6M commitment when the vendor collapsed. The founder was charged with fraud; a former employee alleged poor data practices ([EdWeek Market Brief](https://marketbrief.edweek.org/regulation-policy/allhere-founder-faked-financial-consultant-emails-defrauded-investors-federal-prosecutors-allege/2024/11), [The 74](https://www.the74million.org/article/chatbot-los-angeles-whistleblower-allhere-ai/)) [F-abs; charges and allegations] | Narrow, working functions beat a broad AI promise |
| **Knewton** | Raised over $180M on adaptive-learning promises; its assets went to Wiley ([Inside Higher Ed](https://www.insidehighered.com/blogs/just-visiting/knewton-gone-larger-threat-remains)) [F-abs] | Overclaiming costs credibility |
| **Canvas breach, 2026** | Both attacks used one Free-for-Teacher account; the company cites a support-ticket vulnerability. Usernames, emails, enrolment data and messages were involved, and the free product was discontinued ([Instructure](https://www.instructure.com/incident_update)) [F: company account] | Isolate trial tenants and support tools; minimize stored messages and notes |

AI tutors show both directions:

- In Turkey, open GPT access raised practice scores 48% but **lowered later unaided exam scores 17%**. A guarded tutor largely avoided the harm ([PNAS](https://ideas.repec.org/a/nas/journl/v122y2025pe2422633122.html)) [F-abs].
- In Nigeria, a six-week after-school program reported +0.24 SD in English ([World Bank](https://openknowledge.worldbank.org/entities/publication/15e1ff08-15ae-4f7a-b2a8-d146e6c113ee/full)) [F-abs].
- Across 19 universities, AI designed by instructors raised exam results by 0.26–0.32 SD. Engagement and satisfaction did not change significantly ([preprint](https://arxiv.org/abs/2611.19099)) [F].

The pattern: teacher control and guardrails help; answer-giving chat can harm [I].

### 2.2 How the open-source systems are built

**Moodle**

- Permissions are *capabilities* grouped into roles. Contexts form a tree (system, category, course, activity), and roles can be overridden lower down. Code should check a capability, not a role name ([access API](https://moodledev.io/docs/5.1/apis/subsystems/access)) [F].
- The standard log is one wide event table: event name, action, target, object, context, user, related user, course, time, origin, IP, and the real user when someone is logged in as another ([schema](https://raw.githubusercontent.com/moodle/moodle/main/public/admin/tool/log/store/standard/db/install.xml)) [F].
- Its dropout model predicts "no student activity in the last quarter of the course". It trains on finished courses, needs dates, sections and enough online activity, and is not designed for rolling enrolment ([docs](https://docs.moodle.org/en/Students_at_risk_of_dropping_out)) [F]. **That is a poor fit for centers with rolling groups** [I].

**Canvas**

- Fixed base role types (student, teacher, TA, designer, observer, account admin) with custom roles built on them ([role.rb](https://github.com/instructure/canvas-lms/blob/master/app/models/role.rb)). Accounts can enable, disable or lock a permission for themselves or their descendants ([role_override.rb](https://github.com/instructure/canvas-lms/blob/master/app/models/role_override.rb)) [F].
- Roles belong to a root account [F: same code]. Customer data is separated by database sharding, according to a search extract of Instructure's 2022 architecture overview (the PDF is no longer online) [F-abs]. The [Switchman](https://github.com/instructure/switchman) sharding library is in the [Gemfile](https://github.com/instructure/canvas-lms/blob/master/Gemfile.d/app.rb) [F].

**Open edX Aspects**

- Pipeline: tracking logs → xAPI statements → Ralph or Vector → ClickHouse → Superset ([overview](https://docs.openedx.org/projects/openedx-aspects/en/latest/technical_documentation/concepts/aspects_overview.html)) [F].
- "At risk" is a **plain rule**: enrolled, has started, has not passed, and no visit for seven days ([source](https://github.com/openedx/openedx-aspects/blob/main/docs/reference/learner_groups_dashboard.rst)) [F].
- Most events use an anonymous ID. Personal details sit in separate tables that can be disabled, and are removed when an account is retired ([ADR 9](https://github.com/openedx/openedx-aspects/blob/main/docs/technical_documentation/decisions/0009_pii.rst)) [F].

### 2.3 Standards

| Standard | Purpose | Recommendation [I] |
|---|---|---|
| [xAPI](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI-Data.md) | Immutable actor–verb–object statements; corrections by "voiding"; opaque account IDs allowed | Borrow the structure; add export later |
| [Caliper 1.2](https://www.imsglobal.org/spec/caliper/v1p2) | Education events with controlled vocabularies in 15 profiles | Use its vocabulary to name events |
| [LTI 1.3](https://www.imsglobal.org/spec/lti/v1p3) | Secure tool launch; one registration can have many deployments | Only when universities need it |
| [OneRoster 1.2](https://www.1edtech.org/standards/oneroster) | Rosters, courses, enrolments and grades by CSV or REST | A guide for import fields; centers will probably send Excel |

I found no sign that local centers ask for these standards.

### 2.4 Suggested technical shape [I]

- **Tenancy:** one PostgreSQL database, a tenant ID on every row, and row-level security. Keep a routing layer so a large client can move to its own database. Avoid a server per client at the start.
- **Identity:** one person, many memberships. A user can teach at one center and study at another.
- **Roles:** this answers the vision's open question. Use fixed permissions, ready role templates, and a scope (organization, branch, department, group, own students). Let owners copy a template and switch permissions. Do not start with a free-form role designer.
- **Core records:** person, guardian link, membership, course, group, enrolment (start, pause, end, **leave reason**), session, attendance, assignment, attempt, score, observation, payment status, risk flag, intervention, outcome, consent.
- **Events:** append-only, with version, event time, received time, source, actor and tenant. Record corrections as new events. Keep operational facts in normal tables.
- **Data quality:** distinguish "absent", "not marked" and "class cancelled". Missing data is not a zero.

---

## 3. Evidence

### 3.1 Do these features improve outcomes?

| Feature | Best evidence found | Verdict [I] |
|---|---|---|
| **Early warning with a response process** | 73 US high schools, randomized: chronic absence 10% vs 14%; course failure 21% vs 26%. No significant effect on low GPA, suspensions or credits. Few schools implemented it fully ([IES](https://ies.ed.gov/use-work/resource-library/report/impact-study/getting-students-track-graduation-impacts-early-warning-intervention-and-monitoring-system-after-one)) [F-abs]. MAAPS: null overall [F]. A university retention pilot: low effect size ([Dawson et al.](https://rfos.fon.bg.ac.rs/handle/123456789/1727)) [F-abs] | Promising, but depends on action |
| **Parent messaging** | 22 US schools: course failures −27%, class attendance +12%, **no detectable effect on state test scores** ([Bergman & Chan](https://jhr.uwpress.org/content/early/2019/07/02/jhr.56.1.1118-9837R1)) [F]. An earlier draft disclosed that one author had been paid by the LMS company. Chile: maths +0.09 SD; +4.7 points meeting the attendance rule ([NBER 28581](https://nber.org/papers/w28581)) [F] | Good value; modest learning effect |
| **Quizzes** | 222 classroom studies, over 48,000 students, g ≈ 0.50 ([Yang et al.](https://scholars.hkbu.edu.hk/en/publications/testing-quizzing-boosts-classroom-learning-a-systematic-and-meta-/)) [F-abs] | Strong for quizzing itself |
| **AI-generated quizzes** | 258 medical students: AI items were about 5.6 times faster to produce. Scores on them were slightly lower (d = 0.22, not significant by intention to treat; d = 0.36 per protocol) ([trial](https://pubmed.ncbi.nlm.nih.gov/42304363/)) [F-abs]. I found no trial of AI practice quizzes on later exams, and none in Uzbek | Saves time; learning benefit unproven |
| **AI grading** | A synthesis found generally moderate to good agreement with humans ([synthesis](https://www.researchgate.net/publication/398766141_Agreement_Between_Large_Language_Models_and_Human_Raters_in_Essay_Scoring_A_Research_Synthesis)). One study of open models found only 0.20 weighted kappa on grammar, scoring too harshly ([ICCS 2026](https://www.iccs-meeting.org/archive/iccs2026/papers/167890509.pdf)) [F-abs]. These measure agreement, not learning | Draft only; a teacher confirms |
| **AI-assisted feedback** | 354 students: when assistants could edit AI suggestions, revisions were significantly better than with human-only feedback. The abstract gives no effect size ([preprint](https://arxiv.org/abs/2602.16820)) [F] | Supports a human-approval design |
| **Gamification** | Meta-analysis: cognitive g = 0.49, motivation 0.36, behavior 0.25. The last two were less stable ([Sailer & Homner](https://link.springer.com/article/10.1007/s10648-019-09498-w)) [F-abs] | Mildly positive; design matters |
| **Streaks** | About 60,000 pupils in Peru: streak messages increased use and beat no message on maths among about 1,500 tested. They were **not significantly better than the other messages** on learning ([NBER 34173](https://www.nber.org/papers/w34173)) [F] | A good reminder may be enough |

None of these studies covers Uzbek private centers. Effects may not transfer.

### 3.2 Which signals predict failure or leaving?

| Signal | Evidence | Use [I] |
|---|---|---|
| Recent grades, failed work | Low or failing grades were the most accurate single-time flags in a review of 110 dropout flags ([Bowers et al.](https://academiccommons.columbia.edu/doi/10.7916/D86W9N4X)) [F-abs] | Core |
| Attendance | Correlation of 0.44 with course grades over 69 studies. Compulsory attendance had only a small effect, d = 0.21 ([Credé et al.](https://journals.sagepub.com/doi/10.3102/0034654310362998)) [F-abs] | Core; a marker, not necessarily the cause |
| Late or missing homework | Part of the alerts in the Bergman trial, but not isolated as a predictor there | Core, to be checked on your data |
| Late payment | A thesis ranks tuition status among the top predictors of university dropout ([RIT](https://repository.rit.edu/cgi/viewcontent.cgi?article=13305&context=theses)) [F-abs] | For *leaving* risk, never *learning* risk |
| LMS clicks | 17 Moodle courses, 4,989 students: results varied strongly and models did not transfer well. LMS data had little value for early intervention or once interim grades were included ([Conijn et al.](https://research.tue.nl/en/publications/predicting-student-performance-from-lms-data-a-comparison-of-17-b/)) [F-abs] | Minor; compare within the same course only |
| Time on page | Study results depend on how time is estimated ([Kovanović et al.](https://digital.library.adelaide.edu.au/items/277d3daa-8658-4e24-aaa2-627873ca080e)) [F-abs] | Weak context only |

**Time on page in practice [I].** An open tab is not study, offline work is invisible, and long time can mean effort or confusion. If you collect it, count only active use with an idle cut-off, and label it "approximate activity". Prefer "opened", "finished", "attempted" and "returned after a mistake". Login and logout times add little.

I found no rigorous study of churn in private tutoring or language centers. Your own leave-reason data would therefore be valuable.

### 3.3 What this means for the risk feature [I]

1. **Keep two risks apart:** failing to learn, and leaving the center. Causes and actions differ.
2. **Start with visible rules,** such as two absences in a row, two missed tasks, or a clear fall against the student's own baseline. Show the facts behind each flag.
3. **Expect false alarms.** Illustration: if 10% of students will leave, and a flag catches 70% of them while wrongly flagging 15% of the rest, only about 34% of flagged students would have left.
4. **Do not train a model per center.** A 300-student center losing 5% a month has about 15 departures a month, too few for a stable complex model.
5. **Say "possible reasons to check", not "the reason".** The system sees associations. Teachers and students supply causes.
6. **Record the action and result:** who contacted whom, what was agreed, what happened after two and four weeks.
7. **Test honestly.** Roll out to groups in random order where possible. Measure continued attendance, paid renewal and scores.

---

## 4. Feasibility

### 4.1 Personal data law

Main text: [Law ZRU-547](https://lex.uz/ru/docs/4396428), current edition. The Uzbek text is official; the 2026 changes in Russian are marked as an unofficial translation. The "Rule" column is [F]; the "Effect" column is [I].

| Topic | Rule | Effect |
|---|---|---|
| **Personal data** (Art. 4) | Information relating to a specific person *or making identification possible* | Broad |
| **Anonymized data** (Art. 16) | Only when it becomes **impossible** to determine whose data it is | Usage metrics under a pseudonymous ID remain personal data while you or the center hold the key. Group totals can fall outside if groups are not tiny |
| **Legal basis** (Art. 18) | Consent, contract, legal duty or legitimate interests, among others | Core teaching may rest on contract; get separate consent for AI and recordings |
| **Minors** (Art. 21) | Parents or guardians give consent **in writing, including as an electronic document** | Build a guardian consent flow. Ask a lawyer whether a Telegram button qualifies |
| **Automated decisions** (Art. 24) | Right not to face solely automated decisions with legal consequences, with exceptions. Where made, they must be explained, and objections answered within ten days | Never let a score expel, demote or reprice a student |
| **Special data** (Art. 25) | Includes health, mental health and private life; generally prohibited, with exceptions such as written consent | Limit free-text teacher notes; no diagnoses or personality labels |
| **Biometrics** (Art. 20, 26, 27-1) | Consent to use for identification, storage in Uzbekistan, database registration | Avoid storing face data or voiceprints |
| **Localization** (Art. 27-1) | Only biometric, genetic and telecom-operator user data must stay. Other data may go abroad if the country is listed, **or** approved contract terms or corporate rules apply, **or** listed standards are met | EU hosting is now possible in principle |
| **Registration** (Art. 20) | Applies to databases that must be kept in Uzbekistan | An ordinary LMS database appears to fall outside it |

**Country list.** [Resolution 415 of 29 July 2026](https://lex.uz/ru/docs/8369688) includes most EU states, the UK, Japan, Singapore and Russia. A footnote limits the USA to companies working under the EU-US Data Privacy Framework. Kazakhstan is not listed. A leak found during cross-border transfer must be reported within 24 hours [F].

**Pending rule.** A draft covers transfers to places *not* on the list. Consent alone would not be enough; a safeguard such as standard clauses or a SOC 2 Type II report would also be needed. Systematic transfer of minors' data would count as high-risk and need extra safeguards. EU standard clauses would be accepted with a national addendum. Comments were open until 30 November 2026 ([Spot](https://www.spot.uz/ru/2026/11/25/personal-data/)) [F: press report; I could not open the draft].

**AI law.** [ZRU-1115 of 21 January 2026](https://lex.uz/ru/docs/8011377) forbids relying solely on AI conclusions in legally significant decisions that affect rights and freedoms. Illegal processing of personal data with AI carries a fine of 50–100 base units, plus confiscation [F]. "Humans remain the judges" is therefore a legal safeguard as well as a principle.

### 4.2 Effect on foreign LLM APIs

| Route | Transfer position | Minors |
|---|---|---|
| **Anthropic direct** | Uzbekistan is [supported](https://www.anthropic.com/supported-countries). Customers outside the EEA, UK and Switzerland contract with the US company ([terms](https://www.anthropic.com/legal/commercial-terms)) [F]. One November 2026 check found it **not** on the Framework list ([third party](https://sonomos.ai/blog/anthropic-openai-google-dpf-sccs-2026/)); [another site](https://companyscope.io/vendors/anthropic) says it is. Unresolved | Allowed with safeguards, AI disclosure and legal compliance ([guidelines](https://support.claude.com/en/articles/9307344-responsible-use-of-anthropic-s-models-guidelines-for-organizations-serving-minors)) [F] |
| **OpenAI direct** | The same third-party check found it not on the list. I did not check country support | Allowed with safeguards. For children under 13, or below the local digital-consent age, zero data retention must be in place first ([guidance](https://developers.openai.com/api/docs/guides/safety-checks/under-18-api-guidance)) [F-abs] |
| **Google Gemini** | Uzbekistan is [supported](https://aistudio.google.com/docs/available-regions), and Google says it is [certified](https://policies.google.com/privacy/frameworks) [F] | **Barred** where under-18s are likely users [F] |
| **Claude on AWS, EU region** | AWS says it is [certified](https://aws.amazon.com/blogs/security/aws-welcomes-new-trans-atlantic-data-privacy-framework); [regional endpoints](https://claude.com/regional-compliance) keep processing in region [F-abs]. Check each model's regions | Confirm which safeguards apply |
| **Self-hosted open model** | Data can stay local | Your responsibility; more operations work |

If a US provider is outside the Framework, the transfer probably needs another legal route, such as approved contract terms [I].

**Recommended approach [I]:** send no names, phone numbers, Telegram IDs or free-text notes. Replace IDs for each request. Use a provider layer so models can change. Favor an EU regional route. Treat pseudonymized prompts as personal data anyway. Ask Google in writing whether teacher-only tools are allowed in a product that minors also use.

### 4.3 Uzbek quality

**Text.** [UzLiB](https://github.com/tahrirchi/uzlib/blob/main/LEADERBOARD.md) tests Uzbek word choice and meaning with multiple-choice questions [F]:

| Model | Score |
|---|---|
| Gemini 4 Carbon | 0.852 |
| Gemini 4 Hydrogen | 0.823 |
| GPT-6 Luna | 0.809 |
| Claude Sonnet 5.5 | 0.781 |
| Claude Opus 5.5 | 0.774 |
| "Human voters" baseline | 0.589 |

GPT-6 Luna is cheap and usable for minors with safeguards, so it is a sensible first candidate [I]. Its "fill in" score was only 0.577. **The benchmark uses Latin script and does not test grading, teaching, Cyrillic or mixed Uzbek–Russian text.** You need your own test set.

**Speech to text.** Word error rate, lower is better. Rows from different sources are not directly comparable:

| System | Read speech (FLEURS) | Other speech | Source |
|---|---|---|---|
| Whisper large-v3 | 105.4% | 120.6% in the wild | [GigaAM paper](https://arxiv.org/html/2607.10371v1) [F: authors' own test] |
| GigaAM Multilingual (open) | 7.3% | 12.7% in the wild | same |
| GigaAM-large, untuned | 6.7% | 14.4% on podcasts, interviews, vlogs | [community test, 2 hours of audio](https://huggingface.co/datasets/rustam1221/uzbek-asr-benchmark-spontaneous) [F] |
| Google Chirp 3 | 7.6% | 10.0% on Common Voice | [Tembra test, Nov 2026](https://huggingface.co/TembraAIPlatform/tembra-asr-low-resource) [V: competitor] |
| ElevenLabs Scribe v2 | 11.6% | 13.8% on Common Voice | same [V] |

Standard Whisper is unusable for Uzbek. GigaAM's [repository](https://github.com/salute-developers/GigaAM) is MIT-licensed, so self-hosting is realistic [F for the license]. It appears to come from a Sber team, so check sanctions and partner policy [I]. No test I found covers noisy classrooms, children, several speakers, or English taught through Uzbek. Expect worse results there [I].

**Recordings [I]:** start with teacher-only audio from a close microphone, with consent, editable transcripts, and deletion of audio after processing. Do not infer emotion, engagement or personality from voice.

### 4.4 AI cost per student

**Official list prices per million tokens, input / output [F]:**

- [GPT-6 Luna](https://developers.openai.com/api/docs/pricing): $0.10 / $0.50
- [Claude Haiku 5.5](https://platform.claude.com/docs/en/about-claude/pricing): $0.10 / $0.50 for prompts up to 100,000 tokens
- [Claude Sonnet 5.5](https://platform.claude.com/docs/en/about-claude/pricing): $2 / $10
- [Gemini 4 Hydrogen](https://aistudio.google.com/docs/pricing): $1.50 / $7.50 (comparison only)

**Transcription [F]:** [Scribe v2](https://elevenlabs.io/pricing/api) $0.20 an hour; [gpt-transcribe](https://developers.openai.com/api/docs/pricing) $0.0045 a minute (Uzbek quality not verified).

**Assumptions, all mine:**

- 12 lessons a month, groups of 12.
- Per student: 12 homework checks (2,500 tokens in, 500 out each) and 4 weekly summaries (3,000 in, 400 out each).
- Per group: 12 quizzes (10,000 in, 3,000 out each), shared by 12 students.
- Everything doubled for Uzbek tokenization and retries.
- **Total: 104,000 tokens in and 21,200 out per student per month.**
- The high case triples output, to allow for reasoning tokens.
- Excluded: images, chat tutor, tax, batch and cache discounts.

| Item | USD per student per month | So'm |
|---|---|---|
| Text AI, GPT-6 Luna or Haiku 5.5 | $0.02 – $0.04 | 250 – 510 |
| Text AI, Gemini 4 Hydrogen | $0.32 – $0.63 | 3,800 – 7,600 |
| Text AI, Sonnet 5.5 | $0.42 – $0.84 | 5,100 – 10,200 |
| Transcribing every 90-minute lesson (18 hours per group, 1.5 per student), Scribe v2 | +$0.30 | +3,600 |
| Same, gpt-transcribe | +$0.41 | +4,900 |
| *For comparison: LC-UP's whole product at 300 students* | *$0.10* | *1,200* |

**Reading [I]:**

- Small models make text AI cheap enough to include in the base plan.
- Premium models need a paid tier or narrow use.
- For 300 students, transcribing everything costs about $90 a month, three times LC-UP's roughly $30 subscription.
- Groups of 6 double the per-student recording cost.
- An open-ended AI tutor has no natural limit, so it needs its own cap.

### 4.5 Telegram

| Constraint | Detail |
|---|---|
| Starting a chat | "Bots can't start conversations with users"; the user must message first or add the bot to a group ([Bots](https://core.telegram.org/bots)) [F] |
| Linking an account | Deep-link parameters hold up to 64 characters ([Features](https://core.telegram.org/bots/features)) [F]. Use a short-lived, single-use token [I] |
| Speed | About 1 message a second per chat, 20 a minute per group, 30 a second in bulk. The paid 1,000 a second needs 100,000 Stars and 100,000 monthly users ([FAQ](https://core.telegram.org/bots/faq)) [F]. Queue messages: 10,000 parents take at least 5.5 minutes [I] |
| Gateway codes | $0.01 per delivered code; undelivered codes are refunded ([Gateway](https://core.telegram.org/gateway)). Codes of 4–8 digits; lifetime 30–3,600 seconds ([API](https://core.telegram.org/gateway/api)) [F]. Plan on it for login codes, not as a replacement for bot notifications [I] |
| Privacy | A privacy policy is required, with minimal collection and encryption at rest. Collecting data to build AI datasets is prohibited, except data users submit directly with explicit, revocable consent ([terms](https://telegram.org/tos/bot-developers)) [F] |
| Selling inside Telegram | Digital goods and services must be sold for Telegram Stars (same terms) [F]. Take subscription payments on your website, and get advice on course fees [I] |

Keep SMS or email as a fallback. Send a short notice with a login link, not grades or sensitive notes, especially to groups [I].

### 4.6 Payments

| Provider | What the docs show |
|---|---|
| **Payme** | The Subscribe API can store a card as a reusable token, with SMS verification ([cards.create](https://developer.help.paycom.uz/metody-subscribe-api/cards.create), [methods](https://developer.help.paycom.uz/metody-subscribe-api/)). The docs **recommend asking for a PIN before each payment with a saved token** ([protocol](https://developer.help.paycom.uz/protokol-subscribe-api)) [F]. Ask whether unattended monthly charges are allowed |
| **Click** | Search extracts of the official docs describe card tokens, including one-time tokens, and payment with a token ([Merchant API](https://docs.click.uz/merchant-api/requests)) [F-abs; the page itself did not load for me] |
| **Uzum** | Checkout covers card payments, card binding, refunds and fiscal receipts ([developer portal](https://developer.uzumbank.uz/en/)) [F]. I found no explicit recurring-charge specification |

I could not find commission rates in official sources. Contract terms, more than code, will decide whether automatic billing works [I].

**Suggestion [I]:** begin with prepaid 1, 3, 6 and 12-month invoices, paid by bank transfer or payment link. Local vendors already sell multi-month plans. Add saved-card renewal later. Keep *your* subscription billing separate from *the center's* collection of student fees; holding other people's fees may raise licensing questions.

---

## 5. Pricing

### 5.1 How comparable products charge

| Model | Examples |
|---|---|
| Student bands | Modme, Soff, EduKit, Darslinker (section 1.2) |
| Per student | LC-UP above 200 students |
| Active students only | AlfaCRM: attended in the last 30 days ([pricing](https://alfacrm.pro/)) |
| Flat, unlimited | JarvisX, UstozCRM |
| Monthly active users plus **included AI credits** | [TalentLMS](https://www.talentlms.com/prices): from $119 (5,000 credits once), $229 (10,000 a month), $449 (15,000 a month) |
| Per teacher | [MagicSchool](https://www.magicschool.ai/pricing): free tier; Plus $12.99 a month, or $8.33 billed yearly, with unlimited generations |
| Shared credit pool by action | [Docebo](https://help.docebo.com/hc/en-us/articles/31318530800786): 1 credit per data call, 48 per minute of AI video [F-abs] |

### 5.2 Evidence on metered AI pricing

- **Surprise bills are common.** 49% of small businesses that paid for AI in the past year had at least one higher-than-expected charge, and usage-based charges were the hardest to forecast ([Pax8](https://www.pax8.com/en-us/?p=64797)) [V: the company sells software].
- **Flat rates are sticky.** Customers who chose a flat rate although pay-per-use was cheaper did not leave significantly more often. Customers who made the opposite mistake did ([Lambrecht & Skiera, 2006](https://www.anderson.ucla.edu/documents/areas/fac/marketing/paying_too_much.pdf)) [F; internet-access tariffs, not AI].
- **Poorly explained changes backfire.** Cursor apologized and offered refunds for unexpected charges after moving to usage-based limits ([Cursor](https://cursor.com/blog/june-2025-pricing)) [F-abs].
- **Counter-evidence:** a search extract reported an enterprise survey (Futurum, first half of 2026) in which 43% preferred consumption pricing. I did not trace it to the original.

I found no controlled study of metered AI pricing among small education businesses.

### 5.3 Suggested pricing test [I]

1. **Base:** bands by active students, with rule-based risk flags, the follow-up workflow, parent Telegram messages and a small AI allowance.
2. **Plus:** a higher fixed price with more AI homework checks, quizzes and weekly summaries.
3. **Recordings:** prepaid hours.
4. **Units owners understand:** "300 homework checks" or "20 lesson hours", never tokens.
5. **Hard stop by default.** Warn at 50, 80 and 100%, allow caps per branch and teacher, and keep core functions running when credits end.
6. **No visible "service fee" on top of AI cost.** It invites comparison with raw API prices. Put the margin into packs priced in so'm. Your AI costs are in dollars, so keep a currency buffer.

Test a price close to local CRMs, then a premium. A price well above 1,200–3,500 so'm per student needs proof of retained revenue. Illustration: if a student pays 400,000 so'm a month (an assumed figure to verify), keeping one extra student covers a 360,000 so'm subscription. **That is the sales argument to test, and it must be measured, not assumed.**

### 5.4 Suggested first release [I]

**Include:** attendance, homework and scores; Excel import; parent and student Telegram linking; transparent risk rules; contact tasks with an outcome log; leave reasons; AI quizzes and homework feedback that a teacher approves.

**Defer:** long-term student "memory", routine lesson recording, complex learning paths, a custom role designer, streaks, machine-learning prediction, HEMIS.

Run it with 3–5 centers for about three months before building more.

---

## 6. Questions for real center owners

**Current system**

1. What do you use now, what do you pay, and what would stop you switching?
2. What is still done in Excel, on paper or in Telegram? Can you show me?
3. Would you replace your CRM, or only add to it? Can you export your data?

**Students leaving**

4. How many active students did you have three months ago, and how many of those still pay?
5. Think of the last five who left. When did you first notice, and what was the real reason?
6. Who contacts a student after an absence, how soon, and is the result recorded?
7. If I gave you 15 names every Monday, who would call them? How many false alarms would you accept?
8. Have you used a "red list" such as LC-UP's? Did it change anything?

**Teaching data**

9. How often is attendance wrong or entered late? How is homework given and checked?
10. Do different teachers' scores mean the same thing?
11. Will teachers spend two more minutes per lesson on notes? What would make them refuse?

**Parents, privacy and recordings**

12. What share of students are under 18? How do you get parental consent today?
13. What do parents want to receive, how often, and in which language and script?
14. Would teachers, parents and students accept lesson recording? Who should have access?

**Programs and devices**

15. Are you in "2+6"? How does attendance reach yonda.uz, and what is painful about it?
16. Do you use Face ID? Who stores the face data?

**Money**

17. What does a student pay per month, and what does it cost to win a new one?
18. Do you prefer to pay for 1, 3 or 12 months? By bank transfer, Payme, Click or Uzum?
19. Would you choose a fixed plan with 300 AI checks, or a cheaper plan where you pay per use? (Show two real offers.)
20. Will you pay for a three-month pilot now? If not, what is missing?

Interview teachers, administrators, parents and students as well. The owner buys, but they create the data.

## 7. Still unverified

- The actual number of centers, enrolled students and market revenue.
- Accuracy and real use of LC-UP's risk score. Get a demo.
- The official Data Privacy Framework status of Anthropic and OpenAI. The official list did not load for me.
- The final text of the rule on transfers to unlisted countries.
- Whether a Telegram confirmation counts as written parental consent, and whether voice recordings count as biometric data.
- Whether phone numbers held by an LMS could fall under "telecom users". The wording appears aimed at operators' subscribers.
- Payment commissions, and permission for unattended recurring charges.
- The yonda.uz and HEMIS integration specifications.
- AI and speech quality on real Uzbek classroom material, in both scripts.
- The full texts behind every [F-abs] item.
