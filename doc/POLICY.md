# Implementation Policies

finance-dashboard is a single Python web application, so this policy is stated
directly for Python rather than separating a shared section from per-language
ones.

This document stands on its own. It is the whole implementation policy of this
repository, and no rule here is completed by a document kept somewhere else. A
subject it does not cover is a gap in this document, to be filled here rather
than looked up elsewhere.

The Invariants below decide over the rest of it.

---

## 0. Governing Principle

**Simplicity is robustness.**

This is the governing principle for every rule below. It does not authorize
dropping required behavior, compatibility, security, safety, documentation, or
validation. It requires satisfying those requirements with no more complexity
than the actual problem justifies.

Complexity is itself a source of failure, compatibility risk, operational risk,
security risk, and maintenance cost. Do not add a branch, state variable,
helper, abstraction, dependency, network boundary, retry, fallback, validation,
configuration state, or framework unless the specification requires it or it
addresses a realistic failure mode with meaningful consequence.

Do not re-check a condition already guaranteed by a preceding successful
operation or an established invariant. Do not create a layer merely to resemble
a possible future architecture.

When two designs satisfy the same requirements, choose the one with less
control flow, less state, fewer dependencies, fewer side effects, fewer moving
parts, and fewer operational assumptions. Simplicity is judged by the number of
necessary concepts and behaviors, not by line count alone.

**Write in natural English.**

All English text must follow standard English grammar, usage, and idiom.
Write clear, natural sentences that readers can understand without relying
on conventions or shorthand specific to programmers. Use technical terms
where necessary, but avoid unnatural phrasing, unnecessary metaphors,
personification, and excessive abbreviation.

Do not use semicolons in prose. Use separate sentences or restructure the
sentence instead. Semicolons are permitted only when required by programming
language syntax, machine-readable formats, or other unavoidable requirements,
such as preserving a verbatim quotation. Stylistic preference alone does not
justify their use.

This principle applies to all English text, including source code comments,
docstrings, help text, diagnostic messages, log messages, documentation,
commit messages, pull request titles and descriptions, and version histories.

## 1. General Policy

### 1.1 Purpose and Scope

- **This application is a private dashboard.** It exists so that one person can
  read their own investment analysis. It is not a public web service, not a
  product, and not a way of publishing market data. Every rule below is written
  on that assumption, and a change that would only make sense for a service with
  users other than its operator is out of scope by definition.
- **The data it displays is licensed, and the code is not the data.** The
  figures originate from the J-Quants API under terms that permit personal
  analysis and prohibit redistributing the data or providing a continuing
  analysis service to a third party. This repository is published under the GPL
  or the LGPL. That covers the source code and confers nothing whatever on the
  data put through it. The two questions are answered by two different
  documents and must never be conflated in one.
- **Consequences that are binding here.** The dashboard is not deployed
  to the open internet without access control. The `/data` route is
  protected wherever the HTML is protected. This application does not
  accept, store, or read API keys. No market data, holding, or credential
  is committed to this repository, including as a test fixture.
- **`public/data` is a path, not a permission.** The name is inherited from the
  Sinatra application that served static files from `public/`. It carries no
  implication that the data may be published, and renaming it would change
  nothing about the terms the data came under while breaking every existing
  deployment, symbolic link and `/data` route. It stays.
- This document decides how the repository is implemented: the coding rules, the
  responsibilities of the modules and the direction of dependency between them,
  the handling of settings and credentials, the treatment of the files this
  application reads, the approach to tests and documentation, and the criteria
  by which a change is judged.
- It applies to everything committed here: the Python modules, the templates,
  the stylesheet, the JavaScript this repository wrote, the tests, the
  deployment files and the documents. It does not apply to the vendored
  third-party assets, which are not edited at all.
- What this application reads and the rules it reads by belong to
  [`DATA_CONTRACT.md`](DATA_CONTRACT.md). How it is composed and what happens
  during a request belong to [`ARCHITECTURE.md`](ARCHITECTURE.md). How it is
  installed and operated belongs to [`DEPLOYMENT.md`](DEPLOYMENT.md). This
  document does not restate them. It decides how they are carried out.

### 1.2 Invariants

These lines are not crossed by a setting or by an extension.

- **Do not write into the data directory.** This application has no code path
  that opens a generated file for writing. The pipeline owns that directory.
- **Do not compute what the pipeline computes.** No indicator is calculated
  here, no model applied, no price fetched. A number shown on a page was read
  from a file. Where a value is wanted that does not exist, it is added to the
  pipeline and to the data contract, not derived in a template.
- **Do not introduce a database, a migration or a background job.** State that
  survives a request is a signed cookie and a stamped read-through cache, and
  nothing more.
- **Do not add a build step.** No `package.json`, no bundler, no transpiler, no
  Node.js in the build or the deployment. Assets are vendored as they are
  served.
- **Do not fetch a third-party asset at page load.** Stylesheets and scripts are
  served from this repository, so that the dashboard works on a host with no
  outbound access and no third party is told who is looking at it.
- **Do not make an outbound request.** This application contacts nothing. The
  external links on a page are hrefs the reader may follow. They are never
  fetched, checked or proxied here. In particular it never calls the market
  data API the pipeline fetches from, and never holds its API key: a test
  asserts that no module here names the endpoint, the credential or an HTTP
  client.
- **Do not present delayed data as current.** The source publishes in arrears.
  Every page states the source and the last trading day the data covers, taken
  from `data_source.txt`. Where that is absent the page says the age is unknown.
  No date is ever substituted for another, and no figure is carried forward,
  interpolated or invented to fill a gap.
- **Do not fail a page over a missing or malformed data file.** The pipeline and
  the dashboard are deployed and restarted independently. A missing file is a
  warning and an empty table.

### 1.3 Design Philosophy

- Prioritize clarity, portability, and explicit control over convenience.
- Favor predictable behavior and long-term maintainability.
- Render on the server. A page arrives complete, and JavaScript is an
  enhancement of one table rather than the mechanism of the site.
- Keep presentation as data. A table is a tuple of column definitions, not
  markup repeated once per column, so a threshold is changed in one place.
- Keep the templates free of decisions. Everything a template prints was decided
  by a module above it.
- The measure of this application is that it renders the pipeline's output
  faithfully and stays up while the pipeline rewrites underneath it.

Use `must`, `always`, and `never` only for invariants that admit no reasonable
exception. Express preferences and situational decisions with `prefer`,
`should`, or other qualified wording.

Do not apply a rule literally where doing so would defeat the repository's
stated purpose, intended behavior, compatibility, safety, or approved change
scope.

Where the applicable specifications and policy leave a legitimate choice
open, an explicit maintainer decision governs that choice. General
conventions do not override it.

Documentation work, policy work, review, diagnostics, cleanup, or another
task whose stated scope does not include an implementation change must not
expand into one merely because an improvement opportunity is discovered.

Before changing established behavior, weigh the probability and impact of the
failure being prevented against the added complexity, new failure modes,
compatibility risk, operational cost, maintenance cost, and rollback cost.

A safety-motivated change is not automatically justified by Safety having
priority over Efficiency. Added complexity can itself create new failure
modes, compatibility risk, operational risk, and maintenance cost. Evaluate
the proposed change as a whole.

Behavior that has operated reliably over time is evidence and has value of
its own. Do not refactor established infrastructure merely because another
design appears cleaner, more modern, or more defensive.

An implementation change is made only when that change has been explicitly
chosen as part of the work being performed. Before deployment, validate it in
the supported and representative environments affected by the change. A
successful check in one convenient environment is not sufficient evidence for
a change whose compatibility risk extends to other supported environments.

### 1.4 The Modules and the Direction of Dependency

The component topology is defined in
[`ARCHITECTURE.md`](ARCHITECTURE.md). Preserve its dependency direction.

- A module never imports one above it. `data.py` takes a directory and a code,
  never a `Request`.
- **`main.py` is the only module that knows about HTTP.** No other module
  imports FastAPI, reads a request or builds a response.
- **`config.py` is the only module that reads the environment.** A `Settings` is
  resolved at an entry point and passed down. A module that needs a setting
  receives it.
- **`data.py` is the only module that opens a generated file.** Nothing else
  reads the data directory.
- **`formatting.py` imports nothing from the package.** It is the bottom, and
  stays testable a value at a time.
- Importing the package must have no side effect: no configuration read, no
  directory resolved, no port bound. `create_app()` builds an application. The
  module-level `app` is constructed lazily.

### 1.5 The Data Files

- The formats are a published interface, not an implementation detail. See
  [`DATA_CONTRACT.md`](DATA_CONTRACT.md), and change it in the same commit as
  the code that reads differently.
- The summary files are read positionally. The column tuples in `data.py` and
  `DATA_CONTRACT.md` define the contract. Change both together so that the
  implementation and its documentation cannot disagree.
- Parsing is tolerant by design. A conversion returns a fallback rather than
  raising, because the leading rows of an indicator file are empty by
  construction. Do not "fix" that by making conversions strict.
- Every read goes through the stamped cache. Do not add a code path that opens a
  generated file directly.

### 1.6 Configuration

- Every setting has an environment variable prefixed `FINANCE_DASHBOARD_`, and
  most have a `config.yml` key. The environment wins, so that a credential can
  reach the service without being written into the deployment directory.
- A setting has a default, or a documented consequence for being unset. A new
  setting is added to `config.py`, the README table, and `DEPLOYMENT.md` where
  it affects the deployment, in the same change.
- A missing or empty configuration file is not an error.
- A YAML syntax error, a non-mapping top level, or a non-null auth/session/data
  section that is not a mapping stops startup.
- A non-null YAML value selected for auth.username, auth.password,
  auth.password_sha256 or session.secret_key must be a string. Environment
  overrides keep precedence, so an overridden YAML scalar is not separately
  rejected.
- Null or omitted optional values and unknown keys remain tolerated. Do not add
  semantic validation of password-digest syntax, data-directory existence,
  root-path form or unrelated values merely to make configuration stricter.
- Credentials are compared with `hmac.compare_digest`, never with `==`.
- No credential, key or digest is logged, rendered into a page, or written into
  an error message.

### 1.7 Logging and Output

- No module prints. Everything logs, through `logging.getLogger(__name__)`.
- Output goes to stdout and is captured by systemd. There is no log file to
  rotate.
- A missing data file logs a warning naming the path. That warning is the first
  thing an operator greps for, and it is not lowered to debug.
- Treat the state of an operation, whether processing continues, and whether a
  message is emitted as separate decisions. A normal tolerated state, no-op, or
  inapplicable path may be silent. It is not a warning merely because no work
  was done.
- Use a warning only for a degraded but recoverable condition that an operator
  should know about. The missing-data-file warning above is such an explicit
  repository contract and remains unchanged. Do not add messages merely to
  record ordinary branch decisions.

### 1.8 Errors

- A route validates a stock code before it reaches a file name. Path parameters
  are constrained by pattern at the route, and `data.is_valid_code` checks again
  at the boundary.
- A stock with no data is a 303 to the placeholder view, not a 404 and not a
  500. A code on the listing whose files have not been produced is an ordinary
  state.
- An unknown path is a 404. A malformed code is rejected by the route.
- No traceback, path or setting reaches the browser.
- A condition that prevents the application from establishing a correct and
  safe operating state stops the affected startup or request path. Do not turn
  such a failure into a warning merely to keep the service moving.

### 1.9 Judging a Change

Before accepting a change, ask whether it is the smallest coherent change that
serves its purpose, whether it alters behavior outside that purpose, whether it
adds an unnecessary dependency or side effect, whether it exposes private
information, and whether directly affected documentation remains correct.

A change is judged by whether it:

- keeps every invariant in 1.2;
- leaves the data contract intact, or changes it deliberately, on both sides, in
  the same commit;
- keeps the URL layout, or has a reason worth a broken bookmark;
- carries its documentation in the same commit;
- passes `pytest` and `ruff check .`

#### 1.9.1 Pull Request Scope and History

A pull request carries one coherent higher-level purpose, which may require
coordinated changes across several files or responsibilities.

Do not split one approved purpose mechanically by individual finding, file,
or review comment, and do not include unrelated cleanup, formatting, or
feature work.

Represent one coherent change as one commit and amend review corrections
instead of accumulating follow-up commits.

Rewriting the history of a branch under review requires an explicit
instruction from the maintainer. When such a rewrite is authorized, use
`--force-with-lease` and limit the operation to the branch under review.

Check the final branch against its base to remove abandoned intermediate
wording and work. Merge only with explicit maintainer approval.

Unless explicitly instructed otherwise by the maintainer, an automated agent
must commit authorized changes to a work branch and submit them through a
pull request targeting the approved base branch.

An automated agent must not commit or push directly to `master` without
explicit instructions from the maintainer authorizing that operation.

Creating or updating a pull request does not authorize the agent to merge it
or enable auto-merge. Either action requires an explicit instruction from
the maintainer.

Authorization for one operation does not imply authorization for another.
These rules do not change a human maintainer's authority.

---

## 2. Python Policy

### 2.1 Structure

- Python 3.9 or later. The floor is set by `requires-python` in
  `pyproject.toml`. Do not use syntax the floor does not have.
- Dependencies are declared in `pyproject.toml` with lower bounds, and installed
  with `pip install .`. There is no `requirements.txt`.
- A new runtime dependency needs a reason beyond convenience. The dependency
  list is short and is meant to stay so.
- Type hints on function signatures. `ruff` is configured with `E`, `F`, `I` and
  `W` at a line length of 100, and its ordering is the import order.

### 2.2 Program Structure

- `str.format()` rather than f-strings, matching this repository's house style.
- Module level constants are upper case and grouped at the top, after the
  imports.
- A helper private to a module is prefixed with an underscore.
- Prefer a named tuple over a dictionary for a fixed shape.

### 2.3 Templates and Assets

- Templates loop and print. A template that decides something is a module's
  responsibility that leaked.
- The stylesheet is hand written and served as it is. The JavaScript this
  repository wrote is one file. It is a plain ES5-compatible script with no build
  step and no dependency beyond the vendored Grid.js.
- Vendored third-party assets are not edited. They are replaced wholesale by a
  newer release, and their licenses are recorded in the README.
- Japanese appears in the interface where it is the label a reader expects — a
  column caption, a link name, a company name. Code, comments and documents are
  English.

### 2.4 Testing

- `pytest`, from the repository root. Test files are named `*_test.py`.
- A test builds its own data directory under `tmp_path`. No test reads the
  configured data directory, reads `config.yml`, or writes outside the temporary
  tree, so the suite runs on a host where the pipeline has never run.
- The fixtures in `test/conftest.py` are the data contract written down. A
  change to a format changes them in the same commit.
- The cache is cleared around a fixture, because the loaders cache per path.
- Test data is invented. No real holding, price or portfolio appears in this
  repository.
- New Python application behaviour arrives with a test. A Python bug fix arrives
  with the test that would have caught it.
- Do not add automated test code for shell scripts. Validate shell changes with
  shell syntax checks and review or direct command-level verification of the
  changed behaviour.

### 2.5 Documentation and Versioning

Every module carries a header block in this order: `Description`, the standard
`Author`, `Source Code`, `License`, `Contact` block, `Usage` and `Options`
(executables only), `Environment Variables` (`config.py` only), `Requirements`,
`Version History`. Test modules carry `Test Cases` after `Description`.

- The `Description` is what makes the file readable on its own. It states why
  the module exists, which responsibility it holds, what it consumes and what it
  produces, and which modules or external systems it touches. It is not a list
  of the functions below it, which the code already carries.
- Public functions carry a docstring. Self-evident code does not get a comment
  restating it. A comment explains why, where the why is not obvious.
- Documentation is updated in the same change as the behaviour it describes.
- The README is the entrance and `doc/` holds the detail. Do not answer the same
  question in both.
- Comments, docstrings and documents are in English.

Write English explanatory prose in clear, natural sentences. Do not replace a
sentence with a label and a colon, a status prefix such as `Implement:` or
`Incompatible:`, a symbol, or an unexplained abbreviation.

Apply this to English prose in comments, docstrings, documentation, version
histories, release notes, commit messages, and pull request descriptions.

This rule does not alter the established forms of headings, list labels,
tables, code, configuration syntax, machine-readable fields, literal
interface strings, or non-English content required by the repository's
purpose.

Wrap ordinary prose at approximately 80 columns where practical. Preserve
the logical structure of paragraphs, lists, and other document elements.
Do not break URLs, code, tables, identifiers, or other elements whose
structure requires a longer line.

Shared boilerplate must retain its common wording, line breaks, blank lines,
and formatting. Do not reformat it independently in individual repositories.
Its established common form takes precedence over the ordinary line-wrapping
guideline.

Do not rewrite historical entries or unrelated text merely to align their
style.

A concrete specification has exactly one authoritative home appropriate to the
responsibility that owns it. Other documents may link to or summarize that
specification for navigation, but they do not create a competing normative
copy.

The implementation is the primary evidence of what currently happens. It is
not, by itself, proof that the current behavior is the intended specification.

When implementation and documentation disagree, compare the implementation,
documented interface, component header, history, existing design, and
maintenance intent. If the implementation contains a regression, do not adopt
that regression as the specification merely because it is present in the
current code.

A comment preserves a reason, constraint, non-obvious intent, or decision that
a later change could otherwise undo. Do not use comments merely to restate code
whose operation is already evident.

#### 2.5.1 When to Bump a Module Version

- These rules apply to the `Version History` in each module header. Repository
  release versions and Git tags follow the separate rules below.
- Do not bump the version mechanically every time a file is touched. Decide
  based on the nature of the change:
  - Documentation-only, comment-only and formatting-only changes (help text,
    README/POLICY/VERSIONS wording, whitespace and layout, with no effect on
    behaviour) do not bump the version.
  - A module version moves on a version-worthy behaviour or specification
    change, and the calendar date bounds how many versions may result. A
    versioned unit must not have more than one version number for the same
    calendar date. This rule has no exception.
  - If another version-worthy change is made on a date already used by the
    newest entry, do not create another version. Keep one version for that
    date and rewrite the existing entry to describe the completed state,
    whether or not the new change is related to the one already recorded.
  - Separate commits, pull requests, independent features, bug fixes,
    security fixes, compatibility changes, breaking changes, or release units
    do not permit another version number on the same date. Coherence and
    independence may decide pull request scope or bullet grouping, but they
    never override the one-version-per-calendar-day rule.
  - On a later date, follow-up work that completes, corrects, or hardens the
    same newest change unit stays in that version even when it is made in
    another commit or pull request. Update the entry date to the date the
    completed unit reached its current form and rewrite the description to
    summarize the whole change. A later-date change that is independent of the
    newest entry starts a new version. The same-date rule above always
    applies first.
  - An internal cleanup or refactor that preserves observable behaviour does
    not by itself bump the version.
  - If an independent version has intervened, a later fix to an older change
    is a new change unit rather than a retroactive rewrite across that
    intervening version.
  - Finalizing only the release date of an entry that already exists, such as
    changing `TBD` to the actual date, is not by itself a new change. Classify
    that entry as version-only or as containing real changes based on what it
    actually contains, not on the date edit.
- A `Version History` entry is written as `vX.Y YYYY-MM-DD`, newest first, and
  the date is the date of the change.
- Each entry's description is at most two lines, and a single line at or
  under 80 columns is preferred whenever practical.
- The first entry, at the lowest version the file's own history reaches,
  reads only `Initial release.` and nothing else.

#### 2.5.2 Source File Version Numbering

These rules apply to individual source files that carry their own version
history. Repository release versions are governed separately.

- Source file versions use a two-level `major.minor` scheme.
- When incrementing `minor` would reach `10`, roll over instead: increment
  `major` by 1 and reset `minor` to `0` (for example `v0.9` -> `v1.0`,
  `v1.9` -> `v2.0`, `v2.9` -> `v3.0`).
- Do not continue `minor` past `9` as in standard semantic versioning
  (do not use `v1.10`, `v1.11`, ...).
- Raising `major` for a reason other than the rollover is a decision the
  maintainer makes, not one this document derives from the change.
- Removing or renaming an option, changing what an existing argument means,
  changing a default so that an unchanged invocation does something else, and
  changing how a path or a configuration value is resolved are all incompatible
  changes. Say so in the `Version History` entry, so that the number the change
  is released under can be chosen knowing that.

#### 2.5.3 Repository Versioning

- Repository release versions are independent of individual module versions.
- Record repository release versions in [`VERSIONS`](VERSIONS) and use the same
  versions for Git tags.
- Repository release versions may use a three-level `major.minor.patch` scheme.
- Work that is not released yet takes no version of its own: it belongs to the
  entry already standing at the top of `doc/VERSIONS`.
- An unreleased entry carries `(Release Date: TBD)`, and its version number
  stays provisional until it ships. An entry opened as
  `v1.0.1 (Release Date: TBD)` may be released under a different number once
  what accumulated in it is known. Its final number is decided then.
- Replacing `TBD` with the actual release date is the release itself, not a
  change to record in the entry.
- A repository that has not yet made its first release is in its initial
  construction stage, and that stage takes no entry here. Typically this is the
  state while `v1.0` is the first release and the repository still stands below
  it, or `v1.0` itself is unreleased. The changes made while building up to that
  release are not accumulated in `doc/VERSIONS` one by one: the file is the
  record of released versions, not of the construction that precedes the first
  of them, and its first entry is written when that release is made.
- A documentation-only change takes no `doc/VERSIONS` entry, unless its scale
  makes it worth one line saying so.
- The version declared in `pyproject.toml`, the one exposed as
  `finance_dashboard.__version__`, and the one `finance-dashboard --version`
  prints are the repository release version. They are one number and are changed
  together.
- File-level `Version History` and the repository-level `doc/VERSIONS` are
  maintained independently. A repository release entry does not raise a
  module version, and a module version change does not by itself require a
  repository release entry. Record externally meaningful or architecturally
  significant changes in `doc/VERSIONS` in accordance with its Version
  History Guidelines. An architecturally significant change is recorded
  even when it does not alter externally observable behavior.

#### 2.5.4 doc/VERSIONS Structure

- `doc/VERSIONS` must read as a version-level summary of overall changes, not a
  raw commit log. It tells a reader what a release changed. It is not the place
  to transcribe how that work happened to be committed.
- Each entry opens with a heading of the form `vX.Y.Z (YYYY-MM-DD)`, or
  `vX.Y.Z (Release Date: TBD)` while it is unreleased, underlined with `-`
  characters, followed by one `-` bullet per change.
- Use UTF-8.

##### 2.5.4.1 One Change per Line

- Write one coherent change per bullet, at most two physical lines.
- A single line at or under 80 columns is preferred whenever practical.
  Names and identifiers necessary to describe the change may pass 80 columns
  on the bullet's one or two lines when they cannot be shortened without
  losing meaning.
- When a version history already exists, balance a new entry against the
  length of the existing lines, so that the whole file stays consistent.
  Holding to the form this file has settled on comes before the two-line,
  80-column limit above, and leaves that limit standing wherever no such
  form exists.
- Bullets written before this rule are left as they stand. The rule applies
  to what is written from now on.
- `doc/VERSIONS` carries these guidelines again at its foot, and an entry
  written into it follows the limit recorded there.
- The first version recorded here is a release of a substantially revised
  existing system, not its initial release. Preserve the existing entry for
  that version and do not replace it with "Initial release."

##### 2.5.4.2 Shortening a Long Entry

- When a bullet runs long, the first move is to abstract it, not to reach for
  the second line the two-line limit allows. Drop the implementation detail,
  the examples, the reason and the secondary effects, and state what the
  change is. Wrap onto the second line only when the abstracted bullet still
  exceeds 80 columns.
- Keep what a reader of the release cannot reconstruct without it: what was
  changed, what is now observably different from outside, what it does to
  compatibility, what it does to safety, and the identifiers someone would
  search for.
- A bullet that is long because it names what it must name stays long. Do not
  cut a file name, an option name or a configuration key to reach a column
  count.

##### 2.5.4.3 Grouping and Order

- When multiple changes to the same file within one version are really one
  coherent change, merge them into a single bullet instead of listing them
  separately. Changes that serve one purpose are described together even when
  they touch several files.
- Changes to one file that carry independent meaning are not forced together.
  Coherence decides, not the file name.
- When changes are independent, still place entries that touch the same file or
  the same feature near each other, so that each version's entry reads as a
  coherent, reviewable whole rather than an unordered sequence of unrelated
  lines.
- An independent change that belongs with nothing already listed is appended to
  the end of the current version's entry.
- Order within a version serves the reader, not the commit history. Do not
  preserve commit order at the cost of the entry reading as a whole.

### 2.6 Shell Scripts

- POSIX `sh`, not bash. `deploy.sh` is the only script here.
- It checks its required commands before doing anything, and exits 127 naming a
  missing one.
- Every step that can fail is followed by a non-zero exit. A deployment that
  half-succeeded reports failure.
- `-h` and `--help` print the header block, which is therefore the usage text
  and cannot drift from it.

### 2.7 License

Follow the applicable terms in [`LICENSE.md`](LICENSE.md),
[`COPYING`](COPYING), and [`COPYING.LESSER`](COPYING.LESSER). Those documents
are the authority for repository licensing. This policy governs how source
headers, packaging metadata, and dependencies remain consistent with them.

- Every source module carries the line
  `License: The GPL version 3, or LGPL version 3 (Dual License).` in its header
  block, between `Source Code` and `Contact`.
- `pyproject.toml` carries the matching
  `license = { text = "GPL-3.0-or-later OR LGPL-3.0-or-later" }`.
- The README, `LICENSE.md` and the module headers state one thing. A change to
  the license is a change to all four places in the same commit.
- Vendored third-party assets keep their own licenses, which the README records.
  Do not vendor anything whose license is incompatible with distribution under
  the above.

Content adapted from an external article, answer, documentation example, source
file, dataset, or other third-party material credits its source and respects
the license or redistribution terms that apply to it.
