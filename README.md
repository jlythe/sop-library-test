# SOP library (test sandbox)

This repository is a test sandbox for the CANY SOP review and approval flow. Everything in it is made-up content for testing. Nothing here is a real CANY procedure.

## How it works

- `sops/<DEPT>/` holds approved, current SOPs. Anything in this folder is approved by definition.
- `archive/<DEPT>/` holds older versions once a newer one is approved.
- `index.json` lists every SOP in the library, for quick lookup by AI.
- `.github/CODEOWNERS` names the approver for each department folder, so GitHub requests the right reviewer on every pull request.

New SOPs and revisions arrive as pull requests opened by the author. The department approver approves, requests changes, or closes the pull request. Only approved pull requests are merged into `main`.

## Departments

| Code | Name | Approver |
|---|---|---|
| TEST | Test department | Stephen Lythe (@slythe14) |
