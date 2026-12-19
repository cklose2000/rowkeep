# Claude directory readiness audit

Reviewed December 10, 2026 (US Eastern), against public source commit
`102ab3141573078ceaa725b2f9114af97b1aa916` and Anthropic's public documentation.

The evidence column refers to paths and lines at that baseline commit. For absent files
and repository-wide checks, evidence comes from the tracked tree or GitHub repository
metadata. `SKILL.md`, `setup/`, `ops/` and `scripts/` below are under
`plugin/skills/rowkeep/`. **PASS** includes conditional requirements that do not apply to
this skill-only bundle. **GAP** records a missing item and its disposition. **CANNOT TELL**
means the outcome depends on Claude, Anthropic review or the submitting account.

Counts across both tables: 60 pass, 7 gaps fixed, 4 gaps left and 9 cannot tell.

## Repository and checklist

| Requirement | What the repository had | Status | Fix or verification |
| --- | --- | --- | --- |
| Run [`claude plugin validate`][checks] locally | `.github/workflows/ci.yml:46–49` specifies strict manifest checks before release. Both manifests passed locally. | PASS | Repeat on the candidate. |
| Use portal “Validate” and clear blockers for the exact commit. [Checks][checks] | Claude Code checks passed. The portal has its own checks. | GAP | Left. Validate ran on December 19, 2026 against this branch and reported one blocking finding. See [Verified status](#verified-status-and-the-listing). Validate again on the commit to be submitted. |
| Include [`plugin.json`][layout] in its manifest directory. | `plugin/.claude-plugin/plugin.json:1–13`. | PASS | Set the plugin path to `plugin`. |
| Submit “one plugin” per submission. [Layout][layout] | `.claude-plugin/marketplace.json:5–10` points to one plugin. | PASS | Select the plugin folder, which ships one skill. |
| Keep components and their bundled dependencies inside the plugin. [Layout][layout] | Manifest defaults and `SKILL.md:53–80`; `scripts/rowkeep.sh:2–12` resolves the adjacent Python file. Pages, registry and rules ship with the skill. | PASS | — |
| Use “regular files” for loaded entries. [Layout][layout] | Git archive inventory had regular files and directories, with no symlinks, submodules or LFS pointer files. | PASS | — |
| Remove OS metadata files. [Layout][layout] | Git archive inventory had no `.DS_Store`, `Thumbs.db`, `desktop.ini` or `__MACOSX`. | PASS | — |
| Use portable filenames and avoid case collisions. [Layout][layout] | Git archive paths checked for case collisions, device names, colons and trailing dots or spaces. | PASS | — |
| Enter a case-correct plugin path using permitted folder characters. [Layout][layout] | Git tree contains `plugin/`, also referenced in `.claude-plugin/marketplace.json:8`. | PASS | Enter `plugin`. |
| Avoid export and file-rewriting Git attributes. [Layout][layout] | `.gitattributes:1–11` uses line endings and binary markers. No other tracked attributes file. | PASS | — |
| Meet the archive, unpacked tree, entry-count and per-file limits. [Layout][layout] | Local Git archive was 2,423,150 compressed bytes and 3,395,305 unpacked file bytes across 141 entries. Largest plugin file was 249,319 bytes. | PASS | Below the 50 MiB, 256 MiB, 10,000-entry and 5 MiB thresholds. |
| Use a valid manifest with supported field types. [Manifest rules][manifestref] | `plugin/.claude-plugin/plugin.json:1–13` parses and passed the strict check. | PASS | — |
| Use lowercase ASCII letters, numbers and hyphens, with alphanumeric ends and a 64-character maximum. [Name][name] | `plugin/.claude-plugin/plugin.json:2` is `rowkeep`. | PASS | — |
| Choose a distinctive name and avoid reserved or official-looking names. [Name][name] | `plugin/.claude-plugin/plugin.json:2–6` uses Rowkeep as its identity and `plugin/README.md:9–10` identifies it as independent. | PASS | Keep the existing name. |
| Avoid exact or confusable directory names after normalization. [Name][name] | `plugin/.claude-plugin/plugin.json:2–6` establishes the proposed name. | CANNOT TELL | Directory Validate and review determine availability. |
| Avoid confusion with another product, brand or publisher. [Name][name] | `plugin/.claude-plugin/plugin.json:2–6` uses `rowkeep`, Rowkeep and Rowkeep authors. | CANNOT TELL | No obvious impersonation in the text. Owner confirms rights to the name and icon, and Anthropic decides whether the names are confusable. |
| Give a fork its own name. [Name][name] | Origin is the project's own GitHub repository. GitHub reports it as a standalone repository. | PASS | — |
| Keep display and author names in one writing system. [Name][name] | `plugin/.claude-plugin/plugin.json:3,6` uses plain ASCII. | PASS | — |
| Spell component keys exactly and keep them out of `experimental`. [Name][name] | `plugin/.claude-plugin/plugin.json:1–13` uses default component discovery. | PASS | — |
| Include [`description`, `author`, and `version`][name]. | `plugin/.claude-plugin/plugin.json:4–6` has all three. | PASS | Keep the author metadata and align version with the runtime. |
| Raise the version for each release. [Name][name] · [Updates][updates] | `plugin/.claude-plugin/plugin.json:4`, `scripts/rowkeep.py:42`, and `CHANGELOG.md:3` show 0.7.3, the latest release. The shipped skill is unchanged from that release. | PASS | Keep 0.7.3 for this metadata and documentation PR. For the next release, bump the manifest and runtime together. |
| Include a README of at least 40 words outside code blocks. [README and license][readme] | `plugin/README.md:1–109`, 1,044 whitespace-delimited words outside fenced blocks. | PASS | — |
| Supply a license file or manifest license. [README and license][readme] | `plugin/LICENSE:1–3` and `plugin/.claude-plugin/plugin.json:7` specify Apache-2.0. | PASS | — |
| Keep each non-image/font file under 256 KiB. [Files][files] | Largest, `scripts/rowkeep.py`, is 249,319 bytes. | PASS | — |
| Keep the plugin at or below 512 files. [Files][files] | Git archive baseline contains 16 files in `plugin/`. | PASS | — |
| Include only inspectable text, supported images or fonts. [Files][files] | 15 text files and `plugin/.claude-plugin/icon.png`; checks at `.github/workflows/ci.yml:44–45`. | PASS | — |
| Reference bundled README images through Markdown image syntax and keep image/font paths out of runnable code. [Files][files] | `plugin/README.md:1–109` uses no image or font references. The bundled icon is listing imagery. | PASS | — |
| Declare MCP with a command and arguments or a URL. Avoid opaque bundles. [Files][files] | No MCP configuration or bundles in the plugin tree. See manifest lines 1–13. | PASS | — |
| Pin any launched package and lock `uv run`. [Execution][execution] | `scripts/rowkeep.sh:16–30` invokes installed Python. No package launcher. | PASS | — |
| Keep custom package registries, indexes and proxies out of launcher or install flows. [Execution][execution] | `scripts/rowkeep.sh:1–30` uses the local interpreter. The plugin tree has no package configuration. | PASS | — |
| Keep credentials out, and use sensitive `userConfig` for any required secret. [Execution][execution] | No connector or credential configuration. `SKILL.md:147` tells Claude to omit secrets. The tracked tree and build archive have a repository privacy check. | PASS | No credential input is needed. |
| Keep environment credentials out of requests. [Execution][execution] | `scripts/rowkeep.py:26–40,1045,2312,2322` uses standard-library imports and non-credential environment options. Launcher probes Python only. | PASS | — |
| Make `.mcp.json` parse and satisfy the server schema. [Execution][execution] | No `.mcp.json` or `mcpServers` in the plugin. | PASS | — |
| Use the permitted type and secure URL or configuration for remote MCP. [Execution][execution] | No remote MCP server in the manifest or tree. | PASS | — |
| Start any local MCP server directly from a bundled file with plain arguments. [Execution][execution] | No local MCP server in the manifest or tree. | PASS | — |
| Use explicit paths and avoid computed paths or inline programs in hook and MCP commands. [Execution][execution] | No hook or MCP commands. `scripts/rowkeep.sh:16–30` is invoked by the skill as a local helper. | PASS | — |
| Keep hook and MCP scripts simple enough for static inspection. [Execution][execution] | No hooks or MCP commands. `SKILL.md:53–80` describes how Claude calls the helper. | PASS | — |
| Expect review for execution of even a pinned registry package. [Always reviewed][holds] | No registry package execution in `scripts/rowkeep.sh:1–30`. | PASS | — |
| Expect review for a root package manifest and lockfile install. [Always reviewed][holds] | No `package.json` or dependency lockfile in the plugin folder. | PASS | — |
| Expect review when a hook, MCP/LSP command or dynamic skill line runs code the validator cannot follow. [Always reviewed][holds] | The manifest has none of those components. `SKILL.md:53–80` gives plain instructions to invoke the shell helper and Python script. | PASS | The checklist excludes scripts described in skill prose from this particular check. |
| Supply valid hook JSON, events, types and HTTPS URLs. [Components][components] | No `hooks/hooks.json` in the plugin tree. | PASS | — |
| Let the default hook file load without naming it in the manifest. [Components][components] | Manifest lines 1–13 have no `hooks` key. | PASS | — |
| Use valid YAML front matter and one text description. [Components][components] | `SKILL.md:1–4` has valid front matter with a scalar description. | PASS | — |
| Match the expected component folder and file names. [Components][components] | `plugin/skills/rowkeep/SKILL.md:1` uses the expected path and case. | PASS | — |
| Document what the plugin runs, sends and fetches. [Security scan][scan] | `plugin/README.md:49–75` covers Python, the artifact APIs, JavaScript and scheduling, but external sending and user-granted sharing are easy to conflate. | GAP | Fixed. The README now describes what data goes to Claude and when other users can see it. Detailed retention and user controls remain in `PRIVACY.md`. |
| Ship “readable source” and disclose behavior. [Security scan][scan] | `SKILL.md:10–17,98–110,342–366`, `scripts/rowkeep.py:26–40`, and the two bundled HTML pages contain readable source. No hook code or hidden prompt execution found. | PASS | — |
| Avoid undisclosed destinations, hidden code and changes to Claude permissions. [Security scan][scan] | `setup/SETUP.md:109–125` declares access rules for the new artifacts with consent. `setup/capabilities.json:2–19` scopes log and vault access. Source inspection found no direct network client in the script or external resources in the pages. | PASS | Disclose account-native tools, scheduling and sharing. The official scan result is tracked below. |
| Compare realistic output with and without the skill. [Behavior test][behavior] | `docs/REVIEW.md:43–76` gives expected answers, but no no-plugin comparison. | GAP | Fixed. The walkthrough now includes a comparison. Live execution is tracked below. |
| Test each intended surface and explain feature dependencies. [Behavior test][behavior] · [Client support][clients] | `plugin/README.md:97–101` flags artifact tools but has no client matrix. `setup/SETUP.md:38–52` lists the two setup tool paths. | GAP | Fixed. README gives the feature matrix and separates supported skill loading from conditional runtime access. |
| Execute the live client, persistence, isolation and no-plugin checks. [Behavior test][behavior] · [Client support][clients] | `README.md:150–247` documents earlier tests. There is no live result for these candidate checks. | GAP | Left. Run the walkthrough on intended clients and in two distinct Claude accounts. Mock tests do not verify live permissions. |

## Submission form, policy and install

| Requirement | What the repository had | Status | Fix or verification |
| --- | --- | --- | --- |
| Host the plugin on GitHub and make the repository public before publication. [Prerequisites][pre] | GitHub confirmed the repository is public and its default branch is `main`. | PASS | — |
| For private source only, consent to source upload and install the Claude GitHub App in the submitting organization. [Private source][private] | The repository is public. | PASS | The private-source setup does not apply. |
| Connect a GitHub account with push access in the submitting Claude organization. [GitHub access][github] | GitHub CLI reported repository admin access. Claude's connection and scope are separate. | CANNOT TELL | Owner selects and connects the GitHub account in the correct Claude organization. |
| Use a submitting account with the required plan and role. [Prerequisites][pre] · [Eligibility][eligibility] | Repository cannot establish the owner's Claude plan, role or identity. | CANNOT TELL | Owner chooses Pro, Max or Ultra, a Team or Enterprise Owner, or an Enterprise account with delegated Directory permission. |
| Select “Plugin bundle” and submit a separate listing for a publisher-owned remote MCP server if referenced. [Form][form] | Manifest lines 1–13 describe a skill-only bundle, without remote MCP. | PASS | Choose Plugin bundle. |
| Supply “Repository,” “Plugin path,” and “Branch or tag.” [Form][form] | `.claude-plugin/marketplace.json:7–8` identifies `plugin`; GitHub confirmed `main`. | PASS | Use the public GitHub URL, `plugin` and default-branch tracking once the changes land. |
| Confirm listing details read from the manifest and README. [Form][form] · [Listing metadata][listing] | `plugin/.claude-plugin/plugin.json:2–12` has the name, author and documentation, support and privacy links. An icon file is present without an `icon` field. The short description omits the tool prerequisites. | GAP | Fixed. Set the icon path and explain the artifact database requirement in the description. Owner verifies the resulting preview. |
| Disclose whether the plugin reads or stores personal data. [Form][form] | `PRIVACY.md:12–26`; `SKILL.md:128–149` describes actor and payload fields. | PASS | Proposed answer is Yes. Include names, employers, roles, account IDs, and user-supplied text. |
| Disclose sending to services other than declared connectors. [Form][form] | `PRIVACY.md:96–110`; `SKILL.md:53–80`; `setup/log-page.html:1051–1066`; `setup/vault-page.html:115–123`. | PASS | Proposed answer is No. Claude's own artifact tools handle data. Account sharing is controlled by the user. |
| Disclose retention. [Form][form] | `PRIVACY.md:71–94` documents persistence and removal for artifacts, chats, working files, skill links and schedules. | PASS | No automatic expiry. Deletion is per location. |
| Disclose whether the plugin is for people under 18. [Form][form] | `PRIVACY.md:112–114` states the intended audience. | PASS | Proposed answer is No. |
| Supply a reachable contact email and verified support contact. [Form][form] · [Policy §3][policy] | `plugin/.claude-plugin/plugin.json:11` links public GitHub Issues, which is enabled. `SECURITY.md:500–506` links private vulnerability reporting, which GitHub reports enabled. No public support email is listed. | GAP | Left. Owner supplies and verifies Anthropic's contact email and confirms whether to publish a support address. |
| Accept the four acknowledgements and comply with the policy and terms. [Form][form] · [Terms][terms] | `plugin/LICENSE:1–3` covers code licensing. That cannot establish the submitter's rights, authority, or acceptance of terms. | GAP | Left. Owner reviews and accepts the portal acknowledgements and confirms distribution rights. |
| Use the correct organization and avoid duplicate or over-limit submissions. [Duplicates][duplicates] | GitHub source identifies one plugin folder. It does not reveal other Claude submissions or the rate limit. | CANNOT TELL | Owner confirms ownership and checks the intended organization for an existing submission before creating one. |
| Confirm details and choose webhook or scheduled updates, plus the auto-publish setting. [Form][form] · [Publish][publish] | GitHub repository has a default branch. Portal settings are owner choices. | PASS | Draft proposes Scheduled check only and auto-publish off. Webhook setup requires GitHub admin access. |
| Confirm the exact tracked commit passes the post-submission validation and security scan. [Scan and review][review] | Local strict validation passed. Anthropic's hosted scan and review determine the outcome. | CANNOT TELL | Owner checks the result in Versions if they submit, and handles a hold or refusal before publishing. |
| Publish only a passing version and use the permitted release settings. [Publish][publish] · [Updates][updates] | GitHub has release `v0.7.3`. Directory review and publication are separate. | CANNOT TELL | Owner reviews the approved version and requests publication if desired. |
| Avoid misleading Anthropic branding or endorsement. [Terms][terms] · [Trademark Guidelines][marks] | `plugin/.claude-plugin/plugin.json:2–6` names Rowkeep, and `plugin/README.md:9–10` identifies the independent project. | PASS | Keep product identity distinct and use Claude references to explain compatibility. |
| Publish accessible data collection, use and retention information. [Policy §3][policy] | `PRIVACY.md:10–110` and `plugin/.claude-plugin/plugin.json:12` provide a public policy and illustrate data handling. | PASS | Owner verifies accuracy and any privacy obligations before accepting the terms. |
| Limit collection to necessary context and avoid querying Claude memory or chat history. [Policy §1][policy] | `SKILL.md:98–110,342–366` restricts capture to work events in the current conversation and forbids transcripts, summaries and memory or past chats. | PASS | Review opt-in event capture with made-up data and keep automatic logging off during baseline tests. |
| Assess policy treatment of durable records, opt-in logging and account artifacts. [Policy §1][policy] | `SKILL.md:98–110` persists a logging preference and intentionally records work facts. `setup/SETUP.md:109–125,285–322` creates artifacts and can schedule agreed database work. Policy also limits persistent conversation-derived profiles or behavior changes and extraction from user-generated files. | CANNOT TELL | Owner confirms Anthropic's interpretation for user-directed artifact records, file-backed database reads and saved preferences before attesting compliance. |
| Keep instructions visible and avoid external instructions or unwanted tools. [Policy §2][policy] | `SKILL.md:10–17,342–366` treats retrieved records as data. `ops/BRIEF.md:17–26` limits scheduled actions. No bundled connectors. | PASS | Follow the walkthrough's instruction-as-text check. |
| Document intended use and troubleshooting for new users. [Policy §3][policy] | `plugin/README.md:3–35,87–107` explains use and install, but gives little help when a session lacks a required tool. | GAP | Fixed. README leads with setup and explains where to recover from missing tools and missing log access. |
| Provide a standard sample account and test data where applicable. [Policy §3][policy] | `docs/REVIEW.md:13–25,29–76` has sample data and says Rowkeep has no account or keys. | CANNOT TELL | Use two Claude accounts with the needed features. Owner confirms whether Anthropic needs any additional reviewer access. |
| Give at least three working examples. [Policy §3][policy] | `plugin/README.md:28–32` and `docs/REVIEW.md:43–76` cover follow-ups, approval totals and document history. | PASS | — |
| Give reviewers a create, write, reload and private-account isolation walkthrough. [Policy §3][policy] · [Behavior test][behavior] | `docs/REVIEW.md:29–84` covers creation, writes and opening the artifact. It omits a reload in a clean session and a two-account private access check. | GAP | Fixed. Existing walkthrough covers both cases now with fictional data and expected results. |
| Verify control of service endpoints and external resources. [Policy §3][policy] | No publisher-operated service or remote MCP. `setup/SETUP.md:38–48` uses Claude-native tools; pages use their own artifact databases. | PASS | Owner confirms rights to the supplied source and listing materials. |
| Maintain the software and notify Anthropic of material changes. [Policy §3][policy] | `CHANGELOG.md:3` records releases; `SECURITY.md:500–506` documents reporting. | PASS | Owner maintains the listing and reports material changes after publication. |
| Support direct installation from the repository. [Marketplace][marketplace] | `.claude-plugin/marketplace.json:1–12` passed strict validation and points to `./plugin`. | PASS | Keep the marketplace and document the Claude app install path. |
| Prepare values for all publicly documented form inputs. [Form][form] | `plugin/.claude-plugin/plugin.json:2–12` and `PRIVACY.md:10–114` had source material, but no form packet. | GAP | Fixed. See [Directory submission](directory-submission.md) for proposed values and owner inputs. |

[checks]: https://claude.com/docs/plugins/pre-submission-checklist#run-the-checks-before-you-submit
[layout]: https://claude.com/docs/plugins/pre-submission-checklist#repository-and-folder-layout
[name]: https://claude.com/docs/plugins/pre-submission-checklist#manifest-and-plugin-name
[readme]: https://claude.com/docs/plugins/pre-submission-checklist#readme-and-license
[files]: https://claude.com/docs/plugins/pre-submission-checklist#files-in-the-plugin-folder
[execution]: https://claude.com/docs/plugins/pre-submission-checklist#review-what-the-plugin-runs-and-connects-to
[holds]: https://claude.com/docs/plugins/pre-submission-checklist#choices-a-reviewer-always-checks
[components]: https://claude.com/docs/plugins/pre-submission-checklist#hooks-skills-commands-and-agents
[scan]: https://claude.com/docs/plugins/pre-submission-checklist#prepare-for-the-security-scan
[behavior]: https://claude.com/docs/plugins/pre-submission-checklist#test-the-plugins-behavior-before-you-submit
[pre]: https://claude.com/docs/plugins/submit#before-you-submit-a-plugin
[form]: https://claude.com/docs/plugins/submit#submit-a-plugin
[duplicates]: https://claude.com/docs/plugins/submit#submission-limits-and-duplicates
[github]: https://claude.com/docs/plugins/submit#connect-your-github-account
[private]: https://claude.com/docs/plugins/submit#submit-from-a-private-repository
[review]: https://claude.com/docs/plugins/submit#after-you-submit-a-plugin
[publish]: https://claude.com/docs/plugins/submit#publish-a-passing-version
[updates]: https://claude.com/docs/plugins/submit#update-a-published-plugin
[eligibility]: https://claude.com/docs/directory/publish#confirm-you-can-submit-to-the-directory
[clients]: https://claude.com/docs/plugins/platform-support
[marketplace]: https://code.claude.com/docs/en/plugins/create-marketplace
[manifestref]: https://code.claude.com/docs/en/plugins/manifest-reference#validate-the-manifest
[listing]: https://code.claude.com/docs/en/plugins/manifest-reference#directory-listing-fields
[policy]: https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy
[terms]: https://support.claude.com/en/articles/13145338-anthropic-software-directory-terms
[marks]: https://www.anthropic.com/legal/trademark-guidelines

## Verified status and the listing

Verified is a status of the publishing organization, not a review of the plugin. The
listing depends on it. The portal's Validate, run on December 19, 2026 against this
branch, passed 6 of 7 checks and reported one blocking finding on
`skills/rowkeep/scripts/rowkeep.py`: “The directory accepts scripts, programs, and other
restricted files only from Verified organizations, and your organization isn't one.” The
public checklist does not state this rule. Rowkeep cannot work without its script, so the
submission waits for Verified. The same run gave four warnings on listing fields in
`plugin.json` (`documentationUrl`, `privacyPolicyUrl`, `supportUrl`, `icon`), each marked
“No action needed.”

The request filed November 23, 2026 was not granted on December 4, 2026: Anthropic
verifies registered organizations only and could not confirm one behind the request,
which named an individual. Paid plan and proven domain (`ckrockai.com`) were met.

- A new request is possible from the evening of December 19, 2026 (US Eastern), 15 days
  after the decision. It needs the legal name of a registered organization that matches
  the website and domain.
- An appeal is possible until June 4, 2027. A rejection upheld on appeal blocks Verified
  for 12 months, so appeal only with new evidence.
