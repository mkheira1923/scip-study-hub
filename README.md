# Saviynt Study Hub

**Live site:** https://mkheira1923.github.io/scip-study-hub/

Independent study aid for the Saviynt Certified IGA Professional exam. Updated December 9, 2026, in the existing application.

## December 2026 enhancement

- Current official preparation-guide checklist: nine sections and 44 objectives.
- 118 original, source-linked current-outline practice questions and 118 associated flashcards, including single-choice, multiple-response, True/False and scenario practice. All 44 current objectives have at least one associated question; individual subtopic coverage remains incomplete.
- Earlier six-section bank retained as supplemental material: 204 active earlier questions and 146 earlier flashcards. Six older questions were retired from active practice; they remain in the embedded data for audit.
- Total: 322 active practice questions, 264 flashcards.
- Current practice mock: 70 questions, two hours, all nine current sections represented. This is an **unofficial mix**, not an exact exam weighting or score prediction.
- Mixed current practice, missed-question and unattempted-question review, explanations after quizzes and mocks, randomized option order, existing section-level practice, and preserved local progress.
- Earlier SoD material remains useful supplemental study. The current outline is not exhaustive.
- Original interface, study pages, glossary, and SailPoint bridge retained. Browser title and navigation brand now say Saviynt Study Hub; the green/black theme is inspired by current Saviynt materials, with blue retained for SailPoint comparisons. The existing URL and browser storage keys remain unchanged.

## Official exam guide

[Current SCIP certification page](https://saviynt.com/certification-saviynt-certified-iga-professional)

[2026 edition of the SCIP Exam Preparation Guide](https://saviynt.com/hubfs/Saviynt%20Certified%20IGA%20Professional%20%28SCIP%29%20Exam%20Preparation%20Guide%20-%202026%20Edition%20%284%29.pdf?hsLang=en)

The current publicly linked guide states 70 questions, 120 minutes, a reported score of 0–100 and a minimum score of 70. It lists multiple choice, multiple response, True/False and scenario-based question types. The printed section counts total 83 rather than the stated 70; exact weights have not been inferred. Confirm the guide revision applicable to your own reservation with Saviynt University if uncertain.

## Evidence and limitations

`refresh-2026.json` records the new original questions, source links and objective crosswalk. Official product pages, connector references and the reviewed February 2026 EIC Administration Guide sections support the additions. No private training PDF is newly published. Page locators on administration-guide items refer to that reviewed edition; exact UI paths can vary by release.

The earlier bank is retained but not fully independently revalidated. Version-dependent or insufficiently supported details (including exact native ServiceNow discovery steps, disconnected enrollment details, integration-agent authentication/provisioning flow and recommendation-job setup) are checklist items rather than invented scored answers. No exam dumps are used in the new bank.

## Follow-up enhancements — December 9, 2026

- Added 23 further original source-linked questions and flashcards, covering discovery, documented enrollment modes, computer-using integration agents, HR connectors, SAV role creation and combined-role cautions, instant provisioning, WSRETRY, future-start tasks, analytics and lifecycle policies.
- Corrected the distinction between platform feature authorization and authentication in the earlier SAV role lab, and clarified that completed tasks do not necessarily prove a target-system change.
- Mixed quiz lengths of 10, 20, 50 or 100; the selected length is capped by the available bank for section and missed-question quizzes.
- Flashcards can filter to unknown items, mark known cards for review again, and be flipped with Enter or Space. Empty decks are handled safely. Longer flashcard content and small-screen navigation have improved layouts.
- Dashboard accuracy measures current source-linked questions separately from the earlier bank.
- Current source-backed bank has 118 questions; all 44 current objectives have at least one item, not necessarily every configuration detail.
- Brand reference: [Saviynt 2026 Identity Security Trends](https://saviynt.com/hubfs/2026%20Identity%20Security%20Trends%20-%20Saviynt.pdf?hsLang=en). This independent study aid does not use an official logo or imply endorsement.

## Running the application

Open `index.html` in a browser or serve it with a static host. The study application has no external runtime dependencies; evidence links open their respective sources. Existing progress stays in browser local storage using the original storage key.

## Checks

JavaScript syntax and simulated application logic were checked, including 150 random mock draws, unique questions, coverage of all nine sections, correct-answer remapping, progress migration, mixed/missed/unattempted review, scoring, and duplicate-submission prevention. These checks are not a full real-browser or content certification test.
