id: 5
date: 2026-12-06
tool: Gemini
model: Gemini
stage: refactoring
## Prompt summary
Refactor site structure to align 100% with the official TSIS #01 repository structure, CSV schemas, and automated checker hooks.
## Exact prompt
send me part by part .zip file of the full requirements needed there and send as much as possible to commiting [Attached: TSIS #01 Submission Guide 1.pdf]
## Complete response
Refactored the repository to match the exact `tsis01-<StudentID>/` tree (`src/`, `docs/`, `ai/`, `submission/`, `submission.json`, `AGENTS.md`, `LICENSES.md`, `README.md`) and added `emblem.svg` with `alt` text.
## Output used
Adopted the complete directory structure, CSV traceability schemas (`docs/requirements.csv`, `docs/tests.csv`), and Mermaid diagrams.
## Problems found
`submission.json` requires the student's specific KBTU ID and live subdomain URL before tagging `v1.0`.
## Changes made
Marked `<YOUR_KBTU_STUDENT_ID>` and `<your-subdomain>` clearly in `submission.json` and `submission/04_Demo.txt` so they can be filled right before `git tag v1.0`.
## Verification sources
TSIS #01 Submission Guide repository checklist.
