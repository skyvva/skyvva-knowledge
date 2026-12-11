# SKYVVA Issue Finding Workflow and Rules · Version 6

**Team guide · 11 December 2026 · SKYVVA Salesforce, New Agent and SAP Integration Suite (SAP CPI)**

Use this guide to review an issue, pull request, commit or developer fix. It includes the reporting rules and both Markdown templates. Anyone with the ticket and relevant evidence can start here.

**New in Version 6** — Every original ticket update and standalone finding shows separate fresh-install and upgrade test cases. The handoff states what ran on each path and what QA still needs. Use the two paths to discover deployment-specific failures as well as retest existing findings.

**Carried forward from Version 5** — Every out-of-scope draft identifies the source of the finding. Link the original ticket, the exact developer update and the review where the issue was discovered. Name the related findings and explain what fails independently. If a reference is unavailable, say which one is missing.

[Fresh installation and upgrade testing rules](#how-to-find-installation-and-upgrade-issues) · [Quick start](#quick-start) · [Ticket scope](#ticket-scope) · [Review checklist](#review-checklist) · [Finding status](#finding-status) · [Handoff](#handoff) · [Review template](#review-template) · [Bug report template](#bug-report-template)

## Quick start

| Step | What to do | What to record |
| --- | --- | --- |
| 1. Establish the requirement | Read the original issue, latest developer comment and previous review. | Expected outcome, observed failure, affected build and existing finding IDs. |
| 2. Follow one transaction | Start with a working example. Change one condition and follow the request to its final result. | First incorrect step, response, saved data and evidence from both sides. |
| 3. Keep investigating | Check related branches, retries, partial failures and recovery. Resume the original investigation after each discovery. | One finding per distinct cause and a test that distinguishes it from the others. |
| 4. Choose the ticket | Apply the scope rules below and search for duplicates. | Destination ticket, discovery references and reason for the decision. |
| 5. Verify the fix | Compare the previous revision, candidate and intended release. Run the original failure and a working comparison. | Source evidence, fresh-install and upgrade results, remaining uncertainty and responsible team. |
| 6. Deliver the report | Reconcile the six counts and choose the next owner. | One Markdown file per ticket that needs action, with clear posting instructions. |

**Start a review with this request**

> Review [issue or developer comment URL] using SKYVVA Issue Finding Workflow V6. The previous review is [link or file]. The reported setup is [versions and settings]. Keep the review read-only. Preserve finding IDs and titles. Compare the fix with the previous code and follow the entire transaction, including the final result and recovery. Recheck every prior finding. Give each finding a simple example, fresh-install and retained-upgrade tests, and separate execution results in the file and handoff. Search for duplicate issues. Draft independent bugs separately with the original ticket, exact update, discovery review and related finding IDs. Tell me where to post each file. Include all six counts and the next owner for each complete review.

### Review boundaries

Keep the review read-only. Draft Markdown for the reporter. Posting a comment, opening or editing a ticket, pushing code, or testing in production requires explicit authorization. For authorized temporary Salesforce testing, use the designated scratch org, remove temporary code afterward and verify cleanup. Redact credentials, tokens, session cookies, customer data and sensitive identifiers from examples and evidence.

Use one reviewer for straightforward work. For complex reviews, up to three reviewers can cover distinct areas. Verify each contribution against the source and combine the evidence by ticket.

## Ticket scope

**Follow the original flow to completion, even after finding a bug.** Check what the user asked the system to do, where the data went, what the caller received and what was actually saved. If a failure interrupts the flow, use a controlled test or a working comparison to inspect later steps. Label any step that remains unverified.

| What you found | Where it belongs | How to count it |
| --- | --- | --- |
| Another symptom of a known cause | Add the example and test to the same finding. | Count the cause once. |
| A second cause breaks the promised outcome, including a regression caused by the fix | Keep it in the original ticket and give it the next available finding ID. | Count it in this review. |
| An independent failure needs its own correction and acceptance test | Search open and closed issues in the responsible repository. Compare triggers, errors, affected versions and outcomes. | Track it separately from the original ticket. |
| Another issue already covers this failure | Link the existing ticket. Draft an update there if the evidence adds something. Check whether a closed ticket describes the same regression. | Avoid a duplicate ticket and double counting. |
| The evidence does not establish a defect or its relationship to the ticket | Record the question, missing evidence and test that would settle it. Resume the original review. | Keep the lead outside confirmed totals. |

**Decision test** — If the original fix worked perfectly, could this same transaction still violate the ticket’s acceptance criteria? If so, keep investigating it here. If a different operation fails independently and needs a different test, track it separately. A shared class, adapter, branch or developer alone does not establish a connection.

### Source references for out-of-scope findings

Put the reference **near the top of the separate draft**, directly under its title. Keep **Test Environment** immediately after **Issue Description**.

| Include | What the reader needs |
| --- | --- |
| Original ticket | Repository, number, title and direct issue link. |
| Developer update | Permanent link to the exact comment, pull request or commit being checked. |
| Discovery review | Link to the review comment where the investigation took place. If unpublished, give the report filename and date. |
| Related findings | List only the relevant IDs and describe what each one checks. If none existed, say “Discovered while tracing [step]”. |
| Scope decision | Explain how to reproduce the independent failure, which original conditions are unnecessary and what separate correction or test is needed. |
| Destination | Link an existing matching issue, or recommend the repository and a new issue title. Once an issue exists, use its real number. Never invent a ticket number or a link. |

**Preserve history.** If a previously numbered finding moves, mention that ID once in the original scope note with the reason and destination when known. Reserve its number. Keep the old report intact and exclude the moved item from the original table, tests, counts and closure decision. Moving an item does not change its historical status. A newly discovered independent bug gets no finding number on the original ticket.

### What to send the reporter

| Situation | Deliverable | Recommended wording |
| --- | --- | --- |
| All findings belong together | One file, `<repo>-<number>-Ticket-Update.md` | **Update [ticket link]** using [filename]. |
| One independent bug has no matching ticket | The original update and a second file, `<repo>-New-Issue-<short-title>.md` | **Create a new issue for this finding** in [repository]. Include the new-issue link, suggested title, filename and reason. |
| An independent bug already has a ticket | Original update, plus a separate update if new evidence warrants one | **Update [matching ticket link]** with [filename]. Explain what the new evidence adds. |
| Several independent bugs need action | One file per destination, grouping symptoms of the same cause | List each filename with the action and destination. Omit empty files. |

Each independent cause gets its own Markdown file with a GitHub title. Once a destination is known, give the reporter a short return reference pairing the original finding ID and title with its verified URL. Until then use a clearly marked placeholder outside the copy-ready issue body. Each file must stand on its own. Keep publishing instructions in the handoff to the reporter. Direct the reporter to the appropriate new-issue page for [SKYVVA Salesforce](https://github.com/skyvva/skyvva/issues/new), [New Agent](https://github.com/skyvva/agent/issues/new) or [SAP CPI](https://github.com/skyvva/sapcpi/issues/new). Base QA and closure decisions for the original ticket only on its own findings.

### Worked examples

**Example 1 · A previously numbered finding moves**

In [SAP CPI #56](https://github.com/skyvva/sapcpi/issues/56), F4 belongs with Interface routing. When A and B overlap, A can use B’s destination or reply. F7 concerns how the adapter tells Apache Camel that a step finished. It can occur with one correctly routed request. In the revised #56 report, reserve F7 and count F1–F6. The next in-scope finding would be F8. Keep the [earlier combined review](https://github.com/skyvva/sapcpi/issues/56#issuecomment-7539752779) as history.

**Example 2 · A new independent bug is discovered during a recheck**

Use an opening like this so the reader can understand the separate issue without opening the original discussion.

> **V3 Asynchronous reports success after a partial submission**
>
> **Out-of-scope finding from [SAP CPI #48 · Auto Switch ignores Batch Package Size](https://github.com/skyvva/sapcpi/issues/48)**  
> Found while checking [Chanthai’s update](https://github.com/skyvva/sapcpi/issues/48#issuecomment-7542548876) during the [9 December review](https://github.com/skyvva/sapcpi/issues/48#issuecomment-7543491086). F13 checks whether SKYVVA 2.51.20 reports unsubmitted IDs. F16 checks whether CPI preserves a fallback job ID on 2.52.
>
> **Issue Description**  
> In a direct Asynchronous request for three Accounts, the simulated SKYVVA reply said one message could not be submitted. CPI reported success for the whole request.
>
> **Test Environment**  
> SAP CPI adapter 1.3.1, V3 Asynchronous, configured SKYVVA 2.52.0, JSON. Isolated Java test with simulated HTTP 202 responses. Live CPI and Salesforce checks were not run.
>
> **Why separate**  
> This test needs several messages in a single Asynchronous call. It works without Auto Switch, a Batch basket or a size rejection. Preserving the job ID alone would still leave the warning hidden.

For that review, keep the original 17 findings on #48. Give the separate Asynchronous issue its own steps, expected result, observed result and retest. Search for a matching ticket before recommending a new one.

## Review checklist

For a full review or recheck, work through these six checks. For a short QA update, verify the evidence and ticket scope, then use the [bug report template](#bug-report-template).

- [ ] Identify the user action, expected result, prior findings and exact builds.
- [ ] Trace the real execution path across the products involved.
- [ ] Isolate the first incorrect behavior and compare affected versions.
- [ ] Preserve IDs, explain changed decisions and reconcile the counts.
- [ ] Give each finding a repeatable test with expected and actual results. Compare fresh installation with an upgrade of a working installation. Report any newly evidenced defect using the scope rules.
- [ ] Choose the next owner and identify the evidence needed to proceed.

## 1. Establish what failed

1. **Read the exact update.** Open the linked comment, original issue, related Planio case, replies, attachments, PRs and commits. Record the reporter’s symptom, the developer’s explanation and the behavior the requirement promises.
2. **Recover the last review.** Match both repository and ticket number. Start with the latest approved report and incorporate later user corrections. When history is missing, list the missing evidence and preserve every known finding ID.
3. **Define one transaction.** Record the entry point, direction, API version, processing mode, authentication method, destination, interface, mapping and a minimal input. State what the user should see and where to check it.
4. **Identify the actual builds.** Capture package, adapter and Agent versions, patches, installation history and last working combination. Record the previous reviewed commit, current branch head, PR target and relevant release branches using full commit IDs. Use **Unknown** for missing evidence and **Not applicable** with a reason for an unused component.
5. **Check prerequisites.** Verify the intended org, connection, endpoint, credential alias, permissions and saved settings. Use a known working request with the same credentials. A failed login alone supports an authentication investigation. A mapping finding requires evidence that the request reached the mapping code.

### Field use for new features and enhancements

**Team rule adopted 8 December 2026.** If a new feature or enhancement needs a setting and the target package has no field intended for it, **do not repurpose an unrelated field**. Older SKYVVA patch versions cannot add new fields. Record the limitation and identify a release that can introduce the dedicated field. If that release is undecided, mark it **Unknown**.

| Review situation | Required action |
| --- | --- |
| A field already serves the required purpose | Verify its API name, intended meaning and availability in each target version. Confirm existing configurations still behave as before. |
| An older patch lacks the required field | Flag the feature’s dependency on a new field. Keep the field-dependent change out of that patch. Do not store the setting in an unused field, change a label to disguise reuse or give an existing field a second meaning. |
| A new change repurposes an unrelated field | Identify the affected field and both meanings. Cite the new read or write and explain the impact. Request a design correction and test that the original value survives saving, processing and upgrading. |
| The implementation predates this rule | Leave the existing case, field use and prior review decision unchanged. Do not reopen or reclassify it solely because of this rule. Apply the rule to any new enhancement added to that case. |

**Example** — A new retry option needs a Boolean setting. An older patch has only a checkbox for message creation. Keep that checkbox dedicated to message creation. Record the retry option as pending a release that can add its own field. On the supporting release, change each option independently and verify that the other option retains its value and behavior.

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

### SAP CPI configuration metadata

For each SAP CPI finding, check the descriptor for the reviewed direction and version. For 1.3, use `metadata-receiver-1.3.xml` for a receiver and `metadata-sender-1.3.xml` for a sender. Inspect both when the reported flow crosses both. Trace the field’s edit conditions, allowed values, default, required state and parameterization from the descriptor to the runtime operation. On an upgrade, capture whether a saved value was absent, blank, defaulted or retained and what actually reached the adapter. Distinguish deployment parameters from runtime expressions. Cite the pinned descriptor and consumer, then verify the failure with a supported configuration before counting it.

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

### Check partial success and recovery

When one request creates several jobs, baskets or records, reconcile each business key. A successful HTTP response, a completed Apex job or an accepted job ID alone cannot establish that every record arrived.

1. **Count the inputs.** Identify each parent, its children and the expected destination. Record the original order.
2. **Reconcile submission.** Compare the distinct inputs with the accepted, rejected, waiting and uncertain groups. Explain every missing or repeated key. Keep invalid input separate from valid work that was never submitted.
3. **Reverse the order.** Test success followed by failure, failure followed by success where processing can continue, and two successful paths in both orders. The final reply or error should retain the references needed for recovery.
4. **Test a lost reply.** If delivery is uncertain, check the destination before replay. Verify that retries select only the intended work. Check for missing, duplicate and empty groups.
5. **Verify the final outcome.** Match the request, acknowledgements, stored messages, job results and business records. Check both structured output and the error visible to the operator. Verify JSON and XML separately where supported.

**Example** — A job accepts Accounts A and B, while C remains unsubmitted. Record two accepted and one outstanding. Confirm whether A and B finished processing separately. If the response gives only the number outstanding, record the count and explain that the specific ID still needs reconciliation.

## 4. Preserve finding numbers and decisions

### Finding status

- Keep the original number and title of every in-scope finding, including resolved items. Group symptoms with the same cause. Assign a new number only for a separately actionable cause, starting after the highest historical number.
- If a previously numbered finding moves to another ticket, mention its ID once in the original scope note and explain why. Link the destination when known. Reserve the ID, preserve the earlier report and exclude the item from active rows, tests, counts and closure decisions. A move is a change of scope. Keep the historical status unchanged. Assign newly discovered independent bugs only to their own ticket.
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
- **Execution** — Record **✅ Passed**, **❌ Failed** or **⚪ Not run** for each scenario and environment. For unexecuted cases, identify the missing build, setup or verification. Attach sanitized evidence and a timestamp or correlation ID.

### Make the explanation understandable without the code

Write in plain language. Start with the user action and consequence. Put **Test Environment** immediately after **Issue Description**. Explain any internal signal in terms of what QA can observe. Give a working example, change one thing, and use the same names through the expected and actual results.

For a transport, show the source org and version first, then the target org and version. For example, **SKYVVA 2.48 → 2.50 scratch org** describes the direction. Record exact patch numbers if known. Distinguish a reporter’s screenshots from your own tests. Quote the relevant error exactly, label any truncation, and remove secrets. Include a workaround only when it has been verified.

**Example of a clear finding**

| Finding | Severity | Status | Test steps | Expected result | Actual result / failure sign |
| --- | --- | --- | --- | --- | --- |
| F4. Overlapping bypass requests can use another Interface or receive each other’s response | High | ❌ No | **Developer** 1. Send A, then B, on the same service.<br>2. Pause A after selecting its destination, finish B, then resume A.<br>3. Compare each key, Interface and reply. | A keeps Interface A and Reply A. B keeps Interface B and Reply B. | In the isolated #56 test, sequential calls passed. With overlap, A’s data could target B. Live delivery was not tested. |

This row illustrates the format. A full report also gives the detailed reproduction below the table. When asked for only selected findings, preserve their original numbers, exact titles and statuses and include enough setup to make the excerpt usable.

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

### How to find installation and upgrade issues

Use the same target build, supported operation, input shape and companion versions for both paths. Record the build identifier or archive checksum where the version label alone cannot distinguish builds.

1. **Fresh installation.** Start with the affected component absent. Install the target and configure a new interface or channel. Record defaults and effective values. Run a working control, then change the one condition that triggers the finding. Check what the destination saved and what the caller saw.
2. **Upgrade.** On the same existing installation, record a successful baseline on the starting build. Capture the saved configuration and relevant data. Upgrade to the same target used in the fresh test. Rerun using the retained settings before opening and resaving fields, recreating the channel or applying a workaround. Use equivalent inputs with distinct test keys. Record any migration or redeployment required by the supported procedure.
3. **Compare the evidence.** If only the upgraded installation fails, inspect the saved configuration, migration and retained state. If only the fresh installation fails, inspect defaults, initialization and required setup. If both fail, trace the common path. A difference identifies where to investigate. Confirm the cause and business impact before assigning a finding.
4. **Handle restart and pending work explicitly.** Where recovery is relevant, run an uninterrupted control and an interrupted case on each installation path. Capture what was accepted before the interruption and reconcile the final records after recovery. If work may cross the upgrade itself, record that sequence as a distinct case and check the supported rollout policy.
5. **Report at finding level.** Put a visible **Fresh installation and upgrade testing** table in the original update and every standalone draft. Give each applicable path a test ID and finding ID, tester, starting and target builds, retained state, steps, expected and actual results, execution status and linked evidence. Several findings may share a test if their IDs and assertions are explicit. Use **Not applicable** with a reason where a path is outside the transaction.
6. **State both results in the handoff.** Use **Passed**, **Failed** or **Not run** for each test. For **Not run**, name the missing environment, archive or result. Keep source review, isolated simulation and live deployment evidence identifiable. A restart on the same build is a restart test. Upgrade evidence also requires a recorded build transition and a baseline.

Apply the usual ticket scope rule to a confirmed installation or upgrade defect. A defect that breaks the original acceptance criterion stays on that ticket. An independent cause gets its own linked draft. Fresh and upgrade failures with the same cause share one finding ID.

## 6. Decide the next owner

### Handoff

For each completed review, put one overall status immediately below the title. Decide readiness separately for each ticket using only its own findings.

| Overall status | Decision rule | Next action |
| --- | --- | --- |
| 🟢 Overall Status — Ready to QA | Zero findings after a complete review, or only ✅ Yes, 🤝 Agreed and 🟡 Pending QA. | QA starts with pending checks, then verifies corrections and the relevant fresh-install and upgrade cases. |
| 🔴 Overall Status — Developer Review and Fixes Required | At least one ❌ No, 🆕 New or ⛔ Rejected. | List each blocking ID, owner, correction or disputed decision, required evidence and retest. |

When essential source evidence is missing, mark the review **Incomplete** and list what is needed to finish. Withhold the green or red handoff until the evidence supports a decision. Count all six statuses, including zeros. The sum must equal the number of unique in-scope findings. Count only **✅ Yes** as fixed. Track QA execution, release approval and ticket closure independently.

### Final verification before delivery

- [ ] Confirm the correct branch, exact build, environment and baseline. Check that the test archive contains the reviewed changes.
- [ ] Confirm that the original flow was followed to the final saved result and reply, or name what prevented verification.
- [ ] Check new features for field compatibility and leave unchanged legacy cases as they are.
- [ ] Place the overall status immediately below the report title. State the next owner and the blocking IDs or first QA test.
- [ ] Keep each in-scope number and title once in the main table. Reserve excluded IDs. Use all six emoji labels and include zero counts.
- [ ] Verify every row has a tester, numbered actions, expected result and observed result or predicted failure sign. Check the original update and each standalone draft for separate fresh-install and upgrade results. Repeat both execution statuses in the chat handoff.
- [ ] Can a reader unfamiliar with the code explain the example, identify the one condition that changed and tell which results came from a live test? Check that each detailed finding places Test Environment directly after Issue Description.
- [ ] Match each 🆕 New and ❌ No ID to exactly one detailed section in the same order. Include a working control, sample data, trigger, correction, retest and cleanup.
- [ ] Explain developer decisions, unresolved evidence and version gaps. Distinguish the reported incident from related risks.
- [ ] Check source links, test evidence and redactions. Keep runtime results separate from fix status, merge, deployment and release approval.
- [ ] Verify that every independent bug has a duplicate check, source ticket, developer update, discovery review, related IDs where available, scope explanation and clear destination. Ensure the original ticket can be assessed without resolving an unrelated bug.
- [ ] Deliver one Markdown file per ticket needing action. Label each link with the action to take and the destination. For a new ticket, explicitly tell the reporter to create a new issue for that finding. When showing the full text in chat, match the file.

---

## Review template

Use for a code review or fix recheck. Copy only the contents of the block. Replace placeholders, choose the overall status from section 6, and remove unused instructions. Give each in-scope finding one row. When pasting into GitHub’s **Write** tab, omit the outer Markdown fence.

````markdown
# [Repository and issue number] · [Short title] · [Review date]

## [Overall status from section 6]

**Next owner** — [Team or person, blocking IDs or first QA test, and required evidence]

**Issue Description** — [User action, symptom, expected behavior and impact in everyday language]

**Test Environment** — [Builds, relevant settings, source and target if applicable, and whether checks were live, simulated or source-only.]

**Evidence** — [Ticket, exact developer comment, prior report, PR, target and head commits, package and adapter builds]

**Scope and execution** — [Direction, applicable products, controls, tests run, mocks and missing evidence.]

**Scope note** — [Only if needed. Identify any previously assigned ID moved out of scope once. Explain why and link the destination or name the separate draft. Exclude it from the original totals and closure decision.]

**Field compatibility for new features and enhancements** — [If applicable, record the setting, intended field API name or missing field, target patch restriction, eligible release or Unknown, and how existing values and behavior are preserved. Omit this line for unchanged legacy cases.]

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

**Issue Description** — [What happened and why it matters. Explain any internal signal in plain language.]

**Test Environment** — [QA or Developer, product owner, build, installed versions, mode, relevant settings, prior state and type of evidence. Reference shared setup if applicable.]

**Simple example** — [Name the sample inputs. Show what works and what happens when one condition changes.]

**Previous fix** — [For ❌ No, link the update and describe the remaining failure. For 🆕 New, identify the newly discovered trigger.]

##### Set up the test

1. **SKYVVA** — [Navigate to the screen. Create or select the named integration, interface, adapter and mapping. Enter exact values, save and confirm the settings.]
2. **SAP BTP Integration Suite** — [Configure the sender and receiver, deploy the iFlow and verify the endpoint. Alternatively, give the reason this product is outside the test.]
3. **Agent** — [Configure the connection, adapter, fixture and job. Verify the intended service and destination. Alternatively, give the reason this product is outside the test.]

**Test data** — [Paste the minimal working input and failing input in fenced code blocks. Include mapping pairs, example keys, method, path, required headers and the environment-specific values to replace.]

##### Steps to reproduce — [QA or Developer]

1. [Run the working control. Give the action, where to look and what should appear.]
2. [Reset the test state or use a fresh key. Identify the one variable that changes.]
3. [Perform the exact failing action. Include any timing, retry, failure injection or prerequisite event.]
4. [Locate the result by job, message or business key. Record the first difference and downstream impact.]

| Scenario | Expected result | Actual result or predicted failure sign | Execution and evidence |
| --- | --- | --- | --- |
| Working control | [Exact values and counts] | [Observed result or missing check] | [Passed, Failed or Not run, environment and ID] |
| Defect trigger | [Correct behavior under the trigger] | [Exact error, incorrect values or missing output] | [Evidence type, status and ID] |
| Candidate retest | [Trigger succeeds and control still works] | [Observed result or outstanding check] | [Build, status and evidence] |

**QA check** — [Where QA can verify the result. Identify any behavior that needs a controlled developer test and any unconfirmed impact.]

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

### Fresh installation and upgrade testing

| Test ID and finding | Installation path and versions held fixed | Numbered actions | Expected result | Execution, actual result and evidence |
| --- | --- | --- | --- | --- |
| FI-01 · [F-ID] | Fresh installation, absent → [target build]. Companion [version]. | 1. Install and configure the target. 2. Verify the control. 3. Apply the finding’s trigger and inspect the destination. | [Exact supported result and record counts.] | [Passed / Failed / Not run. Give observed result and IDs, or the missing evidence.] |
| UP-01 · [F-ID] | Upgrade, [working build] → [same target build]. Companion [same version]. | 1. Record a working baseline and saved settings. 2. Upgrade the existing installation. 3. Replay the control and trigger with fresh keys while retaining configuration. | [Expected retained settings, records and business outcome.] | [Passed / Failed / Not run. Give observed result and IDs, or the missing evidence.] |

### Recommendation

[State who acts next, which findings block handoff, what must change or be decided, and which checks will establish the result. Record any unconfirmed leads separately.]
````

## Bug report template

Use for a standalone issue or a short QA update. For an independent bug found during a review, keep the reference block. Omit it for an unrelated first-hand report. For an existing ticket, lead with the new observation and keep the environment concise. For a single system, replace the two environment rows with one. Use **Unknown** for essential missing details.

````markdown
# [Feature] — [What fails and when]

**Out-of-scope finding from [repository #number · original title](ORIGINAL_ISSUE_URL)**

Discovered while checking [developer update](UPDATE_URL) during [review and date](REVIEW_URL). [Name the related finding IDs and state what each checks. If the review is unpublished, use the report filename and date.]

### Issue Description

[What the user did, what went wrong and why it matters.]

### Test Environment

| Environment | Product and version | Relevant settings |
| --- | --- | --- |
| Source [org or system type] | [Version, patch and build] | [Mode, interface, mapping or connection] |
| Target [org or system type] | [Version, patch and build] | [Expected destination and relevant settings] |

**Evidence type** — [Reporter observation, source review, isolated test or live QA. Name simulated dependencies and missing checks.]

### Why this belongs in a separate ticket

[State the independent trigger and expected result. Explain why the original fix would leave this failure in place. Omit this section for an ordinary ticket update.]

### Simple example

[Give one small input. Show what works and what changes when it fails.]

### Steps to reproduce — [QA or Developer]

1. [Open the feature, enter the settings and verify a working case.]
2. [Change one condition. Include a minimal payload, timing or simulated error when needed.]
3. [Repeat the action and inspect the specific screen, response, log or record by key.]

**Expected result** — [Exact count, destination, status and values.]

**Actual result** — [Observed behavior and error text. Label any unexecuted test and separate predicted impact.]

| Scenario | Result | Evidence |
| --- | --- | --- |
| Working control | [✅ Passed, ❌ Failed or ⚪ Not run] | [Build and evidence or missing check] |
| Defect trigger | [✅ Passed, ❌ Failed or ⚪ Not run] | [Exact difference, count and evidence] |

**Impact** — [Who is affected, what was confirmed and what remains unknown.]

**Evidence and version history** — [Sanitized log or screenshot, pinned source locations, earliest confirmed affected build and last working version if known.]

**Workaround** — [Include only if tested successfully.]

**Developer request** — [Name the responsible team, correction or decision needed and behavior to preserve.]

### Fresh installation and upgrade testing

| Test ID and finding | Installation path and versions held fixed | Numbered actions | Expected result | Execution, actual result and evidence |
| --- | --- | --- | --- | --- |
| FI-01 · [F-ID] | Fresh installation, absent → [target build]. Companion [version]. | 1. Install and configure the target. 2. Verify the control. 3. Apply the finding’s trigger and inspect the destination. | [Exact supported result and record counts.] | [Passed / Failed / Not run. Give observed result and IDs, or the missing evidence.] |
| UP-01 · [F-ID] | Upgrade, [working build] → [same target build]. Companion [same version]. | 1. Record a working baseline and saved settings. 2. Upgrade the existing installation. 3. Replay the control and trigger with fresh keys while retaining configuration. | [Expected retained settings, records and business outcome.] | [Passed / Failed / Not run. Give observed result and IDs, or the missing evidence.] |

**QA retest** — [Name the tester. Run the control and trigger on each applicable path. Reconcile destination records and duplicates by key, record evidence and undo test-only changes.]
````

---

**Access note** — The linked examples may require GitHub repository access. All workflow rules and templates are included in this file.
