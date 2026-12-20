# Miora --- Product & Technical Design Document

> **Document status:** Initial product blueprint\
> **Version:** 0.1\
> **Last updated:** 20 December 2026\
> **Product name:** Miora\
> **Working tagline:** Your Digital Journal\
> **Repository:** `Miora---your-digital-journal`

------------------------------------------------------------------------

## 1. Product Overview

### 1.1 What is Miora?

Miora is a digital journaling and emotional self-reflection platform. It
helps people put their feelings into words, reflect on their
experiences, notice emotional patterns over time, and access practical
well-being resources.

Miora combines a private journaling experience, an expressive emotion
model, visual reflection tools, and carefully bounded AI-assisted
support.

### 1.2 Problem statement

People may find it difficult to: - express or name what they are
feeling; - maintain a consistent journaling habit; - recognise patterns
across their reflections; - find a calm, approachable place to
reflect; - identify appropriate self-help resources when they need them.

Miora aims to make reflection more approachable and help users organise
their own observations. It must not present automated emotion
predictions as objective facts about a person.

### 1.3 Product goals

1.  Make writing and reflection simple and welcoming.
2.  Let users record their own interpretation of an emotion.
3.  Help users review patterns in their journal history.
4.  Offer optional, transparent AI-assisted reflection.
5.  Make trustworthy support resources easy to find.
6.  Protect the privacy and dignity of journal users.

### 1.4 Non-goals

Miora is not: - a diagnostic or clinical assessment tool; - a
replacement for a therapist, doctor, or emergency service; - a
crisis-response service; - a system that can reliably infer a person's
complete emotional state from text; - a product that should make
consequential decisions about users.

------------------------------------------------------------------------

## 2. Target Users and Core Use Cases

### 2.1 Intended audience

People who want a private, approachable way to journal, reflect on
emotions, and review personal patterns. The initial product should be
usable by someone with no prior experience of journaling or
emotion-tracking applications.

### 2.2 Core user stories

-   As a user, I want to write a journal entry so I can record what
    happened and how I feel.
-   As a user, I want to choose an emotion myself so the journal
    reflects my own interpretation.
-   As a user, I want optional automated emotion suggestions so I can
    compare them with my own view.
-   As a user, I want to edit or delete an entry so I remain in control
    of my writing.
-   As a user, I want to review past entries and emotional summaries so
    I can notice patterns.
-   As a user, I want a reflective assistant to help me think through an
    experience without pretending to diagnose me.
-   As a user, I want to find relevant support resources when I need
    more help.

------------------------------------------------------------------------

## 3. Product Principles

1.  **User interpretation comes first.** A user's selected emotion must
    not be silently replaced by a model prediction.
2.  **Private by default.** Journal content is sensitive personal data
    and should not be exposed unnecessarily.
3.  **Support, not diagnosis.** Language and features must avoid
    clinical claims.
4.  **Transparent AI.** Clearly distinguish model suggestions from
    user-entered information.
5.  **Calm, accessible design.** Visual design should reduce friction
    rather than overwhelm.
6.  **User control.** Provide clear ways to edit, delete, export, and
    manage personal entries as the product matures.
7.  **Progressive development.** Build a reliable core journal before
    adding complex AI features.

------------------------------------------------------------------------

## 4. Information Architecture

### 4.1 Proposed primary sections

  -----------------------------------------------------------------------
  Section                 Purpose                 Initial route
  ----------------------- ----------------------- -----------------------
  Home / Dashboard        Welcome, recent         `/`
                          activity, entry points  
                          to key features         

  Journal                 Create, view, edit, and `/journal`
                          delete reflections      

  Mood Tracker            Review user-recorded    `/tracker`
                          emotions and trends     

  Solvea                  Optional AI-assisted    `/assistant`
                          reflection companion    

  Resources               Well-being information  `/resources`
                          and support resources   
  -----------------------------------------------------------------------

The route names above align with the existing Flask application. The
final navigation labels and screen designs should be checked against the
current UI prototype before implementation.

### 4.2 Main navigation

The navigation should: - make the Journal easy to reach; - provide clear
access to the tracker and resources; - identify Solvea as an optional AI
feature; - work on desktop and mobile; - show the current section
clearly; - avoid clutter and unnecessary navigation depth.

### 4.3 Typical user journey

1.  User opens Miora.
2.  User chooses to create a journal entry.
3.  User writes a reflection.
4.  User optionally selects one or more emotions.
5.  Miora saves the entry and confirms the result.
6.  If enabled, Miora may offer an automated emotion suggestion.
7.  User can review the entry in Journal History.
8.  User can visit Mood Tracker to review aggregated patterns.

The user must be able to journal without using the AI assistant or
accepting an emotion prediction.

------------------------------------------------------------------------

## 5. Feature Specifications

### 5.1 Home / Dashboard

**Purpose:** Give users a calm starting point and direct access to the
main activities.

**Proposed elements:** - Miora identity and primary navigation; - a
concise welcome message; - a prominent journal call to action; - a small
recent-activity area; - a restrained summary of recorded reflections; -
optional links to the tracker and resources.

**Acceptance criteria:** - The page renders on mobile and desktop. -
Primary actions navigate to the correct sections. - Empty states explain
what a new user can do. - No fabricated user statistics are displayed as
real data.

### 5.2 Digital Journal

**Purpose:** Let users create and manage private reflections.

**Core capabilities:** - create an entry; - view saved entries; - edit
an entry; - delete an entry; - display creation and update timestamps; -
optionally attach a user-selected emotion; - search or filter entries in
a later iteration.

**Proposed entry fields:**

  ---------------------------------------------------------------------------------
  Field                     Type                          Required Notes
  ------------------------- ---------------- --------------------- ----------------
  `id`                      UUID/string                        Yes Unique entry
                                                                   identifier

  `title`                   String                              No Optional short
                                                                   title

  `content`                 Text                               Yes User's journal
                                                                   text

  `created_at`              Datetime                           Yes Creation
                                                                   timestamp

  `updated_at`              Datetime                           Yes Last edit
                                                                   timestamp

  `selected_emotions`       List                                No Emotions chosen
                                                                   by the user

  `predicted_emotion`       String                              No Separate model
                                                                   suggestion

  `prediction_confidence`   Number                              No Model score, not
                                                                   certainty

  `prediction_created_at`   Datetime                            No When the
                                                                   prediction was
                                                                   generated
  ---------------------------------------------------------------------------------

**Behaviour and validation:** - Reject entries containing only
whitespace. - Preserve the user's text when prediction fails. - Confirm
destructive deletion. - Do not overwrite a user-selected emotion with a
model prediction. - Make the save state visible to the user. - Do not
send journal content to an external service without clear disclosure and
consent.

**Initial storage decision:** Local Storage may be used for a learning
prototype. It is not a secure, encrypted storage solution and should not
be represented as such. A later authenticated, server-backed
implementation requires an explicit privacy and security design.

### 5.3 Emotion Model --- Navrasa-inspired nine-emotion system

Miora's visual/product direction uses nine emotion categories:

  Emotion         Current design colour
  --------------- -----------------------
  Joy             `#FFF435`
  Anger           `#FE0211`
  Anxiety         `#F4B16B`
  Disgust         `#2DA75E`
  Envy            `#8EE6D8`
  Sadness         `#79B2E9`
  Ennui           `#DD7CFF`
  Fear            `#BDADD4`
  Embarrassment   `#FFA6DC`

These are the current product labels and palette, not a validated
psychological taxonomy. The exact relationship between these labels and
the traditional Navarasa framework should be documented and reviewed
before making cultural or scientific claims.

**Important distinction:** The existing classifier described in the
legacy Cognivise project predicts six labels: `joy`, `love`, `sadness`,
`anger`, `fear`, and `surprise`. It does not currently predict all nine
Miora categories.

**Migration approach:** 1. Keep the existing six-class model output
clearly labelled as a legacy model prediction. 2. Let users select from
Miora's nine product emotions independently. 3. Do not silently map one
label to another. 4. If a mapping is later introduced, document its
rationale, limitations, and evaluation. 5. Treat model output as a
suggestion, not a statement of emotional truth.

**Emotion selection acceptance criteria:** - All nine options have
readable labels, not colour alone. - The selected state is visually and
programmatically identifiable. - Controls are keyboard accessible. -
Colour contrast and focus states are checked. - Users can skip emotion
selection.

### 5.4 Mood Tracker and Analytics

**Purpose:** Help users review their own recorded reflections over time.

**Potential metrics:** - total journal entries; - frequency of
user-selected emotions; - entries over time; - optional distribution of
model suggestions, shown separately; - date-range filters.

**Visualisation:** Chart.js is already referenced in the legacy project
documentation. It can be used for charts once the data model is stable.

**Rules:** - Clearly state which charts use user-selected emotions and
which use model predictions. - Do not imply that a chart is a clinical
assessment. - Handle empty data with a useful empty state. - Do not use
demo data in a way that could be mistaken for the user's actual
history. - Avoid drawing conclusions from small or incomplete samples.

### 5.5 Solvea --- Reflective AI Companion

**Purpose:** Offer optional prompts and general well-being information
that support reflection.

The legacy project includes an assistant endpoint backed by a
retrieval-based function. The existing Flask route calls
`query_rag_assistant` and returns a reply, category, source, and crisis
flag. The actual knowledge base and safety behaviour must be reviewed
before relying on it.

**Potential capabilities:** - reflective questions; - journaling
prompts; - general coping-strategy information; - grounding and
breathing exercise instructions; - signposting to appropriate support
resources.

**Required boundaries:** - Identify Solvea as AI. - Do not claim to be a
therapist or clinician. - Do not diagnose, prescribe, or promise
outcomes. - Do not encourage dependence or discourage professional
support. - Treat crisis-related content with a carefully reviewed safety
flow. - Make it clear that the assistant may be wrong. - Avoid storing
assistant conversations unless the user is informed and the retention
policy is defined.

**Crisis handling:** Keyword detection alone is not a reliable crisis
assessment. Any crisis-support flow must be reviewed, tested, localised,
and designed to prioritise immediate human help. Emergency numbers and
services must be verified for the user's location and kept current. The
app must not imply that Solvea monitors users or can dispatch emergency
assistance.

### 5.6 Resources

**Purpose:** Provide accessible links and information for additional
support.

**Potential content:** - general well-being resources; - grounding
exercises; - breathing exercises; - guidance on seeking professional
support; - verified local and international crisis resources.

**Acceptance criteria:** - Resource details are checked for accuracy and
location. - Links are periodically reviewed. - Emergency guidance is
prominent where appropriate. - The page does not imply that reading
resources replaces professional care.

### 5.7 Future features --- not part of the first build

These ideas may be considered after the core product is reliable: - user
accounts and multi-device synchronisation; - journal export; - reminders
and journaling streaks; - custom tags; - richer search and filters; -
additional languages; - configurable privacy and retention controls; -
more advanced emotional trend summaries.

These are future possibilities, not committed release features.

------------------------------------------------------------------------

## 6. UI/UX Design System

### 6.1 Visual direction

Miora's intended identity is warm, calming, minimal, and gently
whimsical. The design should feel welcoming without looking childish or
presenting emotional well-being as a game.

The visual direction previously explored includes expressive
inside-out-style emotion characters and a nature-inspired atmosphere.
These should be treated as original Miora illustrations and visual
motifs rather than copied characters from an existing copyrighted
property.

### 6.2 Colour system

The nine emotion colours are listed in Section 5.3.

Additional interface colours still need to be finalised: - primary
background; - surface/card background; - primary text; - secondary
text; - border/divider; - primary action; - success, warning, and error
states.

Do not use an emotion colour as the only way to communicate meaning.
Pair colour with text, iconography, or another visual cue.

### 6.3 Typography

Typography is to be selected and documented during frontend
implementation. Requirements: - clear hierarchy between page title,
section heading, body, and helper text; - comfortable reading size for
journal content; - adequate line height; - consistent font weights; -
support for common devices and fallback fonts.

### 6.4 Layout and components

Build reusable components for: - navigation; - buttons and links; - form
fields; - journal entry cards; - emotion selector; - empty states; -
confirmation dialogs; - alerts and status messages; - charts and summary
cards.

### 6.5 Accessibility and responsive behaviour

-   Use semantic HTML.
-   Ensure keyboard navigation and visible focus.
-   Provide labels for form controls.
-   Use sufficient contrast.
-   Do not rely on colour alone.
-   Respect reduced-motion preferences.
-   Test narrow mobile widths as well as desktop.
-   Make interactive targets comfortably tappable.

### 6.6 Design references

The existing Stitch prototype and any previously prepared moodboards
should be treated as visual references. The exact screen inventory,
measurements, typefaces, and component specifications must be
transcribed from those source designs when they are available; they are
not assumed by this document.

------------------------------------------------------------------------

## 7. Technical Architecture

### 7.1 Initial stack

  -----------------------------------------------------------------------
  Layer                   Initial choice          Responsibility
  ----------------------- ----------------------- -----------------------
  Frontend                HTML, CSS, JavaScript   UI and interaction

  Backend                 Python, Flask           HTTP routes and
                                                  application logic

  Database                SQLite (planned)        Structured persistent
                                                  data

  ML/NLP                  scikit-learn            Existing text emotion
                                                  classifier

  Charts                  Chart.js                Data visualisation
                          (planned/legacy         
                          reference)              

  Version control         Git and GitHub          Source history and
                                                  collaboration

  Deployment              To be selected and      Hosting frontend and
                          tested                  backend
  -----------------------------------------------------------------------

The initial approach intentionally avoids introducing a large framework
before the core workflows are understood. React or another frontend
framework can be evaluated later if the application complexity justifies
it.

### 7.2 Proposed architecture

``` text
Browser
  |
  | HTML / CSS / JavaScript
  |
  +---- UI pages and components
  |
  +---- Journal interaction and validation
  |
  +---- HTTP requests (JSON)
          |
          v
      Flask application
          |
          +---- Journal API
          |
          +---- Emotion prediction API
          |       |
          |       +---- Text preprocessing
          |       +---- TF-IDF vectorizer
          |       +---- Classifier
          |
          +---- Solvea assistant API
          |       |
          |       +---- Retrieval / knowledge layer
          |       +---- Safety handling
          |
          +---- SQLite database (planned)
```

### 7.3 Existing implementation baseline

The supplied legacy `app.py` shows a Flask application with: - static
asset serving; - page routes for `/`, `/journal`, `/tracker`,
`/assistant`, and `/resources`; - `GET /api/health`; -
`POST /api/predict`; - `POST /api/assistant`.

The emotion endpoint preprocesses submitted text, transforms it with a
TF-IDF vectorizer, and predicts a label. If supported by the model, it
also returns class probabilities. The assistant endpoint delegates to
`query_rag_assistant`.

The supplied training script uses `TfidfVectorizer` with unigrams and
bigrams and a `MultinomialNB` classifier. It uses a stratified
train/test split and saves the fitted vectorizer and classifier with
Joblib.

This is a useful starting point, but it is legacy Cognivise
implementation---not proof that every feature is production-ready or
already integrated into the new Miora repository. Before migration,
inspect all source files, datasets, model artefacts, and licences.

### 7.4 Proposed repository structure

``` text
Miora/
├── README.md
├── design.md
├── .gitignore
│
├── frontend/
│   ├── index.html
│   ├── pages/
│   ├── css/
│   │   ├── style.css
│   │   └── components.css
│   ├── js/
│   │   ├── main.js
│   │   ├── journal.js
│   │   └── api.js
│   └── assets/
│       ├── images/
│       ├── icons/
│       └── characters/
│
├── backend/
│   ├── app.py
│   ├── routes/
│   ├── services/
│   ├── utils/
│   └── tests/
│
├── models/
│   └── README.md
│
├── data/
│   └── README.md
│
└── docs/
    ├── api.md
    ├── database.md
    └── decisions.md
```

This is a proposed target structure, not a claim about the repository's
current contents. Adjust it after inspecting the actual repository and
deciding how to migrate the legacy application. Do not commit private
journal data, credentials, virtual environments, or generated model
files unless there is a deliberate and documented reason.

------------------------------------------------------------------------

## 8. Database Design --- Initial Proposal

A database is planned for persistent structured data. SQLite is
appropriate for learning and a single-instance prototype. The schema
below is a starting point and must be reviewed before implementation.

### 8.1 `journal_entries`

  Column         Suggested type   Notes
  -------------- ---------------- --------------------
  `id`           TEXT             UUID primary key
  `title`        TEXT             Nullable
  `content`      TEXT             Required
  `created_at`   TEXT             ISO 8601 timestamp
  `updated_at`   TEXT             ISO 8601 timestamp

### 8.2 `entry_emotions`

  Column       Suggested type   Notes
  ------------ ---------------- ---------------------------------------------
  `id`         INTEGER          Primary key
  `entry_id`   TEXT             Foreign key to journal entry
  `emotion`    TEXT             One of the approved Miora labels
  `source`     TEXT             `user` or another explicitly defined source

This separates user-selected emotions from automated suggestions. If
model predictions are stored, use a separate table or clearly distinct
fields.

### 8.3 `emotion_predictions` (optional)

  Column              Suggested type   Notes
  ------------------- ---------------- ---------------------------------------
  `id`                INTEGER          Primary key
  `entry_id`          TEXT             Related entry, if retained
  `model_version`     TEXT             Model identifier/version
  `predicted_label`   TEXT             Raw model output
  `confidence`        REAL             Model score, not calibrated certainty
  `created_at`        TEXT             Prediction timestamp

### 8.4 Future account tables

If accounts are introduced, define a user table, authentication
approach, authorisation checks, retention rules, and account deletion
workflow before storing journal content on a server. Do not assume that
adding a `user_id` column alone makes the system secure.

------------------------------------------------------------------------

## 9. API Design --- Initial Proposal

The routes below are a proposed contract. Existing legacy routes are
identified separately in Section 7.3.

### 9.1 Existing legacy endpoints

  Method   Endpoint           Purpose
  -------- ------------------ ----------------------------------------
  GET      `/api/health`      Application/model health status
  POST     `/api/predict`     Predict an emotion from submitted text
  POST     `/api/assistant`   Submit a message to the assistant

### 9.2 Proposed journal endpoints

  Method   Endpoint              Purpose
  -------- --------------------- --------------------
  GET      `/api/entries`        List entries
  POST     `/api/entries`        Create an entry
  GET      `/api/entries/<id>`   Retrieve one entry
  PUT      `/api/entries/<id>`   Update an entry
  DELETE   `/api/entries/<id>`   Delete an entry

### 9.3 Example create-entry request

``` json
{
  "title": "A difficult day",
  "content": "Today felt overwhelming, and I want to understand why.",
  "selected_emotions": ["Anxiety", "Sadness"]
}
```

### 9.4 Example response

``` json
{
  "id": "generated-entry-id",
  "title": "A difficult day",
  "content": "Today felt overwhelming, and I want to understand why.",
  "selected_emotions": ["Anxiety", "Sadness"],
  "created_at": "ISO-8601-timestamp",
  "updated_at": "ISO-8601-timestamp"
}
```

### 9.5 API conventions

-   Use JSON consistently for API request and response bodies.
-   Validate input on the server, even when the frontend validates it.
-   Use appropriate HTTP status codes.
-   Return useful error messages without exposing stack traces or
    secrets.
-   Keep prediction failures separate from journal-save failures.
-   Document whether endpoints require authentication once accounts
    exist.
-   Apply rate limits and abuse protections to public endpoints before
    production deployment.

------------------------------------------------------------------------

## 10. AI / ML Design

### 10.1 Existing model baseline

The supplied training script describes this pipeline:

1.  Load a CSV dataset with text and emotion labels.
2.  Clean text using `clean_text`.
3.  Convert text into TF-IDF features using unigrams and bigrams.
4.  Split data into training and test sets using stratification.
5.  Train a Multinomial Naive Bayes classifier.
6.  Evaluate using accuracy and a classification report.
7.  Save the vectorizer and model using Joblib.

The legacy six labels are `joy`, `love`, `sadness`, `anger`, `fear`, and
`surprise`.

### 10.2 Model limitations and evaluation

Before presenting model quality claims: - inspect dataset origin, size,
class balance, licence, and collection method; - check for duplicates
and train/test leakage; - evaluate per-class precision, recall, and F1,
not accuracy alone; - test on examples that were not used during model
development; - examine errors and ambiguous text; - assess performance
across writing styles and language variations; - record the model
version and evaluation date.

A probability score from a classifier is not automatically a calibrated
measure of confidence. UI wording should call it a model score or
prediction estimate unless calibration has been evaluated.

### 10.3 Product integration

-   Prediction should be optional.
-   The user should be able to save a journal entry if prediction fails.
-   The raw user-selected emotion and predicted label must remain
    distinct.
-   Explain that automated text classification can misunderstand
    context, sarcasm, mixed emotions, and language variation.
-   Do not use predictions for diagnosis or consequential decisions.

### 10.4 RAG assistant

The existing app imports a RAG assistant function. Before expanding
it: - inspect the retrieval corpus and its sources; - record source
dates and licensing; - define how answers cite or identify sources; -
test unsupported questions and retrieval failures; - review
crisis-related behaviour with qualified expertise; - prevent prompt
injection from overriding safety instructions; - avoid exposing one
user's content to another.

------------------------------------------------------------------------

## 11. Privacy, Security, and Safety

Journal entries can contain highly sensitive information. Privacy and
security must be designed in, not added at the end.

### 11.1 Minimum requirements

-   Do not hard-code API keys, passwords, or secret tokens.
-   Keep secrets in environment variables or a suitable secret manager.
-   Exclude `.env`, virtual environments, local databases containing
    personal entries, and private datasets from Git.
-   Validate and limit request sizes.
-   Use parameterised database queries.
-   Apply authentication and authorisation before supporting server-side
    personal journals.
-   Use HTTPS in production.
-   Define data retention and deletion behaviour.
-   Avoid logging journal text or sensitive assistant conversations.
-   Provide clear consent and disclosure before sending text to an
    external AI provider.
-   Review dependencies and keep them updated.

### 11.2 Prototype versus production

Local Storage is convenient for a learning prototype, but it is not a
secure vault. A local SQLite database is also not automatically
encrypted. Production storage requires a threat model, access controls,
backup policy, deletion policy, and an informed decision about
encryption.

### 11.3 Safety language

Miora should describe itself as a journaling and self-reflection tool.
It must not claim that its classifier detects mental illness, assesses
suicide risk, or understands a user's mental state. Any crisis resources
must be verified and maintained for the regions in which the product is
offered.

------------------------------------------------------------------------

## 12. Testing Strategy

### 12.1 Frontend tests

-   navigation links work;
-   forms reject empty input;
-   journal entries render correctly;
-   edit and delete flows work;
-   empty states display correctly;
-   responsive layouts work;
-   keyboard navigation and focus states work.

### 12.2 Backend tests

-   health endpoint returns the expected structure;
-   invalid JSON and missing fields are handled;
-   empty text is rejected by prediction;
-   model-unavailable errors are handled gracefully;
-   journal CRUD operations work;
-   invalid IDs return appropriate status codes;
-   errors do not expose sensitive implementation details.

### 12.3 ML tests

-   preprocessing behaves consistently;
-   model and vectorizer versions match;
-   predictions use the expected label set;
-   evaluation metrics are reproducible;
-   model failure does not prevent journal functionality.

### 12.4 Manual acceptance

A feature is complete only when it has been exercised in the browser,
its expected behaviour is confirmed, common failure cases are checked,
and its implementation is documented where necessary.

------------------------------------------------------------------------

## 13. Development Roadmap

The roadmap is milestone-based rather than tied to fixed dates. Each
phase should be tested before moving on.

  --------------------------------------------------------------------------
  Phase             Milestone         Learning focus    Deliverable
  ----------------- ----------------- ----------------- --------------------
  0                 Repository and    Git, folders,     Clean runnable
                    environment setup browser dev tools project

  1                 Static UI         HTML, CSS,        Main page and
                    foundation        responsive layout navigation

  2                 Journal           JavaScript, DOM,  Create/edit/delete
                    interactions      events, forms     prototype

  3                 Local persistence Objects, JSON,    Entries survive
                                      Local Storage     refresh

  4                 Backend and       Python, Flask,    Journal API and
                    database          SQL, HTTP         SQLite

  5                 Emotion           NLP, TF-IDF,      Optional prediction
                    integration       model evaluation  workflow

  6                 Tracker and       Charting,         Reviewed analytics
                    Solvea            retrieval, API    and assistant
                                      integration       

  7                 Hardening and     Testing, privacy, Deployable MVP
                    release           deployment        
  --------------------------------------------------------------------------

### Definition of MVP

The first useful MVP should include: - responsive navigation and core
pages; - a working journal with create, view, edit, and delete; -
reliable persistence; - user-controlled emotion selection; - a basic
tracker based on recorded data; - clear privacy and safety messaging.

AI prediction and Solvea should be integrated only after the basic
journal works reliably and the model/assistant have been reviewed.

------------------------------------------------------------------------

## 14. Git and Documentation Workflow

Use small, descriptive commits. Examples:

``` text
docs: add initial Miora product and technical design
chore: initialise frontend project structure
feat: add responsive navigation
feat: build journal entry form
feat: persist journal entries locally
feat: add user-controlled emotion selection
feat: add journal API endpoints
test: cover journal validation
docs: document journal API
```

Suggested branch convention: - `main` --- stable working version; -
`feature/<short-name>` --- individual features; - `fix/<short-name>` ---
bug fixes.

For a solo learning project, direct commits to `main` can be acceptable
early on, but feature branches are useful practice once the project
grows.

Keep this document current when a significant product or architecture
decision changes. Record important trade-offs in `docs/decisions.md`.

------------------------------------------------------------------------

## 15. Open Decisions and Items to Verify

The following items are intentionally unresolved. Confirm them against
the actual repository, UI prototype, and product decisions before
treating them as final.

-   [ ] Review the current Stitch prototype and record the exact screen
    list and flows.
-   [ ] Confirm the final nine emotion labels and their definitions.
-   [ ] Decide whether users can select multiple emotions per entry.
-   [ ] Decide whether the first MVP is local-only or account-based.
-   [ ] Choose the initial persistence approach and document its
    limitations.
-   [ ] Inspect the full legacy Cognivise source before migrating it.
-   [ ] Verify the emotion dataset's source, licence, quality, and
    suitability.
-   [ ] Evaluate the existing six-class model before exposing
    predictions.
-   [ ] Inspect the RAG knowledge base and assistant safety logic.
-   [ ] Define a privacy notice, retention policy, and deletion flow
    before production.
-   [ ] Verify all support-resource details for the intended launch
    regions.
-   [ ] Select and test frontend/backend hosting.
-   [ ] Define a release checklist and MVP acceptance criteria.

------------------------------------------------------------------------

## 16. Glossary

  -----------------------------------------------------------------------
  Term                                Meaning in this project
  ----------------------------------- -----------------------------------
  Journal entry                       A reflection written by the user

  User-selected emotion               An emotion explicitly chosen by the
                                      user

  Predicted emotion                   A label suggested by the ML model

  TF-IDF                              A method for representing text
                                      using term importance

  Multinomial Naive Bayes             The classifier used in the legacy
                                      training script

  RAG                                 Retrieval-Augmented Generation; an
                                      approach that grounds generated
                                      responses in retrieved material

  API                                 An interface that allows the
                                      frontend and backend to communicate

  MVP                                 Minimum Viable Product; the
                                      smallest useful version of the
                                      product
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 17. Change Log

  -----------------------------------------------------------------------
  Version                 Date                    Changes
  ----------------------- ----------------------- -----------------------
  0.1                     20 December 2026        Initial product, UX,
                                                  architecture, data,
                                                  API, AI, safety, and
                                                  roadmap blueprint

  -----------------------------------------------------------------------
