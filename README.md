# feedback

Public place to report bugs and ideas for my small apps:

- Quiz: https://kviz.martinmatousek.dev
- Czech tax calculator (kpp)

Use **New issue** and fill in the form. The apps' "Report an issue" button opens it with the app, page and browser prefilled.

## Autofix

Every new issue gets a proposed fix as a pull request in the repo of the app named in its **App** field, assigned to the owner. It only opens the PR: merging and deploying stay with the owner. An issue without a usable App value gets a comment instead, and the `autofix` label (owner only) runs it again for an existing issue.

Claude edits files only, with no shell and without the push token. A second job applies its patch and opens the PR, and refuses patches that touch workflows, lockfiles, config or headers. The app's own CI then runs the typecheck and tests on the PR.

Repository secrets: `AUTOFIX_TOKEN` (writes to the app repos, reads the private `mm-ui` repo) and `CLAUDE_CODE_OAUTH_TOKEN`.
