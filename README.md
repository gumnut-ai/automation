# Shared automation

Composite GitHub Actions for isolated, subscription-backed Claude review and
standing PR approval, plus a native dependency publisher boundary. Consumers pin a reviewed immutable commit. This repository
contains shared mechanics; repository policy and activation stay with callers.

| Component | Interface |
| --- | --- |
| `actions/claude-dispatch` | No inputs; validate metadata and dispatch the trusted default-branch workflow |
| `actions/claude-prepare` | No inputs; re-fetch admission, create an execution check, build the isolated runtime; output validated identity, launcher, prompt and arguments |
| `actions/claude-report` | Admission/check ID and official Action results; finish the execution check and retain sanitized usage. When inference did not complete, the check says so and gives the safe failure category and the manual re-request |
| `actions/daemon-delivery` | `validate-proposal` (default `false`); resolves fresh native PR reviewer targets; exports `DAEMON_DELIVERY_TRUSTED` and `trusted-directory` |
| `actions/dependency-delivery` | No inputs; preserves trusted helpers and constrains the pinned native gh-aw publishers; exports `DEPENDENCY_MAINTENANCE_TRUSTED` and `trusted-directory` |
| `actions/codex-runtime` | No inputs; installs the packaged integrity-locked Codex runtime and exposes native detector discovery |
| `native-toolchain/gh-aw-v0.89.21.cjs` | Three bounded compatibility operations for the pinned native compiler; see [the contract](native-toolchain/README.md) |
| `dependency-maintenance/compile.cjs` | Run from a consumer root with `/path/to/gh-aw`; compiles and corrects the fixed `dependency-maintenance` workflow for gh-aw v0.89.21 |
| `actions/pr-approval` | `operation`: `source`, `route`, `inspect`, or `publish`; bot identity, numbers and publisher token as applicable; no activation setting |

See each `action.yml` for exact input and output names.

## Use in a consumer

Copy [the consumer example](examples/consumer/) into a repository. Pin each
component's action references to one reviewed full commit SHA. Approval actions
can use a different revision from Claude actions, so an approval update need not
upgrade the inference runtime. Examples pin a published source revision;
verify the selected revision before deploying. Keep the filenames
`claude-review.yml`, `pr-approval-request.yml` and `pr-approval-coordinator.yml`:
request routing verifies those names and the native admission receipt step.
Customize `.github/claude-review/INSTRUCTIONS.md` on the trusted default branch.
Use a GitHub-hosted Linux runner with Docker; shared scripts use its Node runtime.

Keep `anthropics/claude-code-action` directly in the consumer workflow, pinned to
the `ACTION_SHA` exported by `claude-review/config.cjs`. Its official App exchange
and SDK stay on the host; the custom launcher starts a nonroot, read-only CLI
container without host credentials. The host Action/SDK and isolated CLI have
independent version pins; qualify their selected pair with the provider-free
container suite rather than assuming their versions must match. Action v1.0.298
defaults to CLI 2.1.345 and locks Agent SDK 0.3.337. The caller uses isolated CLI
2.1.295. Keep the official Action pin in both caller workflows, `ACTION_SHA`, the
CI backend checkout and the SDK version assertion aligned for each update. A
model proxy and allowlisted MCP gateway mediate inference and GitHub access. The GitHub backend exposes read tools only.
A summary backend posts only to the admitted PR, using its validated host identity
instead of model-supplied destinations. Local review policy must use
`mcp__review_summary__add_review_summary` for the summary and
`mcp__github_inline_comment__create_inline_comment` for inline findings. Admission
re-fetches live metadata, accepts only open, non-draft same-repository PRs targeting the default branch, and checks
manual actors or automatic dispatch origins. Contributor code is never executed
by the privileged reviewer jobs.

The caller owns the official Claude App installation and the OAuth subscription
secret `CLAUDE_CODE_OAUTH_TOKEN`. OAuth is the supported inference credential. It
also owns permissions, policy, required CI, review requirements, schedules and the
standing approval App. Review runs whenever the caller workflow is installed on
the default branch; there is no separate activation setting. Add the workflow
only after those are deliberately configured, and disable it in GitHub Actions
to stop new reviews.

Runtime preparation reports the exact trusted service image pin when a pull
fails or times out. The execution check receives the fixed preparation failure
category even when inference never starts; Docker stderr and credentials remain
withheld. A failed preparation does not count as a completed review.

Standing approval runs automatically when the consumer workflows and reviewer
App are installed and its publisher credentials are provisioned. There is no
separate activation mode. Set `PR_APPROVAL_BOT_LOGIN` to the App's exact identity;
this identifies the reviewer for duplicate suppression and publication readback.
Assessment independently reads reviewer evidence and CI; it does not itself
review code. An execution check alone is not a sign-off.

Before merging a new consumer, provision a separate `pr-approval-publisher`
environment restricted to the protected default branch, with required human
reviewers as appropriate. Store `PR_APPROVAL_APP_ID` and
`PR_APPROVAL_APP_PRIVATE_KEY` there. Referencing a missing environment in a job
can create an unprotected empty environment; the workflow does not provision its
protection or credentials. The App installation needs Contents write
for approvals that count toward protected-branch requirements; the runtime
installation token requests only Pull requests write, scoped to the intended
repository. Only the publisher job mints its token, then
reassesses immediately before publishing. Never pass that token to assessment or
inference. A missing installation or credential cannot produce a publisher
token or approval. These examples do not install the App or provision its
credentials or environment protection. Pause approvals with GitHub's native
workflow disable control on both approval workflows, cancelling active runs
separately; uninstalling the reviewer App also revokes publication access.
Neither action dismisses approvals already submitted. Legacy activation-mode
variables no longer affect these actions; remove them when updating consumers.

## Reviews in this repository

This repository also consumes the published review and approval actions. Its
workflows pin previously reviewed shared commits, so a PR changing those actions
cannot replace the privileged implementation used to review or approve itself.
Claude reviews automatically after eligible same-repository PR events; Codex
supplies its independent sign-off through the installed integration. The approval
coordinator requires both sign-offs and passing current-head CI before publishing
with the separate reviewer App. Approval does not merge or release code.

Before merging the initial installation, configure the publisher environment and
App access described above. The organization-level subscription secret and App ID
may be inherited; the private key stays in `pr-approval-publisher`, restricted to
`main`. After merge, verify the review-to-approval path on an eligible PR. Static
checks cannot establish credential readiness or successful hosted publication.

## Native daemon human review handoff

`actions/daemon-delivery` runs in a trusted native gh-aw safe-output job after
v0.89.21 setup has populated `$RUNNER_TEMP/gh-aw/actions`, before native output
processing or any candidate branch checkout. Pin gh-aw setup to
`c35393777e5604a63721d09512263b1383301d4f` and this action to a reviewed immutable
commit. The action verifies the exact `add_reviewer.cjs` and handler-manager
hashes before patching either helper. It preserves native dependency ordering
while making reviewer requests depend on their newly created PR's temporary ID.
The native handler continues to own the API call and its configured restrictions.

The action copies trusted preparation, reviewer and human-account exclusion
helpers into a fresh `$RUNNER_TEMP` directory. It exports
`DAEMON_DELIVERY_TRUSTED` and the `trusted-directory` output. Subsequent readback
steps can load `require(process.env.DAEMON_DELIVERY_TRUSTED +
'/human-reviewer.cjs').isHumanReviewer`. A separate job can use that same helper
from a trusted checkout of `daemon-delivery/human-reviewer.cjs` at the same
reviewed shared revision; the environment export is local to the publisher job.
Dependency delivery uses this same canonical account-exclusion helper.

The `validate-proposal` input defaults to `false`, preserving patch-only callers.
With `true`, the caller must supply `GH_AW_AGENT_OUTPUT` through the step's
environment. Before patching, validation requires a clean native output envelope
with unambiguous proposal temporary IDs and human reviewer requests bound to those
proposals in the same repository. Proposals without reviewers remain valid.
Both modes constrain reviewer delivery to the current activation's resolved
same-repository PRs and eligible humans, without team reviewers. Proposal and
reviewer counts remain agent policy.
Configure native `add-reviewer.target: '*'`; fixed or triggering targets are
rejected because they override the published PR number. Reviewer logins must be
canonical GitHub usernames, without surrounding whitespace.

Callers with repository-specific write boundaries run the captured-artifact security
preflight in `safe-outputs.steps` after this action and before Process Safe Outputs:
`node "$DAEMON_DELIVERY_TRUSTED/native-transport.cjs" -- node "$GITHUB_WORKSPACE/.github/maintainer/validate-patch.cjs"`.
Run from the trusted dispatch checkout with `GH_AW_AGENT_OUTPUT` pointing to the
collected native JSON envelope, plus `GITHUB_REPOSITORY`, `GITHUB_SHA` and
`RUNNER_TEMP`. The absolute validator must come from that trusted checkout. A fixed trusted
Python validator is also supported with `-- python3 /absolute/validator.py [args...]`;
the command and arguments must be workflow literals or trusted dispatch metadata,
never agent output. Use the validator for the workflow's admitted role.
The preflight reconstructs every captured creation in a separate disposable Git
repository, checks the captured source ancestry and repository identity, and runs
that original validator with `GITHUB_SHA` set to the captured base. It accepts
creation, bound reviewer and native signal outputs only; unexpected mutations or
missing, malformed, stale or changing artifacts fail before publication. Patch
artifacts must embed the exact captured source base through the native header. Candidate
hooks and scripts are never executed; Git configuration and child credentials are
isolated. The validator may use `python3` from the runner PATH. Proposal and
reviewer counts, readiness and review policy stay with callers and agents.

Callers retain publisher authentication, permissions, admission, native safe-output
limits, work selection, review readiness, history, deduplication and delivery
readback. This action creates no credentials or additional publication policy.
It does not update or activate any consumer. Native integration tests use only
synthetic fixtures and the pinned source; real delivery remains a consumer check.

## Native dependency delivery

`actions/dependency-delivery` runs in a caller's trusted native gh-aw safe-output
job after v0.89.21 setup has populated `$RUNNER_TEMP/gh-aw/actions`, before any
publisher or candidate branch checkout. Pin gh-aw to
`c35393777e5604a63721d09512263b1383301d4f`. The action verifies the exact native
publisher source hashes before patching either file; source drift fails closed.
It copies delivery, preparation and human-account exclusion helpers from the
pinned shared action into a fresh directory under `$RUNNER_TEMP`, then applies
the native guards. It exports that directory through
`DEPENDENCY_MAINTENANCE_TRUSTED` for subsequent job steps and the
`trusted-directory` action output. The action has no inputs and creates no
credentials. The caller retains its existing isolated publisher authentication,
permissions, native safe-output configuration, protected-file policy and gates.

The delivery guard accepts same-repository open PRs targeting `main`, with exact
Dependabot or Renovate bot identities, or the exact Gumnut bot identity on a
`dependency-maintenance/` branch. Repairs require native signed commits and
`fallback_as_pull_request: false`. The guard binds native signed mutations to
the captured PR head through native compare-and-swap, disables Git push fallback
and replacement PR publication, and stops after an uncertain mutation. Native
bundle checks also inspect the resulting PR tree for protected files, including
merge-only changes. Native transport limitations still apply.

The human handoff accepts `{ pull_request_number, head_sha, reviewer, action }`,
where `action` is `assign` or `request_review`. It validates the exact PR head,
a human account with repository write access and known automation exclusions,
executes the selected action once, then reads back the result. Proposal caps,
review readiness, history, deduplication and work selection remain caller/agent
policy. Inspect uncertain publication before another run.

The [disabled synthetic consumer source](examples/consumer/.github/workflows/dependency-maintenance.md)
shows the complete native integration: read-only agent permissions and GitHub
tools, native creation and signed repair outputs, the human handoff script, and
the pinned shared action in `safe-outputs.steps` after native setup. Its explicit
`false` gate disables execution; it has no schedule. The publisher environment
and unset App references are examples only. Keep publisher credentials scoped to
the protected environment, outside the agent job.

Compile locally with the pinned v0.89.21 compiler:

```bash
gh aw compile --dir examples/consumer/.github/workflows --action-tag c35393777e5604a63721d09512263b1383301d4f
```

The example distributes raw native source only; remove the generated lockfile
after local validation. It does not include the admission steps or explicit AWF
image pins required by the shared compiler below. Its raw v0.89.21 output needs
`permission-issues: read` alongside `permission-pull-requests: write` in both
publisher App-token steps: native reviewer label checks need Issues read, which
that compiler omits. A real caller must review and commit its corrected workflow. Review generated
permissions, container pins, environment protection, credentials and repository
policy before any separate activation decision. Local contract tests establish
source compatibility and fixture behavior; hosted credential isolation and real
publication require separate consumer validation.

### Shared dependency compiler

Compatible consumers can replace their local correction wrapper with
`dependency-maintenance/compile.cjs` from an immutable checkout of this repository.
From the consumer repository root, check out a reviewed full commit (use the same
revision as its shared delivery action), then run the CLI directly:

```bash
git clone https://github.com/gumnut-ai/automation.git .shared-automation
git -C .shared-automation checkout --detach "$AUTOMATION_SHA"
node .shared-automation/dependency-maintenance/compile.cjs "$GH_AW_COMPILER"
```

Set `AUTOMATION_SHA` to the reviewed full commit and `GH_AW_COMPILER` to the local
v0.89.21 executable. Keep the temporary shared checkout out of consumer commits.
The CLI invokes `compile dependency-maintenance` with the pinned setup action and
`--no-check-update`, then corrects `.github/workflows/dependency-maintenance.lock.yml`.
It leaves the workflow source unchanged. The source must include admission steps
that generate `pre_activation`, Contents/Actions read under `on.permissions`, three digest-qualified `sandbox.agent.images`
entries (`agent`, `apiProxy`, `squid`), and a scalar `safe-outputs.environment`.
Native generation must produce `safe_outputs` and `conclusion`, each with one
publisher App-token step, plus the `detection` job using AWF v0.28.25.

Declare `on.permissions` with `contents: read` and `actions: read`; the pinned
native compiler applies those scopes to admission. The shared compiler verifies
the source declaration and generated read scopes. Its corrections pin detector
images to the source digests, add Issues read to both publisher tokens, and remove
the caller's publisher environment from other jobs. They also normalize the setup
release label and preserve source action annotations. The compiler also preserves the native repair baseline through output collection,
gives the custom handoff script transport capacity of 100 and propagates native
collection errors to the agent result before publication. Callers set native
creation and repair capacities to the compiler-supported maximum of 10, and
reviewer transport capacity to 100. Omitting capacities restores smaller native
defaults. These ceilings do not enforce the agent's
one-proposal or handoff policy. Work caps, readiness and deduplication remain
agent instructions. The original
native repair tool still captures the baseline, and the publisher still rejects
stale heads through signed compare-and-swap.

Repository policy, schedules,
activation gates, image selections, credentials and environment protection remain
caller-owned. Unexpected source or generated structure fails the command; any raw
lockfile left by native compilation is unvalidated and must not be committed or
deployed. Review the generated diff before committing it. This CLI supplies the
corrections above for compatible consumers; no manual lockfile patch is needed.

## Shared daemon instructions

`daemons/librarian.md`, `daemons/codebase-maintainer.md` and
`daemons/dependency-maintenance.md` contain portable role instructions as plain
Markdown. A consumer embeds its selected role file through a native gh-aw import
pinned to a reviewed full commit SHA, with `inlined-imports: true`, and applies it
together with its local daemon policy. Compilation embeds the instructions; the
agent does not fetch policy at runtime.

For example, add `inlined-imports: true` and an `imports` entry of
`gumnut-ai/automation/daemons/librarian.md@<reviewed-full-commit-sha>` to the
consumer's workflow frontmatter, replacing the placeholder with its reviewed SHA.

Every PR-publishing daemon also needs a native branch-update output and imports
`daemons/pr-repair.md` alongside its role instructions, pinned to a reviewed full
commit SHA. That shared instruction covers maintaining the role's own PRs;
additional repair targets, such as dependency bots, remain caller policy. Keep
ownership, scope, caps and readiness judgments with the agent. Keep native repair
credentials in the isolated publisher and disable replacement-PR fallback.

The consumer owns scope, schedules, activation, limits, required checks,
dependency exceptions, release evidence, lifecycle and retirement rules, and
human review policy. The shared files supply common behavior without caller
frontmatter or a configuration schema. Updating a shared file does not update
consumers: review the change, update the immutable import and regenerate each
consumer workflow while preserving its local policy.

## Standing approval policy

Reviewer sign-offs and the coordinator's approval are standing decisions that
can persist across pushes. A new commit or deleted review comment does not by
itself revoke an existing approval. Later reviewer concerns can cause the
coordinator to withdraw its own approval; maintainers can explicitly dismiss it.

Reviewer messages are generated text, not a strict serialization format.
Claude's explicit verdict data is read independently of surrounding Markdown,
HTML, quotes, code fences or prose. Field order, capitalization, quoted values,
colon/equal separators, extra key/value metadata and agreeing repetitions are
accepted. A clean declaration still needs a recognized verdict and consistent,
valid head/base revisions; conflicting declarations cannot establish approval.
A valid Claude verdict is authoritative for surrounding summary prose. Explicit
concern declarations and significant-finding markers take precedence over clean
output. A mistaken clean verdict accompanied only by contradictory summary prose
can therefore approve; the coordinator does not semantically re-review the text.
The canonical example format remains recommended, rather than required verbatim.

Unreadable or ambiguous feedback, including an unclassified formal approval body,
withholds a new coordinator approval but does not create a request for changes or
withdraw an existing standing approval.
It also cannot clear a known concern. A later clear sign-off can settle unclear
summary output; unresolved significant or unclassified inline findings continue
to withhold new approval. Identity, PR eligibility, human dismissals, complete
evidence collection and isolated publication remain separate enforcement checks.

CI is an independent merge condition, owned by the consumer. Pending or failed
CI does not revoke an existing approval, and an approval is not a signal that
current CI is green. The implementation currently waits for observed
current-head CI to pass before publishing a new coordinator approval; that
publication gate does not change the approval's lifetime.

## Updates and rollback

Use GH-AW through supported configuration and documented extension points.
Existing compiler/runtime corrections are migration debt; do not extend them or
add private-helper dependencies. Caller-specific design and evaluation records
belong in the caller's documentation.

A shared change does not update consumers. Review its diff, run validation, then
update the affected component's pins together in one consumer PR. Keep policy,
inference gates and environment protection local. New standing-approval
installations publish automatically once their workflows, App credentials and
review/CI prerequisites are ready; verify admission, rejection, review evidence
and publication readback. Roll back by restoring the previous reviewed SHA and
its compatible caller interface for that component. Disable both approval
workflows to stop new approval work while investigating; inference retains its
own caller gate. Already-running jobs require cancellation.
Official Action/runtime pin changes need a coordinated consumer update.

## Validation

Run `npm test` (no installation required). CI also exercises the packaged
locked Codex installer on Linux with a version-only command and no provider
credentials. Native delivery integration tests
run when `GH_AW_SETUP_DIR` points to the pinned `actions/setup/js` source directory:

```bash
GH_AW_SETUP_DIR=/path/to/gh-aw/actions/setup/js node --test daemon-delivery/*.test.cjs dependency-maintenance/*.test.cjs
```

CI checks out the immutable native source and enables these tests, which use only
disposable local Git fixtures and dummy identities. CI also checks workflow syntax and
security and runs the opt-in Linux Docker isolation/transport suite using dummy
credentials. It builds `claude-review/runtime`, pulls digest-pinned sidecars,
checks out the pinned official Action and installs its frozen production backend
dependencies with scripts disabled. No provider secrets are available to CI.

The Docker suite proves transport and credential boundaries against fixtures;
it does not validate paid inference, subscription health, real App exchange,
repository/environment protection, delivery of a real review or production
approval eligibility. Those require separately authorized consumer validation.
`tests/fixtures/workflows` are regression inputs, not deployable examples. Keep
all examples and fixtures synthetic and suitable for public distribution.
