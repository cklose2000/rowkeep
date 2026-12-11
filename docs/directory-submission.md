# Claude directory submission

Proposed values based on the public [plugin submission instructions][] and
[manifest reference][]. Use the reviewed commit on the repository's default branch.

| Step and field | Proposed value |
| --- | --- |
| **What would you like to submit?** | Plugin bundle |
| **Repository** | `https://github.com/cklose2000/rowkeep` |
| **Plugin path** | `plugin` |
| **Branch or tag** | Leave blank to track `main` after the changes land. |
| **Listing details** | The portal reads these from the manifest and README. Name: **Rowkeep**. Publisher name in the manifest: **Rowkeep authors**. Version: **0.7.3**. Short description: “Keep a work activity log, company and deal records, and follow-ups in your Claude account. Requires a session with Claude's artifact database tools.” Long description: the [plugin README](../plugin/README.md). |
| **Listing links and icon** | [Documentation](https://github.com/cklose2000/rowkeep#readme), [support](https://github.com/cklose2000/rowkeep/issues), [privacy policy](https://github.com/cklose2000/rowkeep/blob/main/PRIVACY.md). The manifest points to the bundled icon. There is no separate Rowkeep service or project terms URL. |
| **Reads or stores personal data** | **Yes.** Rowkeep reads and stores work records that may include names, employers, roles, artifact member IDs, and information the user chooses to record. Its skill tells Claude to keep contact details and sensitive personal data out of rows. |
| **Sends data to services other than declared connectors** | **No.** The bundle has no connectors and sends no records to Rowkeep or other third-party services. It reads and writes records through Claude's own artifact tools. Content may appear in Claude conversations, working files, and artifacts the user chooses to share. |
| **How long it keeps data** | Rowkeep applies no automatic expiry. Rows and backups stay in their artifacts until those artifacts are deleted. Conversations, scheduled sessions, and local working files are removed separately. Claude's retention applies to data stored by Claude. |
| **Intended for people under 18** | **No.** |
| **Contact email** | Owner supplies an address Anthropic can reach. |
| **Acknowledgements** | Owner reads and accepts all four if accurate. The public instructions give the count and leave the wording to the form. |
| **How new versions reach the directory** | **Scheduled check only**. GitHub push webhook is also available with repository admin access. |
| **Auto-publish passing versions** | **Off**, so the owner can review changes before publication. |

On **Source**, validate the exact commit and fix any blocking findings before continuing.
Revalidate if the commit changes. Review the app support the portal detects and the
[reviewer walkthrough](REVIEW.md). For this skill-only bundle, the reviewer can create
sample data using Claude accounts with artifact access.

## Owner decisions and inputs

1. Choose the Claude account and organization that should own the listing. Individual
   publishers need Pro, Max, or Ultra. Team and Enterprise Owners can submit, as can
   Enterprise members with delegated Directory permission. Connect a GitHub account with
   push access in that Claude organization. [Eligibility][]
2. Supply the verified contact email and decide whether to list a public support email
   alongside GitHub Issues. Confirm the private security reporting channel and the
   publisher identity and rights.
3. Confirm the data answers, test the supported clients and the two-account walkthrough,
   and provide test access only through an approved reviewer channel if requested.
4. Read the [Directory Policy][] and [Directory Terms][], check all four acknowledgements,
   and decide whether to submit. Confirm the tracked source and update settings and decide
   when to request publication after approval.

[plugin submission instructions]: https://claude.com/docs/plugins/submit#submit-a-plugin
[manifest reference]: https://code.claude.com/docs/en/plugins/manifest-reference#directory-listing-fields
[Eligibility]: https://claude.com/docs/directory/publish#confirm-you-can-submit-to-the-directory
[Directory Policy]: https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy
[Directory Terms]: https://support.claude.com/en/articles/13145338-anthropic-software-directory-terms
