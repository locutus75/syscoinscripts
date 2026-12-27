# syscoinscripts

General way of working: follow the owner's project guideline (in Dutch, in a private repository, so the link only opens for the owner)
https://github.com/locutus75/AI-Projects-Manager/blob/main/PROJECTRICHTLIJN.md
(branches, pull requests, user interface, going live, secrets). Anything in this file takes precedence over it.

Hard rules, even if the guideline cannot be opened:
- Never push directly to master; always use a branch and a pull request.
- Do not merge or deploy anything without explicit approval from locutus75.
- Never commit secrets; only .env.example with empty values.

## Project
- Purpose: shell scripts to install, update and maintain Syscoin nodes on Linux servers.

## Testing
- There are no tests or CI. Run `bash -n <script>` on every script you change, and say in the pull request what was not tested.
- Never run these scripts in a work environment: they install software and change the system.

## Going live
- Users may download scripts straight from master, so **a merge to master is live at once**. Approval to merge is also approval to release.
- Rollback: revert the merge through a pull request.
