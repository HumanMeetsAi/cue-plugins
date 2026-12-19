# cue

![cue](assets/cue-mark-512.png)

The plugin uses the Cue product mark. HumanMeetsAI is the publisher; its corporate logo is not the plugin icon.

Create, edit, and publish animated presentations and print-ready documents on cue from a conversation. The plugin pairs cue's authoring skill with its hosted MCP connector, so your assistant can work on your drafts, check the build, publish a link, revise an existing deck, and inspect feedback available to your account.

## Connect your account

A cue account with the relevant authoring or sharing permissions is required. The connector uses OAuth at https://cue.humanmeetsai.com/mcp. No API key, access token, or password belongs in this plugin's files.

### Grok Bot and Cursor

The Cursor manifest includes the `cue-decks` skill and the hosted `cue` MCP server. After installing the plugin, connect **cue**, sign in with your email code and approve access. Start a new conversation and try the private preview below. Open the preview link while signed in to the same cue account.

If only the server appears, check that the plugin is installed and the skill is enabled. Adding the MCP URL by itself connects the tools without installing the skill.

### Claude

1. In Claude.ai, open [Cue — Beyond Slides](https://claude.ai/plugins/id/6035ac59-63df-4503-9284-fd85d2ebd66f%40anthropic-plugin-directory?via=directory) and choose **Add** if needed. The plugin includes both the skill and the hosted connector.
2. If cue already works, skip setup. Otherwise choose **Connect** for cue, sign in to cue and approve access. Return to Claude. If you cancel, you can resume later.
3. In Cowork, look under Plugins (or Customize → Plugins) on the same account. In Claude Code, check `/mcp` and authenticate if prompted. Sync depends on settings, provider and organization policy. Use [direct setup](https://cue.humanmeetsai.com/connect?agent=claude-code) only if needed.

Already using the [standalone connector](https://claude.ai/directory/cue-decks)? Keep your working connection. Only install a separate skill if you lack the bundled one.

Open the private preview in Claude. Find the draft again on [cue home](https://cue.humanmeetsai.com/home) with the same cue account. Features and limits depend on your cue account.

## Try it

### Which pitch wins?

Compare two openings for one orange suitcase. The [cue starter](https://cue.humanmeetsai.com/templates/which-pitch-wins) includes two cinematic stills and two clips. No image or video tools are needed. Rehearse privately in English or Chinese. Studio sample votes are illustrative. Advance through the breakdown, then try writing an opening of your own. In a live talk the presenter can select a submitted question to show on stage.

> Use cue’s which-pitch-wins template to create my own editable five-slide deck, including the videos and audience interactions. Show me the private preview. Don’t publish or share.

### Make something of your own

> Use cue to turn my notes into a visual five-minute presentation with a clear story, animated explanations and a relevant audience interaction. Show me a private preview. Don’t publish or share. [Paste notes here]

### Try it with an audience

> Use cue to open a talk on [my topic] with a phone vote. Hide results until I press Reveal, then show the real counts and a discussion question. Show me a private rehearsal. Don’t publish or share.

For a live talk, first choose whether to publish and who can join. Open Asks on the voting slide, wait for the phones, select Reveal and discuss. Reopen starts a new round. For your own scenes, supply files or use available media tools.

Describe the audience, language, length, and desired outcome. Review generated content before publishing. Publishing, changing sharing, unpublishing, and deletion affect content in your cue account; ask for the specific action you want.

## What the plugin contains and does

The package contains a Markdown authoring skill with local references for restoration, events and print, a JSON connection declaration, listing metadata, and a cue brand image. It has no hooks, local MCP executable, dependency installation, or bundled runtime. Both manifests use `.mcp.json`. Keep the root `mcp.json` identical for clients that look only at the default path. The remote MCP tools run on cue's service. Tool names and availability can change with the hosted service and your account permissions.

The skill guides your assistant through creating or reading a server-held draft, editing source, submitting it to cue's validation/build service, checking the job, and returning its preview or published link. cue validates and renders the source on its servers. The skill may also guide account-authorized sharing, feedback, reader activity, talk, asset, and document workflows.

The skill uses `<CUE_URL>` for https://cue.humanmeetsai.com. It works with that site's template/library references and documentation. This package uses its bundled instructions; instruction updates arrive through a new plugin package version. It does not replace itself with remotely served behavioral instructions.

For a user-requested image, cue can fetch a public URL that you or your assistant select and store the uploaded asset with the deck. Private files are uploaded only through cue's upload flow. The skill references the public KaTeX supported-command documentation at https://katex.org/docs/support_table for formula syntax. The plugin does not collect browser history or import an address book.

## Data and access

The connector sends tool requests to cue and returns the account-authorized results to your assistant. Depending on the requested workflow, these can contain deck/document source and uploaded assets, titles and revision metadata, sharing recipients, notes and feedback, reader activity, or talk/transcript information. cue stores content and service records to provide the requested functionality. Your assistant provider’s terms and account settings govern how it handles the conversation.

For personal tracked links, invited readers and sign-in or email access, Cue shows a notice before recording a named read receipt. The sender can see when the content was opened, reading progress and time spent, linked to the reader’s account or the intended recipient of the link. Recording starts after six seconds of visible notice or when the reader dismisses it. Forwarded links cannot prove who read the content.

cue's [privacy policy](https://cue.humanmeetsai.com/privacy) describes the service's collection, processors, retention, and deletion. It states that cue does not use user content to train models or sell or rent personal data. Reader records normally expire after 180 days and server error records after 90 days. Other content generally remains until deleted or the account is deleted; minimal abuse records, suppression records, and normal backup/cache lifetimes are exceptions. Published or downloaded copies cannot always be recalled. Use [your account](https://cue.humanmeetsai.com/account) for account deletion and [support](https://cue.humanmeetsai.com/support) for data requests.

## Support and terms

- [Documentation](https://cue.humanmeetsai.com/docs/mcp)
- [Support](https://cue.humanmeetsai.com/support)
- [Privacy](https://cue.humanmeetsai.com/privacy)
- [Terms of service](https://cue.humanmeetsai.com/terms)
- [Acceptable use](https://cue.humanmeetsai.com/acceptable-use)

The service is operated by HUMANMEETSAI PTE. LTD., Singapore (UEN 201901706Z), formerly DEYI MEDICAL CONSULTING PTE. LTD. The legal company name changed on 11 November 2026. The [Cue Plugin License](LICENSE) permits installing and using this integration with Cue and using its included icon to identify Cue within the integration. Other rights are reserved. The hosted service remains subject to its separate terms.
