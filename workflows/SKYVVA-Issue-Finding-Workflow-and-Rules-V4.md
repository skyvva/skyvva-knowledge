# SKYVVA code review and issue-finding workflow

**Dahuy · V4 · 8 December 2026**

For SKYVVA Salesforce, New Agent and SAP BTP Integration Suite (SAP CPI) reviews.

Use the checklist for a new ticket, a pull request, an individual commit or a developer’s fix. Start a recheck from the latest approved findings for the same repository and ticket. The [report template](#reusable-report-template) is ready to copy into GitHub.

## What we check on every review

- [ ] **Requirement.** What did the user do, what happened, what should have happened, and which acceptance criteria apply?
- [ ] **Review history.** Have we read the exact linked comment, previous findings and later QA corrections? Is the comment a fix, a clarification or just a mention?
- [ ] **Environment.** Do the reported versions match the source, deployed archive, org and saved configuration? Record any discrepancy.
- [ ] **Working comparison.** Does a valid request reach the intended destination using the same connection, permissions and credentials?
- [ ] **Actual execution path.** Which UI action, API, mode, adapter and service handled this request? Where does the first incorrect value appear?
- [ ] **Old and new behavior.** What changed between the parent, proposed fix and target branch? Can the same input expose a regression in an existing flow?
- [ ] **Related cases.** Which other callers share this code? Check relevant alternate modes, boundaries, missing values, retries and recovery.
- [ ] **Business result.** Did the intended record, message, file or database row arrive exactly as expected? Check missing data, duplicates, wrong destinations and incorrect status.
- [ ] **Evidence.** Can another person verify each claim using a pinned source link, test result, sanitized log or transaction ID?
- [ ] **Version and ownership.** Which product first departs from the agreed behavior? Which builds are confirmed affected, fixed or still unknown?
- [ ] **Reproduction.** Can a developer reproduce every 🆕 New and ❌ No finding from the report alone? Does every finding row include short test steps?
- [ ] **Handoff.** Do the six status counts match the unique IDs? Is the next owner clear? Are unexecuted tests marked **Not run**?

### Review boundaries

Keep the review read-only. Draft the report for the user. Posting comments, changing tickets, pushing code or running production tests requires separate authorization. For authorized temporary Salesforce tests, use the designated scratch org, remove the temporary code afterward and verify cleanup. Redact secrets, access tokens, session cookies and sensitive test data.

Use one reviewer for straightforward work. When a complex review benefits from parallel investigation, use up to three concurrent reviewers with distinct responsibilities. Verify each contribution against source and consolidate the result into one report.

### Start a review in a new chat

> Review [GitHub issue, developer comment, PR or commit URL] using this workflow. The previous review is [link or file, if available]. The reported environment is [versions and setup, if known]. Keep the review read-only. Recheck every existing finding, preserve IDs and titles, compare old and new logic, and look for additional root causes. Give developers and QA one Markdown report with source evidence, version history, all six status counts, test steps and the next owner. Keep the findings table unchanged and add one detailed reproduction immediately below it for each 🆕 New and ❌ No finding.

## 1. Establish what failed

1. **Read the exact update.** Open the linked comment, original issue, related Planio case, replies, attachments, PRs and commits. Record the reporter’s symptom, the developer’s explanation and the behavior the requirement promises.
2. **Recover the last review.** Match both repository and ticket number. Start with the latest approved report and incorporate later user corrections. When history is missing, list the missing evidence and preserve every known finding ID.
3. **Define one transaction.** Record the entry point, direction, API version, processing mode, authentication method, destination, interface, mapping and a minimal input. State what the user should see and where to check it.
4. **Identify the actual builds.** Capture package, adapter and Agent versions, patches, installation history and last working combination. Record the previous reviewed commit, current branch head, PR target and relevant release branches using full commit IDs. Use **Unknown** for missing evidence and **Not applicable** with a reason for an unused component.
5. **Check prerequisites.** Verify the intended org, connection, endpoint, credential alias, permissions and saved settings. Use a known working request with the same credentials. A failed login alone supports an authentication investigation. A mapping finding requires evidence that the request reached the mapping code.

## 2. Trace the transaction across products

Start with the ticket repository. For Agent and SAP CPI, check the Salesforce package boundary as well. Establish which components the actual route uses before assigning work or requesting evidence.

| Entry point | What to inspect | Evidence to match |
| --- | --- | --- |
| [SKYVVA Salesforce](https://github.com/skyvva/skyvva) | For screen issues, start at the Lightning Aura or LWC action. Trace the controller, shared Apex, saved settings and downstream calls. Include Classic or legacy Visualforce only when explicitly requested. | Org, interface, record key, technical and business message IDs, request and response links, target result. |
| [New Agent](https://github.com/skyvva/agent) with SKYVVA | Follow registration, firewall mode, connection selection, scheduler scope, cached configuration, job execution, transfer, acknowledgement and recovery. Check what each side sends and receives. | Agent job ID, execution token, timestamps, connection, matching SKYVVA messages, file or database result. |
| [SAP CPI](https://github.com/skyvva/sapcpi) in Skyvva mode | Follow the deployed iFlow, sender or receiver, resolved parameters, payload conversion, mapping, package endpoint and response. Trace synchronous and asynchronous branches separately. | Message Processing Log (MPL) ID, sanitized receiver input, selected destination, API result, SKYVVA messages and business values. |
| SAP CPI in Salesforce mode | Confirm whether the operation uses standard Salesforce REST directly. Check parameter resolution, validation, request construction and error formatting. Explain when the managed package is outside the route. | Caller response, MPL Last Error, request count and Salesforce result. For a local validation failure, prove whether a business request was sent. |

Read the surrounding code, callers, guards and fallback paths. Trace the first incorrect decision through to the final visible outcome. A helper method can fail in isolation while the normal UI prevents the triggering state. Demonstrate reachability or identify the remaining verification.

For each claim, link the exact **repository, full commit SHA, file, class, method and line range**. Use a permanent link such as `https://github.com/skyvva/<repo>/blob/<full-sha>/<path>#L10-L25`. Refresh the evidence for a recheck. Reuse the pinned evidence for a formatting-only request.

Assign the fix to the component where the first incorrect behavior occurs. For shared defects, specify each team’s action. For configuration problems, identify the setting and responsible operator. If ownership is uncertain, write **Undetermined** and name the check that will resolve it.

### Which additional cases to test

Choose the rows that apply to the change. Include one unaffected control for every unresolved defect.

| Area | Comparisons to make | What proves the result |
| --- | --- | --- |
| Data and mapping | Missing key, explicit null, empty string, whitespace, incorrect type, nested field, one record, mixed array and reversed order | Correct values and matching keys. Invalid inputs receive a useful error at the required stage. Check for partial writes. |
| Modes and compatibility | Sync vs async, V2 vs V3, configured vs actual endpoint, internal vs external mapping, original vs upgraded configuration | Each supported path uses the expected operation, payload and response. Verify the real path even when UI and endpoint version labels differ. |
| Limits and pagination | Below, at and above the applicable limit. First, middle and final pages. Valid, missing and expired cursors. | Correct page or package size, complete record set, no repeated or missing IDs and a clear failure reason. |
| Processing and recovery | First run, retry, reprocess, delayed response, timeout, partial failure, restart and simultaneous schedules | Correct status and parent links, recovery without duplicate writes, and accurate logs for the same job or transaction. |
| Error handling | Local validation, downstream failure, message-only exception, one and multiple structured errors, JSON and XML with special characters | Parse the result. Compare the original code, explanation and field details with the caller response and logs. Distinguish adapter codes from HTTP status. |
| Deployment and services | Fresh install, upgrade, retained settings, service vs manual launch, configured service name, port, account, permissions and certificate where relevant | Verify configuration saved, process restarted, service recovered and new settings active. Check actual exit codes and served configuration. |

## 3. Prove the cause and affected versions

1. Reproduce the reported case first. Keep the environment fixed and change one input, setting or component per comparison. Use a working control and verify the actual field values, counts, destination and parent links.
2. Compare the suspected change with its parent and the last working build on the same release line. Inspect defaults, metadata, migrations, backports, reverts and subsequent changes.
3. Use **Introduced in** only when a before-and-after comparison isolates the change and a tag, manifest or build record identifies its first release. Otherwise record **Last known good**, **Earliest confirmed affected**, the gap and the next comparison. For example, if A passes and C fails, test B before assigning the first affected release.
4. Verify each relevant branch independently. Record source correction, merge, released build, deployed build and runtime QA separately. For builds with the same label, use a commit, archive ID or checksum.
5. Label evidence precisely. Distinguish a reporter’s observation, a developer’s claim, a source inference, an isolated reproduction and a live test. Record bypassed dependencies and mocks. Keep unconfirmed leads in a short follow-up section outside the finding counts.

### What counts as proof

| Evidence | What we can report | What still needs checking |
| --- | --- | --- |
| Ticket, screenshot or QA log | The reporter observed a specific symptom in the stated environment. | Link each input to its own output. Identify any reconstructed samples. |
| Source review | A reachable code path explains an outcome under stated conditions. | Confirm deployed build and live behavior when necessary. |
| Isolated or mocked test | The tested method or simulated interaction produced the recorded result. | State which dependencies were replaced. A recorded request proves what the client received. Verify actual delivery independently. |
| Live QA test | A named build, configuration and transaction produced the recorded result. | Identify other release lines, platforms and upgrade combinations still untested. |

Inspect existing assertions. Check whether a test could pass while records are missing, a wrong endpoint is selected or a failure reason disappears. For intermittent cases, prescribe a controlled delay or injected failure and provide the visible QA symptom.

## 4. Preserve finding numbers and decisions

- Keep the original number and title of every in-scope finding, including resolved items. Group symptoms with the same cause. Assign a new number only for a separately actionable cause, starting after the highest historical number.
- List out-of-scope IDs once in a scope note. Reserve their numbers and exclude them from active rows, tests and totals.
- Give each in-scope finding exactly one status. For a recheck, record the prior status, the developer’s reason, independent evidence and the remaining action. When evidence is missing, label the last known decision **carried forward** and name the missing check.
- Record an inadequate regression test under the related finding unless it has an independent impact. Link the assertion and explain which incorrect result it would accept.

| Finding status | When to use it |
| --- | --- |
| ✅ Yes | The reviewed code demonstrably corrects the reported defect. Count this as fixed. Record live execution separately. |
| 🤝 Agreed | The reviewer accepts a clarification, intended behavior or revised requirement and withdraws the concern. Document the supported behavior and why. |
| 🟡 Pending QA | The explanation is accepted, but a specific behavior or compatibility test must decide whether the original concern applies. Name the test owner and pass condition. |
| ⛔ Rejected | The developer explicitly declined the requested correction and the reviewer still disputes that decision. Link the refusal and state which decision is needed. |
| ❌ No | Evidence shows that a previously reported defect persists or the correction is incomplete. Use this for an unsuccessful fix when the developer has given no explicit refusal. |
| 🆕 New | A distinct issue first identified in this review. On the next evidence-based recheck, use the applicable follow-up status. |

For **🤝 Agreed**, **🟡 Pending QA**, **⛔ Rejected** and partial agreements, include a decision row. State the old expectation, the developer’s reason and link, the evidence, a concrete example and the next action. Write **Reason not provided** when needed. An accepted refusal becomes **🤝 Agreed**. A partially corrected issue with a demonstrated remaining failure stays **❌ No** unless the developer explicitly declined that correction. Silence, a deferral or a failed fix alone cannot establish **⛔ Rejected**. Keep source-verified corrections at **✅ Yes** when live execution is still **Not run**.

For every recheck, read the developer’s latest explanation, compare the previous and current revisions, and rerun the specific test requested in the last report where possible. Preserve the earlier decision and explain each change. If QA exposes a missed case, identify the earlier review gap and add that case to the regression plan.

### Examples from our reviews

| Example | What the review checked | Decision to carry into future reviews |
| --- | --- | --- |
| [SKYVVA #603](https://github.com/skyvva/skyvva/issues/603#issuecomment-7489938654) | With **Always Create New Message** unchecked, six calls for the same Account through two interfaces produced two source messages and six target messages. | **🤝 Agreed** for that observation. Verify the setting and count both sides. Keep the checked-setting test marked **Not run** until performed. |
| [SAP CPI #58](https://github.com/skyvva/sapcpi/issues/58) | Isolated testing found different behavior in the asynchronous reader and synchronous processor. Tests also covered mixed arrays and a null field inside a valid object. | Separate the original incident from additional cases. A mock client records attempted delivery. Live Salesforce persistence requires its own evidence. |
| [SAP CPI #69](https://github.com/skyvva/sapcpi/issues/69) | The empty cursor was rejected, but the formatter discarded the reason. Comparing the parent and [PR #34](https://github.com/skyvva/sapcpi/pull/34) isolated the source change. The report and repository had different version labels. | Verify error text as well as failure status. Document the responsible commit and leave the first affected release unknown until the archive is matched. |

## 5. Make each test repeatable

Every finding row includes **QA** or **Developer**, short numbered steps, the trigger and inspection point, expected behavior, and the observed result or failure sign. Include these details for resolved items too. Use a separate test matrix for longer cases.

- **Setup** — Identify builds, settings, object and field API names, mappings and a minimal dataset. Label business payloads and full API envelopes accurately. Use placeholders for unknown IDs and redact secrets.
- **Coverage** — Start with the original failure and an unaffected control. Where applicable, check empty values, boundaries, one and many records, reversed order, retries, reprocessing and duplicate prevention.
- **Verification** — Compare actual content and relationships. For staged messages, check business messages separately from technical parents. For asynchronous work, follow the job through the final observable outcome.
- **Developer tests** — Specify controlled timing, simulated outages or injected responses where needed. Explain which paths a mock bypasses. For service changes, verify the installed service identity, account, permissions, paths and port. Check that a restart completes and activates the intended settings.
- **Execution** — Record **Passed**, **Failed** or **Not run** for each scenario and environment. For unexecuted cases, identify the missing build, setup or verification. Attach sanitized evidence and a timestamp or correlation ID.

### Developer instructions for every 🆕 New and ❌ No finding

Keep the summary and findings tables in their existing format, with the same columns, ordering, IDs, titles and concise tests. **Immediately below the findings table, add one detailed reproduction section per 🆕 New or ❌ No row.** Use the same ID and exact title. This includes previously reported issues that still fail after a partial fix. Count each finding once.

Write for a developer who has only the report and access to the test environment. Start with what the user does, what goes wrong and why it matters. A developer should be able to recreate the failure without reading the conversation or guessing which settings to use.

1. **Identify the test.** Name the tester, fix owner, reviewed build, companion versions, permissions and starting state. State whether the case needs a clean installation, an upgrade with existing settings, or both. For ❌ No, say what the developer changed, what now works and which case still fails.
2. **Set up the products.** Give numbered navigation and configuration steps for each participating product. Supply the exact settings and a checkpoint that proves each setup worked. For an unused product, write **Not applicable** and one reason. Identify proposed sample values and mark missing deployment facts **Unknown**.
3. **Provide the input.** Include a minimal copyable request, CSV, XML, SQL fixture or controlled developer test. Show how source fields map to targets. Identify which sample is sent, where it goes and which values must be unique per run.
4. **Prove the baseline.** Run the working comparison and record the expected checkpoint. If it fails, describe the prerequisite to correct before attributing the failure to the finding.
5. **Trigger the defect.** Spell out the exact change, order, timing, retry or failure injection. Number each action and state where the first incorrect result appears. For a timing-dependent case, give the developer a deterministic test and give QA the visible symptom to check.
6. **Compare the results.** For each scenario, state the expected result, observed result, evidence source and execution status. Specify the exact values, counts, statuses, relationships and side effects. Mark a proposed test **Not run** and describe the predicted failure separately.
7. **Explain the correction and retest.** Trace the first incorrect behavior to pinned source. State what the correction must achieve. Replay the original case and control on the candidate build, check for regressions, and describe how to reset temporary test data or fault injection.

#### Setup details to include when applicable

| Product | Settings the developer needs | Check before reproducing |
| --- | --- | --- |
| SKYVVA in Salesforce | Org and package build, Lightning navigation, integration and interface names, direction, status, API version, mode, operation, adapter or connection, Message Type, mapping paths, key fields and relevant processing or scheduler options. | Reopen saved settings. Verify the intended endpoint or connection, then locate the control by interface and business key in Message Monitor or the target record. |
| SAP BTP Integration Suite | Tenant and adapter build, iFlow name, sender address and method, authentication and CSRF settings, receiver operation and format, credential alias, destination, transformations and deployment state. | Confirm the deployed endpoint, body reaching the receiver, MPL ID and corresponding SKYVVA or standard Salesforce result. |
| New Agent | Build, OS, service or direct launch, connection and firewall mode, registration, adapter type, file path or database fixture, service permissions, job type, schedule, retry settings and any deliberate fault. | Verify the intended Agent connection and run a known-good job. Record the job ID, execution token, log entry, destination evidence and matching SKYVVA result where applicable. |

**Completeness check** — Compare the IDs in the detailed sections with the IDs marked 🆕 New or ❌ No. The sets must match exactly, with one section per ID. If the report lists F3 and F9 as ❌ No and F12 as 🆕 New, include three sections in that order. Shared setup may appear once above them when each case points to it and lists its own differences.

### Fresh installation and upgrade coverage

Record starting and target builds, the companion versions held fixed, and the supported rollout order. For fresh installs, mark the starting product **Absent**. For upgrades, capture a successful baseline and replay the same transaction before applying any workaround.

| Product | Fresh installation | Upgrade of an existing working installation |
| --- | --- | --- |
| SKYVVA Salesforce | Install in a clean org, configure permissions and interface, then verify the transaction. | Upgrade the same org and check retained interfaces, mappings, permissions, schedules and stored messages. |
| New Agent | Use a clean configuration and database where applicable. Register, connect and run the job. | Retain the database and settings. Verify registration, connections, schedules, service recovery and the Salesforce result. |
| SAP CPI | Deploy the target adapter archive, configure a new channel and verify the destination and business result. | Replay the original deployed iFlow with its saved settings, aliases, mapping and payload shape. Record any required redeployment or reconfiguration separately. |

## 6. Decide the handoff

For a completed review, put one overall status immediately below the title.

| Overall status | Decision rule | Next action |
| --- | --- | --- |
| 🟢 Overall Status — Ready to QA | Zero findings after a complete review, or only ✅ Yes, 🤝 Agreed and 🟡 Pending QA. | QA starts with pending checks, then verifies corrections and the relevant fresh-install and upgrade cases. |
| 🔴 Overall Status — Developer Review and Fixes Required | At least one ❌ No, 🆕 New or ⛔ Rejected. | List each blocking ID, owner, correction or disputed decision, required evidence and retest. |

When essential source evidence is missing, mark the review **Incomplete** and list what is needed to finish. Count all six statuses, including zeros. The sum must equal the number of unique in-scope findings. Count only **✅ Yes** as fixed. Track QA execution, release approval and ticket closure independently.

### Final verification before delivery

- [ ] Place the overall status immediately below the report title. State the next owner and the blocking IDs or first QA test.
- [ ] Keep each in-scope number and title once in the main table. Reserve excluded IDs. Use all six emoji labels and include zero counts.
- [ ] Verify every row has a tester, numbered actions, expected result and observed result or predicted failure sign.
- [ ] Match each 🆕 New and ❌ No ID to exactly one detailed section in the same order. Include a working control, sample data, trigger, correction, retest and cleanup.
- [ ] Explain developer decisions, unresolved evidence and version gaps. Distinguish the reported incident from related risks.
- [ ] Check source links, test evidence and redactions. Keep runtime results separate from fix status, merge, deployment and release approval.
- [ ] Deliver one Markdown report for developers and QA. Use the same body for the full chat version and the downloadable file. For a link-only handoff, give the same overall status and next action.

---

## Reusable report template

Copy from the next heading through the end. Replace bracketed text, choose one overall status and repeat the finding row for each in-scope ID. Use the same Markdown body for the chat and download. In GitHub’s Write tab, paste the Markdown directly without enclosing the report in a code block.

# [Repository and issue number] · [Short title] · [Review date]

## [Overall status from section 6]

**Next owner** — [Team or person, blocking IDs or first QA test, and required evidence]

**Reported issue** — [User action, symptom, expected behavior and impact]

**Evidence** — [Ticket, exact developer comment, prior report, PR, target and head commits, package and adapter builds]

**Scope and execution** — [Direction, applicable products, excluded IDs and reasons, controls, tests run, mocks and missing evidence]

### Findings summary

| Review status | Count | Finding IDs | Meaning |
| --- | ---: | --- | --- |
| ✅ Yes | [n] | [IDs] | Verified code correction |
| 🤝 Agreed | [n] | [IDs] | Concern withdrawn after clarification |
| 🟡 Pending QA | [n] | [IDs] | Specific verification required |
| ⛔ Rejected | [n] | [IDs] | Explicit refusal remains disputed |
| ❌ No | [n] | [IDs] | Earlier failure persists |
| 🆕 New | [n] | [IDs] | First identified in this review |
| **Total** | **[sum]** | [In-scope IDs] | [Fixed count, developer actions and pending QA count] |

### Findings and test steps

| Finding | Severity | Status | Test steps | Expected result | Actual result / failure sign |
| --- | --- | --- | --- | --- | --- |
| [ID. Original title] | [Severity] | [One emoji and label] | **[QA or Developer]** 1. [Set up control.]<br>2. [Trigger failure with sample input.]<br>3. [Inspect specific result.] | [Exact values, count and destination] | [Observed evidence, execution status and regression sign] |

### Detailed reproduction for developers

[Repeat the block below once for each 🆕 New and ❌ No finding, in table order. Remove the instructions and omit this section if neither status occurs.]

#### F[ID] · [Exact original title]

**User impact** — [What the user does, the visible problem and the business consequence.]

**Test owner and build** — [QA or Developer, product owner, source revision, installed versions, fresh install or upgrade and prior state.]

**Previous fix** — [For ❌ No, link the update and describe the remaining failure. For 🆕 New, identify the newly discovered trigger.]

##### Set up the test

1. **SKYVVA** — [Navigate to the screen. Create or select the named integration, interface, adapter and mapping. Enter exact values, save and confirm the settings.]
2. **SAP BTP Integration Suite** — [Configure the sender and receiver, deploy the iFlow and verify the endpoint. Alternatively, give the reason this product is outside the test.]
3. **Agent** — [Configure the connection, adapter, fixture and job. Verify the intended service and destination. Alternatively, give the reason this product is outside the test.]

**Test data** — [Paste the minimal working input and failing input in fenced code blocks. Include mapping pairs, example keys, method, path, required headers and the environment-specific values to replace.]

##### Reproduce the issue

1. [Run the working control. Give the action, where to look and what should appear.]
2. [Reset the test state or use a fresh key. Identify the one variable that changes.]
3. [Perform the exact failing action. Include any timing, retry, failure injection or prerequisite event.]
4. [Locate the result by job, message or business key. Record the first difference and downstream impact.]

| Scenario | Expected result | Actual result or predicted failure sign | Execution and evidence |
| --- | --- | --- | --- |
| Working control | [Exact values and counts] | [Observed result or missing check] | [Passed, Failed or Not run, environment and ID] |
| Defect trigger | [Correct behavior under the trigger] | [Exact error, incorrect values or missing output] | [Evidence type, status and ID] |
| Candidate retest | [Trigger succeeds and control still works] | [Observed result or outstanding check] | [Build, status and evidence] |

**Cause and required fix** — [Why the trigger causes the symptom, the first incorrect decision, responsible product, pinned class and method, and behavior to correct.]

**Pass criteria and cleanup** — [Repeat control and trigger, verify expected values and absence of duplicate or stale data, collect the evidence, restore test settings and clear temporary fixtures.]

### Developer decisions

| Finding | Developer’s decision and reason | Reviewer’s assessment and evidence | Required action or QA check |
| --- | --- | --- | --- |
| [ID] | [Comment link and reason] | [Prior expectation, current behavior and why the status changed] | [Owner, input and pass condition] |

### Cause and ownership

| Finding | Fix owner | Affected versions | Code location | Review note and next action |
| --- | --- | --- | --- | --- |
| [ID] | [Product or operator] | [Build combination] | [Class, method and pinned lines for each side] | [Trigger, first deviation, impact, correction and control to preserve] |

### Version history

| Finding | Reported versions | Last known good | Introduced in or earliest confirmed affected | Other builds and results | First released fix or pending backport | Cause and evidence |
| --- | --- | --- | --- | --- | --- | --- |
| [ID] | [Reported combination] | [Build or Unknown] | [Proven boundary] | [Per branch] | [Release, branch only, Unknown or Not applicable] | [Change, source and missing comparison] |

### Installation and regression tests

| Test ID | Finding | Product and scenario | Starting → target build and fixed companions | Setup and numbered steps | Expected result | Actual result and evidence |
| --- | --- | --- | --- | --- | --- | --- |
| TC-01 | [ID] | [Product] · Fresh install | Absent → [build] | 1. [Configure.] 2. [Run.] 3. [Verify.] | [Business result] | [Passed, Failed or Not run, plus evidence or missing check] |
| TC-02 | [ID] | [Product] · Upgrade | [Working build] → [target] | 1. [Capture baseline.] 2. [Upgrade.] 3. [Replay and compare.] | [Retained settings and result] | [Execution status, IDs and observed difference] |

### Recommendation

[State who acts next, which findings block handoff, what must change or be decided, and which checks will establish the result. Record any unconfirmed leads separately.]
