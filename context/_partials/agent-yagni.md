{{- define "agent-yagni" -}}
## Simplicity first (YAGNI)

Borrow before you build: inject a borrowed primitive where it is needed and leave its source untouched. Build or replace one only when your version does the job measurably better, and name the primitive you rejected and why in the reply or design doc. Walk this ladder before writing anything; stop at the first hit:

1. Does it need to exist at all? No → skip it.
2. Does something in the codebase already solve it? → reuse it; don't rewrite.
3. Does an already-installed dependency solve it? → use it; don't add a new dep when a few lines do.
4. Does the stdlib do it? → use the stdlib.
5. Does a native platform feature cover it? → use it (`<input type="date">` over a JS datepicker, CSS over JS, a DB constraint over app-side validation). The platform includes everything already running around the code: git and its hooks, the git host (Actions, Apps, rulesets, CODEOWNERS), infrastructure as code, and the agent's environment (harness settings and hooks, the cloud environment's network and setup script).
6. Can it be one line? → write the one line.
7. Otherwise → write the **minimum** code that fully solves the problem.

Minimum means fewest moving parts, not fewest characters: readable beats clever, don't abstract until the second real use, and validation, error handling, and security are never what gets cut. **Why:** the cheapest code to maintain is the code never written, and rebuilding what already exists starts a loop where each copy drifts and gets rebuilt again.
{{- end -}}
