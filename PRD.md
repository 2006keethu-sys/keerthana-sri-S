# PRD: AI Powered Competitive Exam Preparation Platform

**Version:** 0.1 (draft) | **Date:** 15 December 2026 | **Owner:** TBD
**Working assumption:** India; first launch for one exam family (SSC CGL), then Banking and UPSC.

## 1. Problem
Aspirants split their study across video apps, PDF books, test series and news sites. Nothing connects what they watched and read to what they get wrong, so they cannot tell what to study next.

## 2. Goals and non-goals
**Goals**
- One place for lectures, books, mock tests and current affairs.
- An AI tutor that answers from approved content and cites it.
- A daily study plan driven by each learner's weak topics.

**Non-goals for v1:** live classes, descriptive answer grading, offline centres, predicting exam questions or guaranteeing ranks.

## 3. Users
| Persona | Need |
|---|---|
| Full-time aspirant | Structured plan, deep practice, analytics |
| Working professional | 1 to 2 hour daily plan, short revision |
| First-timer / student | Guidance in Hindi or English, affordable access |
| Content team | Upload, review, tag and correct content |

## 4. Features
P0 = launch, P1 = next, P2 = later.

| ID | Feature | Acceptance criteria | Priority |
|---|---|---|---|
| F1 | Sign-up, exam selection, diagnostic test | Plan generated within 1 minute of the diagnostic | P0 |
| F2 | Lecture videos | Resume, speed control, chapters, transcript, adaptive quality | P0 |
| F3 | Digital books | Search, highlight, bookmark, topic links; licensed content only | P0 |
| F4 | Mock tests | Full and sectional tests, timer, negative marking, auto-save, rank and percentile | P0 |
| F5 | Current affairs | Daily digest with source links, monthly compilation, daily quiz; editor approved | P0 |
| F6 | AI doubt solver | Text questions, cited answers, says when it does not know | P0 |
| F7 | Performance analytics | Accuracy, speed and weak areas by topic | P0 |
| F8 | Adaptive study plan | Updates after each test | P1 |
| F9 | AI practice questions | Published only after expert review | P1 |
| F10 | Photo doubts and voice | Read a photographed question | P2 |

## 5. Key user flow
Sign up → choose exam → diagnostic → daily plan → watch or read → topic quiz → ask AI about mistakes → weekly mock → plan updates.

## 6. Non-functional requirements
- **Scale:** 10,000 concurrent test takers at launch, designed to grow to 100,000.
- **Speed:** page load under 2.5 s on 4G; AI first response under 3 s (p95).
- **Reliability:** 99.9% uptime; no lost test answers on disconnect.
- **Languages:** English and Hindi.
- **Access:** Android first, then web and iOS; low-data video mode.

## 7. Privacy, legal and safety
- India's DPDP Rules 2025: most duties (notice, consent, security, breach reporting, erasure, children's data) start on **13 May 2027**. Build them in from day one.
- Users under 18 need verifiable parental consent; no behavioural tracking or targeted ads aimed at children, subject to exemptions that counsel should check.
- Written licences for books, videos and news material. Summarise news in original words.
- Every AI answer has a "Report error" button.

## 8. Success metrics (targets to validate)
| Metric | 6-month target |
|---|---|
| Day-30 retention | 25% |
| Weekly active learners taking a mock or quiz | 50% |
| AI answers rated helpful | 80% |
| Verified factual error rate in AI answers | Under 2% |
| Free to paid conversion | 4% |

## 9. Business model
Free: daily current affairs, limited mocks and AI doubts. Paid: full courses, books, test series and higher AI limits. Pricing to be set after user research.

## 10. Roadmap
| Phase | Duration | Output |
|---|---|---|
| Discovery and licensing | 6 weeks | User interviews, content contracts |
| MVP build | 16 weeks | F1 to F7 for SSC CGL |
| Closed beta | 6 weeks | 500 users, accuracy tuning |
| Public launch | After beta gates pass | Paid plans |
| Expansion | +6 months | Banking, UPSC, F8 to F10 |

## 11. Risks
| Risk | Mitigation |
|---|---|
| Wrong AI answers | Retrieval from approved content, maths checks, expert review |
| Outdated current affairs | Date stamps, daily ingestion, expiry rules |
| Content piracy | DRM, watermarking, signed video links |
| High AI cost | Caching, small model for simple queries, usage limits |
| Exam pattern changes | Patterns stored as configuration, reviewed per notification |

## 12. Open questions
1. Which exam launches first? (SSC CGL assumed.)
2. Create content in-house or license it?
3. Team size and budget?
