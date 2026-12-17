# feedback

Public place to report bugs and ideas for my small apps:

- Quiz: https://kviz.martinmatousek.dev
- Czech tax calculator (kpp)

Use **New issue** and fill in the form. The apps' "Report an issue" button opens it with the app, page and browser prefilled.

## Autofix

Adding the `autofix` label to an issue (owner only) asks Claude for a fix. It reads the **App** field, works in that app's repo and opens a pull request there, assigned to the owner. Issues without a usable App value get a comment instead.

Needs these repository secrets: `AUTOFIX_TOKEN` (a token that can write to the app repos and read the private `mm-ui` repo) and either `CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY`.
