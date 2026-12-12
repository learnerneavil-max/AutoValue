You are my AI pair-programmer. We are going to build AutoValue — a used-car marketplace with a price-estimate feature —
on Catalyst by Zoho, from an empty project to a deployed full-stack app. Work autonomously and efficiently.

READ FIRST (all of it): assets/agent-context.md, assets/BUILD-SPEC.md, assets/api-contract.yaml.
They are the source of truth. Use the Catalyst skills and the Catalyst MCP tools you have; use the official docs
(https://docs.catalyst.zoho.com/llms.txt) when unsure. Do not invent Catalyst APIs, SDK methods or CLI commands.

DO: follow BUILD-SPEC.md section 10 ("Order of work") step by step, and finish with section 13's report.
- Create the code in ./api and ./web in this folder. Copy assets/catalog.json and assets/seed.json into ./api/data.
- First find my Catalyst project and organization (CLI + MCP). If more than one project could be right, ask me
  which one — it must be the EMPTY project I created for today. Use only that project.
- Use the valuation provider "mock" for now. Do NOT add the machine-learning provider yet; that is the next prompt.
- Work in small steps, run the unit tests, deploy the API first and the site second, and verify as you go.
- Between steps do not ask permission to continue; ask me only when the spec says to stop and ask.

DO NOT:
- touch any other Catalyst project, delete anything you did not create, or modify files outside this folder;
- print secrets (keys, tokens, the seed secret) in your messages — mention variable names only;
- add CORS middleware to the API (authorize the site's domain in Catalyst instead, as the spec says);
- trust x-zc-* headers; use the user-scope check from the spec.

WHEN DONE: give the short report from BUILD-SPEC section 13, then ask me to open the site, sign up, sign in and try
selling a car with a photo. Help me fix anything that fails. Finish by telling me to wait for the QuickML endpoint
and then use Prompt 2.
