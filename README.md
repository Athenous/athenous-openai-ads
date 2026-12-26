# Athenous for ChatGPT Ads

Ads in ChatGPT: account review, context hints and ad cards. Paste your exports and get a short answer first, then the evidence behind it. No account is needed.

Athenous is independent of OpenAI. OpenAI does not make, sponsor or endorse this plugin.

## What you can ask

- "Review my ChatGPT ads."
- "Write context hints for this ad group."
- "Write five ChatGPT ad cards."

## Skills

| Skill | What you get |
| --- | --- |
| `openai-ads-account-review` | What can be concluded so far, and three next steps |
| `openai-ads-context-hints` | One theme per ad group, with hints |
| `openai-ads-ad-cards` | Titles and texts that help a person decide |

## What you need

OpenAI Ads Manager exports (CSV or pasted tables). Each skill lists the columns it uses. Remove names, emails and phone numbers of people before you paste a file.

The skills read and write text. They do not change your ads, budgets or website.

## Install

In Claude, open Plugins and search for "Athenous". In Claude Code:

```
/plugin marketplace add Athenous/athenous-openai-ads
/plugin install athenous-openai-ads@athenous-openai-ads
```

## Connect Athenous (optional)

The plugin includes the hosted Athenous connector at `https://mcp.athenous.io/mcp`. It stays off until you sign in and choose one workspace. There is no API key to paste.

- **Reads:** with it, a skill can read the campaigns and results already synced to your workspace instead of an export. This needs an API, Pro, Agency or Enterprise plan.
- **Does not read:** context hint matches, conversation content, modeled conversions. For these you still need an export.
- **Other tools:** all Athenous plugins share one connector, so it has more tools than this plugin uses. After you approve a preview, some can save drafts, notes and research. On API, Agency and Enterprise plans, one can publish a Meta campaign, which can start ad spend, only after a person approves that exact campaign in Athenous. No skill in this plugin saves or publishes anything.

Without a connection, the plugin sends nothing to Athenous. It has no scripts and no tracking.

## Links

- [Athenous](https://athenous.io/skills/?utm_source=github&utm_medium=repository&utm_campaign=athenous-openai-ads)
- [Connector documentation](https://developers.athenous.io/mcp)
- [Privacy policy](https://athenous.io/privacy-policy/)
- [Support](https://athenous.io/contact/)

## License

The text of this plugin is licensed under [CC BY 4.0](LICENSE). You may use and adapt it, also for paid work, if you credit Athenous. The license does not cover the Athenous name and icon. Other product names belong to their owners.
