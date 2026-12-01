# Using Incremental and Test Plans

[Back to the README](../README.md)

Use this guide after choosing a skill in the README. Examples use installed Codex skill names unless a host is named.
For other hosts, use the identities below. For a checkout, load the relevant `SKILL.md` and omit the
installed-skill prefix from your request. Replace example paths with your own.

## Desktop setup

The OpenCode v2 Desktop and standalone Antigravity IDE routes are **source-prepared,
native-unverified**. Installation, configuration changes and live model trials
need explicit authorization. Static source checks alone do not establish desktop
support. Retain the exact version, surface, loaded candidate and observed results
when validating a route; do not generalize a macOS trial to all versions/platforms.

Start with the [allowlisted intact bundle](development.md#package-contents).
Do not copy individual skill folders: they depend on siblings and shared
references outside those folders. Inspect the selected/extracted bytes before
installation. Keep existing settings and installed copies; an occupied destination
requires an explicit update choice, never an overwrite. Discovery is separate
from explicit invocation and implicit routing.

### OpenCode v2 Desktop

Merge one `skills` entry into the serving environment's existing `opencode.json`
or `opencode.jsonc`, preserving all other entries and permission rules. Replace
the example with the actual absolute bundle path visible to that server:

```jsonc
{
  "skills": ["/absolute/path/to/incremental-and-test-plans/skills"]
}
```

This is an entry example, not a replacement configuration. Configured relative
paths resolve from the active working directory, not the configuration file;
an absolute path avoids changing selection when opening a nested project. All
discovered configuration sources contribute entries, so check for duplicate IDs
and stale global/project copies. A remote server cannot be assumed to see a local
Mac path; select an authorized server-visible bundle without transferring private
source. Stop if the intended candidate cannot be established.

Inspect the exposed IDs and actual resource paths. With the expected IDs, use
`@incremental-plan` or `@test-design` followed by the corresponding request below.
Confirm the body and sibling/shared reads come from the selected bundle. Skill
and resource-read permissions must both allow the intended access; report a denied
operation instead of broadening permissions. This package is a native skill source,
not an executable `plugins` entry or a promised Extensions-panel component.

See [OpenCode v2 skills](https://opencode.ai/v2/docs/skills/) and
[configuration](https://opencode.ai/v2/docs/config/) (checked 2026-10-29).

### Standalone Antigravity IDE

For the first authorized trial, put the entire inspected bundle in one unused
workspace destination:

```text
<workspace-root>/.agents/plugins/incremental-and-test-plans/
```

The global alternative is `~/.gemini/config/plugins/incremental-and-test-plans/`.
Choose one scope; do not deploy both during the trial. Keep the root `plugin.json`,
`skills/`, `references/` and `.codex-plugin/` layout intact. The repository's
Codex manifest remains separate from the Antigravity manifest.

Open the selected workspace in the standalone IDE and inspect **Customizations**
from the agent side panel. Verify the active plugin, both skill identities and
loaded paths; check stale/global conflicts before starting a fresh conversation
or window appropriate to the installed version. Do not assume a reload command
or App/CLI install/slash-command behavior applies to this IDE.

Request “Use the incremental-plan skill to convert…” or “Use the test-design
skill to design QA…” with the selected source/destination. Confirm actual body
and resource reads, not merely a plausible response. See the official
[IDE plugin route](https://antigravity.google/docs/plugins#standalone-ide-plugin-installation)
and [skills guide](https://antigravity.google/docs/skills) (checked 2026-10-29).

### Coordination and troubleshooting

Use the [coordination transport mapping](../references/host-compatibility.md#coordination-transport)
before exporting an execution or review handoff. Verify assignment, resumption,
reporting and waiting per role. For example, keep native reviewer reports under
the increment owner when the owner's return to the orchestrator needs a human
relay. The standalone IDE uses manual routes where native operations remain
unverified. The launcher and handoff name the human, destination, packet and
return path for each relay. The three independent scopes, gates and separate
action permissions still apply. An automatic-only requirement stays blocked if
any required operation needs a relay. Missing title operations alone are nonblocking.

When several authorized assignments are already running, a supported grouped
wait can return actionable results with fewer status calls. Keep each target's
own cursor, errors and pending state, respect deadlines and host capacity, and
use the verified per-target or manual route where needed. Existing dispatch and
review sequencing still apply.

Missing skill, denied access, absent shared resource or wrong candidate: record
the exact identity/path and blocked operation, and resolve the specific conflict.
Do not silently select another copy, bypass permissions, install optional reviews,
or claim an unrun review. Optional review names come from the active host inventory;
repository exact-request-only restrictions still apply.

## CLI setup

The selected command-line surfaces are **Codex CLI, OpenCode v2 CLI, and
Antigravity CLI**. They use the same twelve-file bundle and canonical skills as
the desktops. These routes are source-prepared; native installation, invocation
and model behavior on this candidate remain unverified. Record exact versions,
selected candidate/model and observed behavior before claiming native support.
No setup command below runs merely by reading this guide. Installation/enabling,
configuration changes and live-model trials require their actual authorization.

### Codex CLI

Run `codex` in the target project, then enter `/plugins` to inspect/install the
package from a configured marketplace. Preserve the existing desktop/CLI plugin
identity and choose the verified source. From the shell, the equivalent install
form is:

```sh
codex plugin add incremental-and-test-plans --marketplace <configured-marketplace-name>
codex plugin list --json
```

Replace the marketplace placeholder with an actual configured source containing
this package. This repository supplies no new marketplace. Do not pass the bundle
path as the plugin selector or install an arbitrary similarly named package.
Start a new CLI session after installation and verify the exposed skills/loaded
resource paths. Use the qualified Codex identities in the examples below when
exposed; follow the actual inventory if a version displays a different spelling.
The [source-loading route](../README.md#try-this-checkout) also works as an explicit
instruction request, with all siblings/references accessible, but proves no native
plugin discovery. Do not copy individual skill directories to flatten the package.

The existing `.codex-plugin/plugin.json` remains unchanged. `codex plugin --help`
and `codex plugin add --help` were checked with Codex CLI `0.162.1`; this is command
syntax evidence, not installed invocation or minimum-version certification.
See the [plugin browser](https://learn.chatgpt.com/docs/plugins#plugin-browser-in-codex-cli)
and [CLI reference](https://learn.chatgpt.com/docs/cli/reference#codex-plugin).

### OpenCode v2 CLI

Use the same intact bundle and merged `skills` array shown under
[OpenCode v2 Desktop](#opencode-v2-desktop). Launch `opencode` in the selected
project and explicitly select its actual `@incremental-plan` or `@test-design`
ID. The terminal UI and desktop use a serving OpenCode environment; check whether
this session uses a shared local server, a private server or a remote server.
The configured skill path must exist where that server resolves it. An absolute
local path is not a remote transfer mechanism.

Keep other skill entries/permissions, inspect duplicate/stale IDs and confirm
sibling/shared reads. Opening a nested directory must not silently select another
candidate. The package is a skill source, not an executable CLI plugin. Do not
change background-service settings or broaden permissions as setup shortcuts.
`opencode run` is a separate noninteractive route; interactive mention guidance
alone is not proof of its invocation, capture or isolation behavior. See
[OpenCode v2 CLI](https://opencode.ai/v2/docs/cli/) and
[skills](https://opencode.ai/v2/docs/skills/).

### Antigravity CLI

Use the CLI's local-plugin installation route with the inspected **exported
bundle**, not this development checkout:

```sh
agy plugin install /absolute/path/to/exported-bundle
agy plugin list --json
```

Replace the path before running. Inspect any existing same-name installation and
its source/version first; an update or replacement needs the user's explicit
choice and recovery plan. The CLI stages assets under
`~/.gemini/antigravity-cli/plugins/<plugin_name>/` and may show synchronized App
plugins. Preserve existing copies/settings and verify the listed actual path and
all twelve staged files against the chosen export. Never copy a checkout containing
development records into that profile or treat the IDE's `.agents/plugins/` route
as proof of CLI discovery.

In the interactive TUI, `/plugin` (alias `/plugins`) exposes installed plugin
components. Skills become slash commands: select the actual exposed command,
normally `/incremental-plan` or `/test-design`, checking namespace/collision and
loaded paths. Request the same planning task as in the Codex examples, replacing
only the invocation prefix. Do not assume CLI slash syntax works in the standalone
IDE, or that CLI subagents provide every owner/messaging/resumption operation.
Use the [capability mapping](../references/host-compatibility.md) and retain manual
handoffs when required. No headless invocation claim is made from interactive docs.
See [CLI plugins](https://antigravity.google/docs/cli/plugins) and
[CLI skill locations and slash commands](https://antigravity.google/docs/skills#cli-skill-locations).

These official CLI routes were checked 2026-10-29. OpenCode and Antigravity CLI
binaries were unavailable in the development environment; they were not installed
for this work. A current official schema validates the four selected Antigravity
manifest fields; the guide's smaller embedded schema does not establish the full
live schema. Native validation remains a separate evidence step.

## Give the planner a clear source

For incremental planning, identify the existing plan, any supporting documents,
and the destination. A specification or a list of requested changes is not yet
an implementation plan.

```text
$incremental-and-test-plans:incremental-plan
Turn docs/search-plan.md into a draft incremental plan.
Use docs/search-contract.md as supporting context.
Save the documents under docs/incremental-and-test-plans/search/.
```

You can paste an existing plan instead of selecting a file. Mark exactly which
text is the plan and name the destination. Incremental conversion saves the
pasted plan verbatim as `source.md`. An existing source file is left in place.
Standalone test design saves a pasted source only when you explicitly request it.

If several sources could be primary, a destination is occupied, or a symlink
would lead outside the authorized location, the planner asks for the decision
needed before writing there. For revisions, identify the documents it may update;
existing history and human annotations are preserved.

## Choose how QA fits

Supplementary QA design is included in a new incremental conversion. Checks and
coverage gaps are assigned to the feature increments that own them, or to a
named obligation spanning the plan. Detailed verification design lives in the
QA document; the incremental plan sets the implementation order.

QA first derives material expectations from requirements, accepted examples and
amendments, then inspects code and existing tests. Each material case or group
makes its input/setup, action, expected outcome or relation, source and detectable
wrong behavior clear. Expectations inferred only from existing behavior are
labelled characterization; they cannot decide an unspecified or changed rule.

Where the checking path is new, changed, unproven or material, the plan asks for
evidence that the intended cases run against the right candidate, assertions
complete, comparisons preserve required distinctions and failures reach the
accepting workflow. Ground setup in actual tools and fixtures, restore shared
state and run affected tests together during authorized execution. Investigate
repeat/order issues when justified; a green retry alone does not explain a failure.
Required visual and accessibility outcomes remain, without default assertions
on incidental styling. Useful fakes and legitimate normalization remain valid
within their evidence limits.

For consequential uncertainty about a check, plan a small valid/faulty control or
equivalent evidence. Preserve diagnostic failures while assessing corrections
against the contract. Keep uncovered conditions explicit and reconcile delivery
claims and links after the final relevant update. The [verification guide](../references/verification-design.md)
owns these decisions; they add no tool, test-count or repetition requirement,
waive no required review, and do not establish release safety.

| What you want | Add to your request |
| --- | --- |
| Use an existing QA plan | “Reuse docs/qa/search-qa.md as the current QA document.” |
| Omit supplementary QA design | “Exclude supplementary QA design.” |
| Omit the launcher from the response | “Omit the implementation orchestration prompt.” |

Excluding supplementary QA removes the extra design work and new QA document.
It preserves meaningful feature tests, required combined evidence, source-required
certification, independent reviews, and approval gates. Those obligations remain
in the plan and handoff. Switching an existing plan to excluded mode preserves
its QA document and history, while distinguishing mandatory obligations from
supplementary proposals that no longer govern the work.

For QA without incremental planning, use `test-design`. It examines relevant
contracts, test assertions and fixtures, configured checks, CI, and existing
results without executing them. The resulting `qa-plan.md` connects important
outcomes and failure cases to proposed checks, coverage gaps, implementation
work, and a preparation handoff. It creates neither a separate incremental plan
nor a separate handoff file.

Certification work is included when required by the project or otherwise
warranted. A proposed new mandatory gate needs your decision. A certification
plan describes prerequisites, setup, expected outcomes, evidence, and responsible
owners; it does not establish certification or release readiness.

## Review the plan and hand it off

Planning produces a draft, then reconciles three distinct independent reports:

| Review | What it checks |
| --- | --- |
| Source fidelity | Requirements, exclusions, constraints, and source-defined gates are preserved; [consequential gaps](../references/verification-design.md#consequences-reversibility-and-material-questions) in the selected behavior are surfaced |
| Architecture and simplicity | Boundaries are coherent, intermediate results are safe, and unnecessary complexity is avoided |
| Verification quality | Checks have justified expected outcomes and can detect material failures |

For coordinated incremental planning, the plan, QA document, and handoff are
reviewed together. They do not need separate copies of the same review round.
Standalone QA uses those scopes for its one-document candidate. Missing reports
stay pending; an author's self-review is not independent review.

Review includes fixing verified material issues within the authorized scope.
Reviewers remain read-only; the planner fixes planning documents and the
implementation owner fixes code or tests. After collecting the reports, the
owner validates findings, makes the required corrections, and renews affected
checks and reviews before continuing affected work. Logging an issue or TODO
does not resolve it. Explicit report-only requests remain report-only; material
design decisions and missing permissions stay blocked. See
[review findings and required repairs](../skills/incremental-plan/references/gates-and-reviews.md#review-findings-and-required-repairs).

When research materially supports a requirement, design choice or acceptance
criterion, the source and verification reviews also assess its support,
applicability, limitations and relevant freshness. They distinguish findings
from assumptions and user choices, and record actual source assessment or
evidence gaps in the existing plan and handoff. Background links alone do not
require an audit. This applies with supplementary QA excluded and to standalone
QA; it adds no reviewer or approval stage. See
[research-dependent decisions](../skills/incremental-plan/references/gates-and-reviews.md#research-dependent-decisions).

Once the required reviews and decisions are resolved, the handoff normally asks
an executor to inspect the actual project and prepare the first eligible
increment. The default approval sequence is:

1. The executor prepares a concrete design from the actual code: rule owners,
   interfaces, mechanism and rationale, checks, dependencies, and recovery limits.
2. You approve that plan at **Gate 2** before implementation.
3. The executor completes the checks due before publication, resolves material
   findings from the three required local reviews, and verifies the candidate. If the route uses a commit, compare its actual
   contents with the reviewed work.
4. If the target and your grants permit the ready MR, any necessary push and their automatic
   effects, the executor opens it. Independent local checks, CI and expected
   hosted review can then run together within available capacity.
5. At **Gate 3**, you approve the final comparison after its required local and
   hosted evidence is complete. The executor records the matching commit or
   creates an authorized checkpoint. A target requiring approval before commit
   or publication keeps that order. Local-only work follows its permitted route.
6. The planner reconciles that result and identifies the next eligible step.

The [concrete-design policy](../skills/incremental-plan/references/gates-and-reviews.md#concrete-implementation-design)
requires an approach that explains how accepted rules hold across relevant
conditions and how its important claims will be checked. A file checklist is
insufficient. Initial conversion keeps future details provisional; preparation
settles them against each increment's actual predecessor. Existing mechanisms
are preferred when adequate, and trivial work needs only brief preparation.
The same duty applies with supplementary QA excluded and to standalone
verification work, using existing fields without another approval stage.

The checkpoint preserves non-Git and permitted uncommitted workflows; it does
not require exactly one commit or authorize history rewriting. See the
[increment commit checkpoint](../skills/incremental-plan/references/gates-and-reviews.md#increment-commit-checkpoint)
for candidate correspondence and exceptions.

Before Gate 2, preparation checks the relevant tool and dependency versions
against current official documentation, advisories, and compatibility requirements.
It records the sources and whether the plan remains valid, needs amendment, or
is blocked, then reconciles affected later work. Still-applicable evidence can
be reused; a newer release alone does not force an upgrade or stop. Specific
project freshness gates remain in force. The handoff carries these duties even
when supplementary QA is excluded; standalone QA carries them in its embedded
handoff. See [documentation and stack revalidation](../skills/incremental-plan/references/gates-and-reviews.md#documentation-and-stack-revalidation).

These are the defaults described by the
[gate and review policy](../skills/incremental-plan/references/gates-and-reviews.md).
Applicable scoped preapproval can remove a named pause; it does not remove
preparation, checks, independent reviews, or material decisions. Project-specific
and specialist gates remain in force.

During incremental execution, owners send concise returns with links to the
underlying checks, reports and decisions. The orchestrator inspects what the
next decision needs and reuses still-applicable evidence, expanding inspection
when access, changes or uncertainty require it. Fresh independent reviewers
still inspect their assigned sources and candidate. Token savings have not been
measured. See the [execution discipline](../skills/incremental-plan/references/gates-and-reviews.md#execution-discipline-carried-by-a-handoff).

### Use the orchestration prompt

For creation and authorized revision or continuation with unfinished increments,
the response ends with an **Implementation orchestration prompt**, unless you ask
to omit it. The prompt points to the actual saved documents and carries the
current next action. Detailed execution guidance stays in the portable handoff,
so the receiving chat does not need this plugin or the author's conversation.

Send the prompt to an execution chat when you want that work to begin. The
exported guidance assigns one orchestrator to progression across increments and
one implementation owner to each increment. Writers and shared-checkout or stack
changes stay sequential. Your configured model defaults are retained unless you
request a particular model.

Requesting only a prompt does not authorize edits to saved planning documents.
If their guidance is missing or contradictory, the prompt identifies
reconciliation as the first step instead of presenting the work as ready to run.
Standalone QA and completed implementation scope receive no start prompt;
remaining closure obligations are still reported.

### Opt into preapproved orchestration

Manual approval is the default. To prepare an export that delegates routine
approvals through an open merge/pull request stack, request:

```text
Use Preapproved orchestration for this plan; prepare the prompt to deliver
an open MR stack, with material design decisions left to me.
```

Review the generated authorization before adopting it. When you submit or adopt
it as a direct execution instruction, it delegates Gate 2 and Gate 3 decisions
and authorizes the named scope's planning reconciliation, owner and reviewer
coordination, implementation, tests, ordinary in-scope repairs, commits, pushes,
and MR creation or updates in the selected repository. Drafting or quoting the
prompt grants none of that execution authority. A gate-only bypass does not
also authorize publication.

The orchestrator records its decisions against the concrete candidates and
required evidence. Material choices about scope, behavior, architecture, public
contracts, compatibility, or consequential tradeoffs still come to you. Existing
narrower permissions and later revocations remain effective.

The mode does not authorize merging, deployment, destructive cleanup,
installation, new paid services, permission changes, provider requests or
replies, additional private-data transfers, or specialist/human certification.
Host restrictions still apply. Missing mandatory evidence remains a blocker.
The [preapproved orchestration policy](../skills/incremental-plan/references/gates-and-reviews.md#preapproved-orchestration)
defines the full scope.

### Skills, plugins and saved work

Skills and plugins used in this workflow keep your selected document locations,
templates and allowed outputs. Their default folders do not authorize extra
plans, ledgers or another execution workflow. Adding, disabling, removing or
replacing an aid does not by itself restart work or change those locations.
The executor checks current capability and permissions at the next relevant
boundary, preserves work already completed or running, and uses newly available
aids only for remaining work. Existing decisions, correction counts and valid
evidence remain applicable. Continue without an optional aid where its existing
fallback rules permit; required tools, reviews and permissions still apply.
See the shared [artifact ownership](../skills/incremental-plan/references/gates-and-reviews.md#owners-and-authority)
and [continuity rules](../skills/incremental-plan/references/gates-and-reviews.md#execution-discipline-carried-by-a-handoff).

### TDD and optional Superpowers

For testable new or changed behavior and bug fixes, implementation handoffs default
to TDD: observe a meaningful failing test, implement the smallest coherent passing
change, then refactor with checks green. Tests stay with their feature increment.
Refactoring that preserves behavior starts with adequate passing coverage;
documentation, metadata, exploration and visual work use appropriate alternatives
where test-first is unsuitable. Record the reason and evidence for material
exceptions, preserving stricter project requirements.

The executor prefers the Superpowers TDD skill when its own host exposes a
compatible, accessible and permitted version. This selects that skill, not the
whole Superpowers execution workflow. If it is unavailable, excluded or unsuitable,
the executor follows the same self-contained procedure in the handoff and records
why. No installation or extra approval is needed just to satisfy this optional
choice. To use the local procedure, say: `Do not use Superpowers for this work.`
That excludes the tool, not TDD itself.

Existing work and accepted history are preserved; missing historical test-first
evidence is disclosed rather than recreated by deleting code. Missing Superpowers
does not block ordinary implementation. Failed required tests, missing evidence
or an explicit source requirement for a named tool with no substitute still need
resolution. Planning invokes no implementation skill and provides no execution
permission. See the [TDD baseline](../references/verification-design.md#test-driven-implementation)
and [optional selection policy](../skills/incremental-plan/references/gates-and-reviews.md#optional-superpowers-tdd).

### Debugging and optional Superpowers

For a reported bug, unexpected failure or unexplained mismatch, the executor
preserves the failure evidence, investigates the affected boundary and tests an
evidence-supported explanation before correcting it. An expected failing TDD test
for the intended missing behavior does not itself start a separate investigation.
Intermittent failures and uncertain causes stay explicit; diagnostics must respect
privacy and existing permissions.

The executor prefers a compatible, accessible and permitted Superpowers
`systematic-debugging` skill when its own host exposes it. If unavailable,
excluded, incompatible or missing needed resources, it follows the complete
portable procedure in the handoff and records why. No installation or extra
approval is needed solely to obtain the optional skill. Debugging and TDD skills
are selected independently; neither requires the other plugin skill to be present.
The handoff supplies both portable procedures. `Do not use Superpowers for this
work.` selects those local procedures without excluding debugging or TDD.

Tool selection grants no additional workflow, diagnostic, Git or external-action
permissions. After a partial failure or interruption, preserve actual work,
evidence and correction counts. Missing optional tools do not block ordinary
authorized work; denied diagnostics, failed required checks, missing evidence,
material decisions and explicit mandatory-tool/no-substitute conflicts still need
resolution. Planning supplies instructions, not product execution. See the
[debugging baseline](../references/verification-design.md#portable-debugging) and
[optional debugging policy](../skills/incremental-plan/references/gates-and-reviews.md#optional-superpowers-debugging).

### Optional review tools

The required independent review scopes do not depend on a particular plugin.
The planner may recommend Material Code Review when a concrete risk warrants
its additional process, with regular independent reviews as the fallback.

At implementation-result review, the architecture reviewer runs a bounded
Ponytail pass whenever the skill is available and usable. It runs within the
existing assignment, including an authorized combined final review; it adds
no reviewer or round and needs no separate Ponytail opt-in. A normal reviewer
limit does not suppress it. Plan review has no default Ponytail pass. To exclude
it for an increment, say:

```text
Exclude Ponytail review for this increment.
```

When Ponytail is unavailable or explicitly excluded, the architecture reviewer
performs the simplicity substitute and records why Ponytail did not run. An
explicit host/project prohibition or missing separate action permission is a
named conflict to resolve, not unavailability or a completed pass. A project
that requires the named tool and forbids a substitute still needs that
obligation resolved. Validated Ponytail findings
follow the same owner repair duties as other reviews, subject to any explicit
target or workflow consent requirement. See the
[optional-review policy](../skills/incremental-plan/references/gates-and-reviews.md#simplicity-and-optional-ponytail)
for invocation conditions and fallback requirements.

### Conditional Recursive Mode assessment

Recursive Mode is assessed only if you request assessment/use or your selected
plan requires assessment. Ordinary handoffs add no discovery or status note.
When relevant, the handoff records useful local inventory evidence and asks the
receiver to check its own exposure, the selected version's prerequisites and
effects, compatibility and authority. Assessment grants no setup or invocation
permission. Optional tooling that cannot fit leaves ordinary orchestration
available; an explicit mandatory-tool/no-substitute obligation stays pending.
Standalone QA adds no discovery task or launcher.

## Continue or revise a saved plan

Bring back the current plan, handoff, selected QA document, and links to the
executor's actual preparation or result evidence.

```text
$incremental-and-test-plans:incremental-plan
Continue docs/incremental-and-test-plans/search/plan.md from the executor return.
Reconcile the linked evidence and update its plan, handoff, and current QA plan.
```

A **preparation return** can reveal that boundaries or later cards need revision.
After reconciliation and affected reviews, it returns to the same increment at
Gate 2. A proposed implementation is not a completed increment.

A **result return** can make a dependent increment eligible once the required
checks, reviews, prerequisites, and applicable result approval or bypass are
established. The planner reads existing results and current checkout evidence;
it does not run the checks. Valid unaffected evidence is reused. Missing or
stale proof produces a specific request for what is needed.

Tie each returned claim to its requirement and owning increment or QA item,
candidate/comparison, relevant inputs/environment, actual checks and independent
reports. Attempted work, implementation, observed verification and acceptance
remain distinct. A failed check remains a failure while its cause is investigated;
an environment explanation or revised expectation needs evidence.

For published increments, current required CI and expected provider review must
settle before dependent preparation. An optional provider's mere availability
creates no review obligation. Available findings are checked and repaired during
a review cooldown; exhausted allowance alone does not hold authorized commits
or pushes. Actual billing, active-review and publication restrictions still
apply. The handoff carries the review, waiting, retry and permission conditions.

Corrections use a default limit of three substantive batches for one unresolved
review sequence, or your applicable explicit finite limit, including zero. All
reports are collected before one owner correction batch; interrupted attempts
keep their count. The last permitted batch still receives its required checks
and reviews. Exhaustion leaves the issue and affected gates pending for a scoped
decision. A sequence closes only when its required affected checks and reviews
establish that the findings are resolved. Genuinely new authorized preparation
or review work after that closure may start a new sequence; moving unresolved
work to another chat or stage cannot reset its count.
The handoff carries the existing attempt note. Provider retries have separate
bounds. See the [repair policy](../skills/incremental-plan/references/gates-and-reviews.md#bounded-correction-sequences).

To revise scope, identify the authorized change and ask the planner to update
the affected pending increments. Accepted IDs, decisions, and dated history stay
intact. Existing plans can continue in their current location and format.

A useful lesson belongs beside the later work it affects, with its supporting
evidence and reuse conditions. Facts, hypotheses and decisions remain distinct.
Recheck only conditions material to its proposed reuse; the observation does
not prove later work passed. No useful supported lesson means no extra entry.

## Close the selected scope

```text
$incremental-and-test-plans:incremental-plan
Reconcile the final scope of docs/incremental-and-test-plans/search/plan.md
against every increment's evidence. Identify unmet obligations, approved
deferrals, and any separate certification or release work.
```

Closure checks the original requirements and authorized amendments against their
owning increments. The last increment passing does not prove the whole plan is
complete. Required evidence across components, unresolved obligations, and
separate release decisions remain visible.

The final **Evidence retention and cleanup review** records what to preserve,
what still has consumers, and any proposed cleanup. It sits outside the feature
increment count. The planner does not delete or compact evidence, and acceptance
does not authorize cleanup. Optional storage decisions do not block demonstrated
product scope; missing mandatory proof and source-required cleanup remain
obligations.

## When something needs attention

| Situation | Next step |
| --- | --- |
| The installed skills are missing | Check that the intended plugin is installed and enabled, then start a new chat or CLI session. Use the source-loading route in the README if installation is unavailable. |
| You have goals but no existing plan | Create the implementation plan first, or use standalone test design if you only need QA planning. |
| The planner asks which source or destination to use | Identify the primary plan and the exact documents it may create or update. |
| The result is marked review-pending | Supply applicable independent reports or use the manual review briefs. |
| An implementation return does not advance the plan | Address the named missing approval, review, check, or predecessor evidence. |
| A command or path is provisional | Have the executor confirm it against the actual project during preparation. |
| A new requirement conflicts with the saved plan | Resolve the material choice and request a scoped revision before affected implementation. |
