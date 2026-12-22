<!-- Role: Defines Tepeka's product requirements, content model, architecture, security, and delivery plan. -->

# Technical Specification: Practice-Based Learning Platform

Working title: Tepeka · Status: Draft · Date: 2026-12-18


## 1. Context and Vision

### 1.1 Problem
Most online learning is lesson-first: videos and tutorials that are easy to follow but do not
always build the ability to solve a problem alone. Practice platforms exist, but learners
often have to choose between isolated puzzles, classroom exercises, and open-ended work
projects. Tepeka supports both realistic project work and practical, focused exercise sets.


### 1.2 Solution
An open-source practice platform with two formats organized by domain and subdomain:
Project TPs, written like work handed over by a team, and Exercise Sets, which contain
focused, often ordered questions around a tool or concept. Learners use their own machine
and tools. Where checks apply, they compare answers or outputs in the browser without
uploading or executing learner code. The platform is community-built: anyone can improve,
propose, or request practice material.


### 1.3 Target users
 • Students and self-taught developers who want hands-on practice.
 • Career switchers and junior professionals preparing for real work.
 • Teachers who want ready-made practical work for their classes.

### 1.4 Design principles
 • Practice over theory. Give learners tasks and only the context needed to begin.
 • Two useful formats. Project TPs imitate real work; Exercise Sets teach focused skills
    through practical questions, such as the Neo4j graph-query sheet that motivated this
    format.
 • Local-first. Learners use their own machine, editor and terminal. The platform never
    executes learner code.
 • Difficulty means a harder problem. Project levels differ in problem difficulty, not in
    how much help the specification gives. Exercise Sets may order questions by concept.
 • Safe by default. Learners download data, not executable files. Reviewed setup commands
    may appear as text in a handout; the platform never runs learner code or setup commands.
 • Community-built. Everyone helps everyone learn, like Wikipedia: anyone can improve
    a TP, propose one, or request one.
 • Open. Code is MIT, content is CC BY-SA 4.0, contributions are welcome.
 • Cheap. Static by default, built on free tiers (hosting aside, the build cost is $0).

### 1.5 Non-goals for v1
Video lessons, in-browser code execution, starter solutions, server-side grading, chat or social
features, a mobile app, languages other than English, payments.


## 2. Core Concept: Two Practice Formats
Project TPs are delivered as technical specifications, like a handoff a developer or analyst
receives at work. The learner decides how to solve the problem, builds locally, and checks a
declared deliverable. Exercise Sets are practical worksheets with focused prompts, such as
loading a graph, querying variable-length paths, aggregating results, and making
recommendations. They can be completed question by question and include setup context and
optional answer checks. Both formats use the same domain taxonomy and community tiers.


### 2.1 Taxonomy
Domain, then subdomain, then practice items. A track may contain Project TPs, Exercise
Sets, or both. Planned domains include Programming, Data Science, and Mathematics.
Subdomains are open-ended, including web frameworks, DevOps, databases, graph databases,
data investigations, and data cleaning. Adding a domain or subdomain requires only a folder
and metadata.


### 2.2 Difficulty levels

 Level      Problem                             Typical     Example (data investigations)
                                                time

 Easy       One focused task, clear inputs,     1 to 2      Clean one messy table and report
            one correct output, little          hours       three summary figures
            ambiguity

 Medium     Several connected tasks, some       3 to 6      Find why monthly revenue
            ambiguity, edge cases, trade-       hours       dropped using two related
            offs to make                                    datasets
Level      Problem                             Typical    Example (data investigations)
                                                time

 Hard       Open-ended problem,                 1 to 3     Investigate a revenue drop
            conflicting or incomplete data,     days       across five conflicting sources
            real constraints (scale, quality,              and defend the conclusion
            time), several valid designs


For Project TPs, each level provides the same kind of specification, data files, and
deliverable contract; harder levels increase problem difficulty, not guidance. Exercise Sets
may sequence questions from basic operations to combined tasks. Neither format provides
starter solution code or prescribes the learner's project structure.


### 2.3 Rules for every level
 • Project TPs do not prescribe folder structure, function signatures, or numbered
    implementation steps. Learners design the solution.
 • Exercise Sets may use numbered, ordered prompts. Each question has a clear objective
    and enough context to attempt it independently.
 • Datasets and reference files come in plain formats, downloaded from the site as one
    data pack.
 • Each Project TP defines one deliverable contract. Exercise Sets define an answer or
    output contract per question when an automated check is available.
 • Every Project TP lists measurable success criteria and constraints. Every Exercise Set
    states an objective and observable answer/output criteria for each question.
 • Hints are questions to consider (for example: what happens if the input is ten times
    larger?), never instructions, and are revealed one at a time.
 • Project TP learners are encouraged to write DESIGN.md and compare trade-offs with the
    reference solution. Exercise Set answers and solutions are revealed per question.


### 2.4 README template
Each item has a README with front matter (section 3.3). Project TP handouts use Context,
Objectives, Constraints, Data, Deliverable contract, Evaluation, Hints, and Reflection.
Exercise Set handouts use Context, Setup, and an ordered list of Exercises. Each exercise
states its prompt, answer/output contract, optional hint, and evaluation or self-review rule.

 • Context
 • Objectives and success criteria
 • Prerequisites
 • Constraints (technical, time, data, security, performance)
• Data provided
 • Deliverable contract for Project TPs; per-exercise answer contract for Exercise Sets
 • Evaluation (what the check verifies, plus a self-review checklist)
 • Hints (progressive, written as questions)
 • Reflection
All labels are in English (Context, Hints, Solution).


## 3. Content Model and Repository Structure

### 3.1 Monorepo layout

 /
 ├── apps/site/                  # website (static)
 ├── tps/<domain>/<subdomain>/<tp-slug>/
 │   ├── README.md               # REQUIRED: front matter + full specification
 │   ├── data/                   # optional: datasets in plain formats
 │   ├── checks/                 # check rules and hashed expected results
 (required from Community)
 │   ├── solution/               # sample deliverable (Community), full
 reference solution (Verified)
 │   └── assets/                 # optional: diagrams, screenshots
 ├── exercise-sets/<domain>/<subdomain>/<set-slug>/
 │   ├── README.md               # ordered practical questions
 │   ├── data/                   # optional datasets
 │   ├── checks/                 # optional per-exercise check rules
 │   └── solutions/              # reference answers, revealed per question
 ├── schemas/tp-frontmatter.schema.json
 ├── templates/                  # Project TP and Exercise Set templates
 ├── scripts/                    # validate-tps, build-index, build-packs,
 build-pdfs
 ├── .github/                    # workflows, issue forms, CODEOWNERS
 ├── LICENSE                     # MIT
 ├── CONTENT_LICENSE.md          # CC BY-SA 4.0
 ├── CONTRIBUTING.md, SECURITY.md, CODE_OF_CONDUCT.md



### 3.2 Content folder rules
 • A README.md is enough to open a draft in either folder. Higher tiers require more files
    (section 4.8).
 • The site builds a data pack from data/ and approved assets/. Exercise setup commands
    stay as reviewed text in the README, not executable files in the pack.
 • Project TP and Exercise Set verification follow the separate criteria in section 4.9.
 • Data files use plain formats only: CSV, JSON, Parquet, SQLite, text. Pickle files, macro-
    enabled Office files and executables are rejected.
 • No starter solution code at any level. Reviewed setup snippets may be included as text.
 • The solution toggle on the site is a learning nudge, not protection: the repository is
    public.


### 3.3 Front matter

```yaml
---
id: data-science/data-investigations/revenue-drop
kind: project                 # project | exercise-set
title: Why did revenue drop?
domain: data-science
subdomain: data-investigations
level: medium
estimated_time: 4h
prerequisites: [sql-basics, pandas-basics]
suggested_tools: [python, sql]
deliverable:
  file: result.json
  format: json                 # json | csv | tsv | text
  structure:
    schema: checks/result.schema.json
  max_size_mb: 1               # defaults to 1 MB; maximum 10 MB
check: browser                 # browser | script (script needs maintainer approval)
datasets:
  - path: data/orders.csv
    license: CC0-1.0
    source: synthetic
    author: github-handle
tags: [sql, pandas, analysis]
authors: [github-handle]
license: CC-BY-SA-4.0
version: 1.0.0
status: draft                  # draft | community | verified | archived
---
```

The JSON Schema in `schemas/tp-frontmatter.schema.json` validates this block in CI. A TP that fails validation cannot be merged.
### 3.4 Handout and data pack build
The build reads each README, renders it as a web page, applies a print stylesheet
(browsers can print or save it as PDF), and generates a PDF in CI with a headless browser
or Pandoc. Hints and solutions are excluded from the printable handout. The build also
zips data/ and assets/ into one data pack per TP and shows its checksum on the page.


### 3.5 Deliverable contract and supported formats
Every Project TP has exactly one deliverable file at launch. Its contract declares the file name, format, structure and size limit. The contract is written in the README and mirrored in front matter. The default limit is 1 MB; a TP may choose another limit up to 10 MB.

JSON structure uses a JSON Schema. CSV and TSV structure declares column names and types. Plain text and Markdown declare a line format or extracted values. The in-browser checker accepts JSON, CSV, TSV, plain text and Markdown at launch; SQLite and Parquet may be added later with browser readers. Images, binaries, archives and multi-file outputs are unsupported.

CSV is parsed according to RFC 4180. TSV uses a tab delimiter with the same quoting and escaping rules. Header normalization, column order and row order are explicit per check. Inputs use UTF-8 with or without a byte order mark; line endings are normalized before checking.

Deliverable formats:
- JSON: parse, validate against the declared schema, then evaluate checks.
- CSV: parse as RFC 4180, then evaluate declared columns and rows.
- TSV: parse tab-delimited data using the declared quoting and escaping rules.
- Text and Markdown: compare line by line or extract declared values.
- SQLite and Parquet: later support only.
- Images, binaries and archives: unsupported by the browser checker.

Qualities that no deliverable file can show, such as a running API or performance, use a reviewed downloadable checker (section 4.2). It prints a JSON list of check identifiers, descriptions and pass or fail results.

### 3.6 How the hash checks work
Purpose. Hashes reduce accidental answer exposure in the site data. The check code and repository are public, so hashes do not conceal answers from someone browsing GitHub or inspecting the site. A committed Community sample deliverable is itself a public passing example and may reveal an answer. The checker is feedback for learning, not an exam.

Storage. Each TP has checks/checks.json, validated against a schema. A check has an id, learner-facing description, target, type and normalization rules. Property checks store rules in plain text. Value checks store a salted SHA-256 hash of the canonical expected value. The expected hash and salt are public.

Hash generation. Generate hashes from the Community sample deliverable or the Verified reference output, according to tier. The generator and CI use the same normalization code. CI confirms the Community sample passes every check and that empty or wrong outputs fail. For Verified, CI also confirms the full reference solution reproduces a passing deliverable in the sandbox.

Normalization before hashing:
1. Decode UTF-8, remove a byte order mark, and normalize line endings to LF.
2. Parse JSON, CSV, TSV or text according to the deliverable contract; reject malformed input with a clear message.
3. Trim strings, apply Unicode NFC, and fold case only where the check declares it.
4. For exact rounded comparisons, round using decimal arithmetic and the check's declared rounding mode, then serialize with fixed precision. Rounding defines equivalence at that precision; it is not a general tolerance.
5. Sort object keys. Sort arrays and rows only where the check declares them unordered, using declared key columns.
6. Serialize to a canonical string, combine it unambiguously with the salt, then hash with SHA-256. Browser code uses Web Crypto.

True numeric tolerances use explicit range checks stored in plain text. Their expected range is visible by design; a hash cannot express approximate equality.

Feedback. The page shows each check description and pass or fail, never a hidden expected value.

### 3.7 Exercise Set contract
An Exercise Set contains ordered, independently attemptable questions. Each question has a
stable id, a prompt, any prerequisite question ids, and an answer or output contract when
the answer is checkable. A question can use a browser check, a self-review checklist, or a
reference answer revealed after the learner attempts it. A set may mix these evaluation
methods. The site records progress per question in localStorage.

Setup sections may include reviewed, copyable SQL, Cypher, or shell commands as text. They
must be labeled as setup instructions, never run by the site, and must not contain answers
to the questions. Datasets remain in plain, reviewed formats in data/.

## 4. Functional Requirements and Community Model

### 4.1 Website
Must: browse domains, subdomains, Project TPs and Exercise Sets; filter by type, level, time
and tags; render each README with its type-specific layout; offer printable handouts and
PDFs, data packs, static search, responsive accessible pages, progressive hints, and a
solution reveal. Project TPs use one deliverable-file check. Exercise Sets support progress
and checks per question.

Should: progress tracking in the browser (localStorage) with export and import; dark
mode; estimated time and prerequisites shown on each card.
Could (after launch): optional accounts, shareable badges, an optional command-line tool
for terminal users, weekly challenge, community solutions, rankings.


### 4.2 Result check
 • Project TP: the learner drops one output file on the page. The browser validates the
    contract (section 3.5), compares declared checks using section 3.6, and shows pass or
    fail. The file never leaves the learner’s computer.
 • Exercise Set: the learner can enter or paste an answer, upload a declared output for a
    question, or compare against a self-review checklist/reference answer. The browser
    performs deterministic checks only; it does not execute queries or learner code.
 • Exception, a downloadable checker: only for TPs whose deliverable cannot be
    checked from a file (for example a running API). One short, readable file with no
    network access and no dependencies that prints its result as a JSON list of checks
    (id, description, pass or fail), reviewed by a maintainer, with its checksum shown on
    the page and a container recommended.
 • Qualities a script cannot judge (design, trade-offs) use a self-review checklist, then
    the reference solution.


### 4.3 Maintainer validation
Before merge, static CI checks validate metadata, data files, dataset license entries and
check manifests. For Project TPs they validate the Community sample deliverable and reject
empty or wrong outputs. For Exercise Sets they validate question ids and available sample
answers/check fixtures. Static checks never execute contributed code. A Verified Project TP
also runs its reference solution in the sandbox; an Exercise Set's reference answers are
reviewed as content and are not executed.

### 4.4 Contribution flows
 • Edit an item: every practice page has an Improve this button that opens GitHub’s web
   editor on its README and ends as a pull request.
 • Add a Project TP or Exercise Set with Git (Option A): start from its type-specific
    template under tps/ or exercise-sets/. A pull request checklist guides the author.
 • Add a practice item without Git (Option B): an issue form takes a PDF or pasted text, and a
   reviewer converts it to Markdown. The form requires a rights confirmation (see
   section 8).
 • Improve without editing: report errors, suggest better data or hints, and share
   solutions in the TP’s discussion thread (section 4.6).
 • Every practice item goes through format-appropriate review before it moves up a tier
   (section 4.9).


### 4.5 GitHub sign-in
GitHub is the only identity provider, so the platform needs no accounts, passwords or
user database of its own at launch.

 • No sign-in to learn. Reading TPs, downloading data packs, using hints, the solution
   toggle and the in-browser check, and saving progress in the browser never require an
   account.
 • Sign-in to take part. Commenting, requesting a TP, claiming a request, editing a TP
   and submitting one all happen on GitHub, so the learner signs in with GitHub the first
   time they do any of these.
 • Credit. Contributors appear in a TP’s authors list by GitHub handle and in the
   repository’s contribution history.
 • Later, optional. Syncing progress across devices through GitHub sign-in, using a free-
   tier backend, once there is demand.


### 4.6 Discussion space
Every practice item can have discussion threads built on GitHub Discussions.

 • Two threads per TP. The first is for questions, corrections and ideas. The second,
   Completed and solutions, is where learners share how long the TP took, how hard it
   felt, and optionally their approach. It is shown only after the learner opens the
   solution toggle.
• Embedded with giscus, backed by a separate public comments repository so thread
    notifications stay apart from the main repository.
 • Loaded on demand. The widget loads only when the learner opens the discussion,
    which keeps pages fast and avoids third-party requests until the learner asks.
 • GitHub sign-in is required to post, which keeps spam low.
 • Moderation. A Code of Conduct, GitHub’s report flow, and moderators (reviewers and
    above) who can hide, lock or delete threads.
 • Corrections. A correction confirmed by a reviewer becomes an issue labeled fix or a
    pull request.


### 4.7 Request board
Anyone signed in with GitHub can request a Project TP or Exercise Set.

 1. Request. A Request a practice item issue form asks for the format, domain, subdomain,
    level, skills it should train, and a data idea. The issue gets the label practice-request. Duplicates are
    closed and linked to the original.
 2. Vote. A thumbs-up reaction on the issue counts as a vote.
 3. Claim. A contributor comments that they will take it, and a reviewer assigns it (label
    claimed). A scheduled GitHub Action flags claims with no activity for 14 days so
    someone else can take over.
 4. Write. The author opens a pull request that references the request. The labels move
    to in-progress, then in-review.
 5. Done. A pull request that says Closes #123 closes the request when it is merged.

The board on the site is a static page. A scheduled build reads the issues through the
GitHub API, sorts them by votes and status, and filters them by domain, subdomain and
level. A Request a practice item button opens the prefilled form on GitHub. No backend is needed.


### 4.8 Drafts and quality tiers
 Every practice item has one tier, stored as status in its front matter.


 Tier           What it means                            Where learners see it

 Draft          Work in progress, open as a pull         Only on that pull request’s preview
                request                                  site; not listed or indexed
Tier          What it means                              Where learners see it

 Community     Passed the automated checks and            Listed with a needs testing badge
               one independent review

 Verified      Fully reviewed and tested by real          Listed with the verified badge,
               learners                                   ranked first

 Archived      Broken, abandoned or withdrawn             Hidden from lists, kept in the history


Learners can filter to Verified only. Each pull request gets a preview site, so reviewers and
early testers can try a draft before it merges. Previews are built without secrets and
served from a separate domain (section 6.7). A scheduled Action closes drafts with no
activity for 60 days, and the author can reopen them.

Files required for each tier


 Tier                Project TP                              Exercise Set

 Draft               README.md with valid front matter       README.md with valid front matter

 Community           Deliverable contract, dataset licenses, Complete ordered question list,
                     checks/, and a passing sample in        per-dataset licenses, and checks or
                     solution/                                answer fixtures for checked questions

 Verified            Community files plus full reference     Community files plus reviewed
                     solution and rationale, reproduced in   reference answers for every question
                     the CI sandbox                           and learner validation


Either type may omit data/ when no dataset is needed. An Exercise Set can use self-review
instead of automated checks for questions whose answers cannot be judged from a file.


### 4.9 How the tier is chosen
A tier changes only by pull request, so every change is reviewed and recorded in Git
history. The thresholds below are starting values to tune after launch.

Draft to Community
- Static checks pass: schema, data-file checks and license entries.
- Project TP: the sample deliverable passes every check; empty or wrong outputs fail. Exercise Set: question ids match the handout and each automated check has a valid sample or fixture. These jobs do not run contributed code.
- The pull request checklist is complete: rights confirmed, Project TP deliverable contract or Exercise Set answer contracts are clear, and hints are written as questions.
- One reviewer who is not the author approves it.

Community to Verified
- Static checks still pass.
- Project TP: a separate sandboxed job confirms the full reference solution reproduces its passing sample (section 6.8). Exercise Set: reviewers approve the reference answers and check coverage; answer text is never executed.
- A second reviewer approves. If the subdomain has a steward, the steward is one of the two.
- At least three learners, other than the author and reviewers, report in the Completed thread that they finished without blocking problems.
- The level label is confirmed against the rubric. For Project TPs, reviewers assess scope, ambiguity, constraints, and time. For Exercise Sets, they assess concept coverage, question progression, and completion time.

Level (difficulty). The author proposes it and reviewers confirm it with the rubric. After
launch, if many learners report a TP as too easy or too hard, reviewers re-label it by pull
request.

Demotion. A Verified TP returns to Community when checks fail after a change, a
confirmed error is reported, or a data or license problem appears. Any tier moves to
Archived when a rights claim is unresolved or the TP is broken and abandoned. Anyone
can flag a problem, and reviewers decide.

Roles, granted through GitHub permissions:


 Role           Who                                     Can

 Contributor    Any GitHub user                         Comment, request, propose and
                                                        edit through pull requests

 Reviewer       A contributor with several merged       Approve to Community, moderate
                TPs or reviews, appointed by            threads
                maintainers

 Steward        A reviewer who looks after one          Final approval to Verified in that
                subdomain (CODEOWNERS)                  subdomain

 Maintainer     The core team                           Roles, disputes, rights and security
                                                        issues, releases


Branch protection means nobody can approve their own pull request.
## 5. Architecture and Stack

### 5.1 Overview

 Contributors ──PR/Issue──> GitHub repo ──CI──> validate, build
                                                   │
                       index.json + static pages + PDFs + data packs
                                                   │
                                        Static hosting + CDN
                                                   │
               Learner browser: read the spec, download the data pack,
               drop the output file, in-browser check (progress in
 localStorage)



### 5.2 Technology choices

 Concern                 Choice                           Reason

 Site                    Astro with Markdown              Static output, very little
                                                          JavaScript, content collections
                                                          with schema validation

 Search                  Pagefind                         Static index, no server, loads on
                                                          demand

 Result check            Small client-side JavaScript     Runs in the browser, nothing
                         module with Web Crypto           uploaded, no server
                         hashing

 Validation scripts      Node with JSON Schema (ajv)      Schema, data-file and CI checks

 CI                      GitHub Actions                   Free for public repositories

 Hosting                 Cloudflare Pages or GitHub       Free static hosting, CDN,
                         Pages                            preview deployments

 Analytics               Cookieless (for example          Privacy-friendly, free
                         Cloudflare Web Analytics)

 Accounts (later)        Supabase or Firebase free tier   Only when needed

 Command-line tool       Node and TypeScript,             Shortcut for terminal users, not
 (later, optional)       published on npm                 part of the launch
These are recommendations, not commitments. Astro and Docusaurus are
interchangeable if the schema and folder rules stay the same.


## 6. Security
The main security rule is that learners download only data, never code. With no starter
code and a browser-based check, a malicious TP cannot run anything on a learner’s
machine. The remaining risks are poisoned data files, the rare downloadable checker, and
the website itself.


### 6.1 Malicious or unsafe TP content
 • Learners download only plain-format data files. No scripts, notebooks, installers or
   archives that contain executables.
 • CI rejects disallowed formats (pickle files, macro-enabled Office files, executables,
   shortcuts) and checks that each file’s real type matches its extension.
 • Maintainer review is mandatory for everything under tps/ (CODEOWNERS plus
   branch protection, no self-merge).
 • CSV cells that start with =, +, - or @ are rejected or escaped, because spreadsheet
   programs can run them as formulas.
 • Size caps and decompression limits apply to every data pack.
 • The site never asks learners to run anything, except the optional reviewed checker
   described in 6.2.


### 6.2 Data packs and the optional checker
 • CI builds every data pack from the reviewed folder, and its SHA-256 checksum is
   shown on the page.
 • A downloadable checker is an exception, not the default. It must be one short,
   readable file with no network access, no third-party dependencies and no file access
   outside the working folder. A maintainer reviews it, the page flags it, and running it in
   a container is recommended.
 • The optional command-line tool (later phase) only downloads data packs and verifies
   checksums. It runs nothing automatically and is published on npm with two-factor
   authentication and provenance.
 • Releases are tagged and reproducible.
### 6.3 Website
 • Sanitize rendered Markdown and disallow raw HTML from contributors.
 • Strict Content Security Policy, HSTS and the standard security headers. The in-
   browser check needs no network access, so outgoing connections can be blocked on
   practice pages.
 • The check reads the dropped file in the browser, enforces a size limit, parses it as data
   (never evaluates it) and shows results as plain text. The file is never uploaded.
 • No third-party scripts at launch, with one exception: the comment widget, loaded in a
   frame only when the learner opens the discussion. Libraries are pinned to exact
   versions.


### 6.4 Uploads (Option B)
 • Uploaded PDFs and Word files are never processed automatically. Maintainers open
   and convert them by hand.
 • Treat attachments as untrusted files and convert them on an isolated machine.

### 6.5 Data and privacy
 • Prefer synthetic datasets. Real data must be licensed for redistribution and contain no
   personal information.
 • Expected results are stored as salted hashes in the check configuration, so they
   cannot be read directly from the page. A determined learner can still work around
   this, which is acceptable for a learning site.
 • localStorage holds progress only. No personal data is collected at launch.

### 6.6 Accounts and infrastructure
 • Two-factor authentication for all maintainers, least-privilege access, secret scanning,
   no secrets in the repository.
 • A SECURITY.md with a private reporting channel and a response commitment.
 • Environment configuration: the static v1 site requires no `.env` file. Do not create or
    commit a `.env` containing secrets. When local tooling later requires environment
    variables, document their names and safe placeholder values in `.env.example`, and
    ignore real `.env` files in Git. Deployment credentials belong in GitHub Actions
    secrets, never in committed files. Public identifiers used by browser features are
    configuration, not secrets.

### 6.7 Community and previews
 • Preview builds for pull requests run without access to secrets, so contributed content
   never runs with the project’s credentials.
 • Previews are served from a separate domain from the production site, so a malicious
   preview cannot read production storage or cookies.
• The comment widget loads in a frame only when the learner opens the discussion, and
   the Content Security Policy allows only its domain.
 • GitHub handles sign-in entirely. The site never sees passwords and stores no access
   tokens.
 • Abuse handling: a Code of Conduct, GitHub’s report flow, and moderators who can
   hide, lock or delete threads and requests.
 • Roles use GitHub permissions (write access for reviewers, admin only for
   maintainers), and two-factor authentication is required for the organization.


### 6.8 CI isolation policy
Executable Project TP reference solutions are contributor-written code, so running them is treated as running untrusted code. Exercise Set answers and query text are reviewed as content and are not executed by CI.
- Static checks validate schema, data files, licenses and the committed sample deliverable. They run on every pull request and never execute contributed code. Reference-solution execution is a separate job.
- The execution job runs on an ephemeral GitHub-hosted runner, only for pull_request events and never pull_request_target. It has read-only repository permissions and no secrets. The solution container has network access disabled, CPU, memory and time limits, a read-only repository copy and one writable output folder.
- Solutions use only supported languages and packages in a pinned base image. Nothing is installed while a solution runs; adding a package is a maintainer decision.
- Every pull request that changes solution code requires reviewer or maintainer approval before the execution job runs. Reviewers inspect the change first. This applies to established contributors as well as first-time contributors.
- Deployment runs only after merge, builds pages and data packs from reviewed files, and never executes solutions. Deployment credentials are unavailable to the execution job.
- The job retains only the produced deliverable and pass or fail report, then discards the environment.

## 7. Performance

### 7.1 Budgets
 • Lighthouse performance, accessibility and best-practices scores of 95 or higher on
   key pages.
 • Largest Contentful Paint under 2.5 seconds on a mid-range phone over 4G.
 • Under 100 KB of JavaScript on content pages, and no JavaScript required to read a TP.
 • Data packs capped at 25 MB per TP, and the in-browser check finishes in under 2
   seconds for result files up to 10 MB. Larger data lives in release assets with
   checksums.


### 7.2 Strategies
 • Pre-render everything and serve from a CDN with long-lived caching for hashed
   assets.
 • Load the search index only when search is opened.
 • Optimize and lazy-load images. Use system fonts or self-hosted subsets.
 • Cache dependencies in CI and build incrementally so build time stays flat as TPs grow.
 • Generate PDFs and data packs only for changed TPs.


## 8. Licensing
 • Code (site, scripts, the optional command-line tool, and reference solution code
   inside TPs): MIT, so anyone can reuse solution code freely.
 • TP content (READMEs, assets, check configurations and the written rationale of
   solutions): CC BY-SA 4.0. Adaptations of a TP must stay under the same license. A
   learner’s own solution is their work and is not affected.
 • Datasets: every file in data/ has its own entry in the datasets list of the front matter
   (path, license, source, author), and its license must be compatible with CC BY-SA 4.0
   (public domain, CC0, CC BY, CC BY-SA, or synthetic data created by the author).
   Anything else is reviewed case by case. Non-commercial or no-derivatives data is
   rejected. CI fails if a file in data/ has no entry, the data pack includes a generated
   ATTRIBUTION file, and each practice page lists dataset sources and licenses.
 • Contributions: contributors keep their copyright and confirm they own the material or
    have permission to license it under the applicable terms. TP text, non-code assets,
    check configurations, and written rationale use CC BY-SA 4.0; software and reference
    solution code use MIT. Use a rights checkbox on every PR and issue form or DCO sign-off.
• Name and logo are not covered by either license.
 • The repository carries LICENSE and CONTENT_LICENSE.md, and each practice page
    shows its license and author credit.


## 9. Implementation Phases
Time estimates are rough, for one person working part-time.


### Phase 0: Foundations (about 1 week)
Goal: lock the decisions that are expensive to change later.

 1. Confirm the Tepeka name, `tepeka.dev` domain, and `tepewiki` GitHub organization.
    Defer npm and PyPI name checks until a package is planned (Phase 6).
 2. Create the GitHub organization and the monorepo. Enable branch protection, two-
    factor authentication, secret scanning and Dependabot.
 3. Add LICENSE (MIT), CONTENT_LICENSE.md (CC BY-SA 4.0), CONTRIBUTING.md,
    CODE_OF_CONDUCT.md and SECURITY.md.
 4. Write the front matter JSON Schema and the README template.
 5. Confirm the launch subdomain after a short competitor review. Current proposal:
    data investigations.
 6. Accepted: the security controls in section 6 and performance targets in section 7 are
    MVP acceptance criteria.

Exit criteria: repo exists, schema and templates are committed, the launch subdomain is
chosen.


### Phase 1: Content pilot (about 4 weeks)
Goal: prove both practice formats are engaging before building the platform.

 1. Create realistic datasets, preferably synthetic, with no personal data and a declared
    license.
 2. Write three Project TPs around one story, one per level, with data, deliverable contracts,
    checks and reference solutions. Also pilot one Exercise Set with short ordered questions.
 3. Build the CI jobs: static checks, plus the sandboxed run of the reference solution
    (section 6.8), which must pass every check while an empty or wrong output fails.
 4. Give the specifications and data to 5 to 10 beta learners, and compare their output
    files with the expected results yourself. Record completion time, blockers and
    confusing parts.
5. Revise the template, the deliverable contracts and the checks, especially for the hard
    TP.

Exit criteria: at least three beta learners complete the hard TP, and their feedback is
folded into the templates.


### Phase 2: Platform MVP (about 4 weeks)
Goal: a usable site on top of the pilot content. The command-line tool is out of scope until
Phase 6.

 1. Scaffold the site and load Project TPs and Exercise Sets from their folders through
    schema-validated content collections.
 2. Build the home, domain, subdomain and content pages with type, level, tags and time.
 3. Add the print stylesheet, CI-generated PDFs, and CI-built data packs with checksums.
 4. Implement progressive hints and the solution toggle with confirmation.
 5. Build the Project TP file checker and per-question Exercise Set answer checks, including
    safe parsing and the normalization rules in sections 3.5-3.7.
 6. Add static search and filters.
 7. Add localStorage progress with export and import.
 8. Deploy to free hosting with preview deployments for every PR.

Exit criteria: performance budgets are met, and a learner can go from the landing page to
the data pack in under two minutes and see per-check feedback after dropping a result
file.


### Phase 3: Hardening (about 2 weeks)
Goal: make the platform safe to open to strangers.

 1. Set the Content Security Policy and security headers. Sanitize Markdown.
 2. Add CODEOWNERS and required reviews for tps/. The CLI is out of scope until Phase 6.
 3. Add CI checks: schema validation, link check, secret scan, dependency review, and
    data-file checks (allowed formats, real file type, size caps, spreadsheet formula
    injection).
 4. Pin dependencies. Test the in-browser check against oversized, malformed and
    hostile files.
 5. Run accessibility checks (automated plus keyboard-only) against WCAG 2.2 AA.
 6. Run a performance audit and dataset size checks.
7. Review the threat model and test the SECURITY.md reporting process.

Exit criteria: all CI gates are required for merge, and the audits pass.


### Phase 4: Contribution system (about 2 weeks)
Goal: let others add TPs safely and cheaply.

 1. Write the PR template and the review checklist (rights, license, deliverable contract,
    checks, level rubric).
 2. Build the Option B issue form with the rights checkbox and attachment instructions,
    plus the labeling workflow.
 3. Write the maintainer guide: converting PDF or Word to Markdown, and reviewing
    against the rubric.
 4. Add separate Project TP and Exercise Set template folders.
 5. Set up the community tools: the comments repository with giscus, the practice-item request
    issue form with its labels, the scheduled board build, and the stale-claim and stale-
    draft Actions.
 6. Add the Improve this TP and Submit a TP buttons, and write the roles and tier rules
    (section 4.9) into CONTRIBUTING.md.
 7. Recruit two or three trusted reviewers and name a steward for the launch subdomain.

Exit criteria: an outside contributor can submit a TP without help, and it gets reviewed
within a defined time.


### Phase 5: Public launch (about 2 weeks)
Goal: ship with enough content to be worth sharing.

1. Reach at least 10 Verified practice items in the launch subdomain, spanning both formats
   and all three difficulty levels.
 2. Enable cookieless analytics and a visible feedback link.
 3. Write the README, a launch post and a short demo recording.
 4. Launch in stages: GitHub, dev.to, Reddit, LinkedIn and student communities first, then
    Show HN and Product Hunt once the experience is stable.
 5. Triage issues daily for the first two weeks.

Metrics: TP starts, completion rate per level, time to first test, stars, contributors.
### Phase 6: Growth (after launch)
Add a second subdomain, a weekly challenge, shareable badges, an optional command-
line tool that only downloads data packs and verifies checksums, optional accounts, and
community solutions. Expand to the next domain only after the first subdomain shows
healthy completion rates.


### Phase 7: Monetization (later, not at launch)
Evaluate options such as paid advanced tracks, verified certificates, sponsorship or a pro
tier. Check each against the CC BY-SA 4.0 content license before committing. Core TPs
stay free and open.


## 10. Testing Strategy
 • TP validation (CI): schema check, the reference solution passes every check, an
    empty or wrong output fails, license and data-file checks.
 • In-browser check: unit tests for parsing, hashing and comparison, plus tests with
    oversized, malformed and hostile files.
 • Site: build check, link check, visual and accessibility checks on key pages.
 • Beta review: every new subdomain is piloted with real learners before launch.


## 11. Risks and Mitigations

 Risk                                     Mitigation

 Malicious contribution                   Mandatory review, data-file format checks, no
                                          downloadable code by default

 Not enough high-quality TPs              Pilot first, strict template, CI verification, small
                                          launch scope

 TPs that are hard to check               Deliverable contract, checks and a self-review
 automatically                            checklist, tested in the pilot

 Dataset license problems                 Prefer synthetic data, per-dataset license in front
                                          matter
Risk                                    Mitigation

 Solutions copied or checks bypassed     Hints first, confirmation step; the check is
                                         feedback, not certification, so this cannot be fully
                                         prevented

 Strong competitors                      Compete on realism and the hard level, not on
                                         volume

 Maintainer burnout                      Automation, trusted reviewers and subdomain
                                         stewards, narrow scope, stale-claim and stale-
                                         draft cleanup

 CC BY-SA friction for later             Decide before launch, document it, keep the core
 monetization                            free




## 12. Open Questions
 • Final project name.
 • Confirm the launch subdomain (data investigations is the current proposal).
 • Design-quality rubric for harder TPs: self-assessed, community-reviewed, or both.
 • Confirm the license split in section 8: MIT for solution code, CC BY-SA 4.0 for TP text
    and assets.
 • Datasets inside the repo or as release assets.
 • Moderation policy for community solutions after launch.


## 13. Diagrams
These diagrams summarize the flows and structures described in the sections above.


### 13.1 Sequence: a learner solves and checks a TP
Related sections: 4.1, 4.2 and 4.6.
sequence · learner, website, browser check

The learner downloads only data, works with their own tools, and checks the result in the
page. Nothing is uploaded.


### 13.2 Sequence: contributing and reviewing a TP
Related sections: 4.4, 4.8 and 4.9.
sequence · contributor to live TP

Every change reaches the site through a pull request, automated checks and a reviewer.


### 13.3 Activity: how a TP moves between tiers
Related section: 4.9.
activity · tier decisions

An item is promoted only by pull request, so each tier change is reviewed and recorded.


### 13.4 Activity: the life of a request
Related section: 4.7.
activity · request lifecycle

A claim that goes quiet for 14 days is released so someone else can take it.


### 13.5 Content model
Related sections: 2 and 3.
content model · a TP and its parts

Every part except README.md is optional, but a TP needs checks and a solution to be
verified.
