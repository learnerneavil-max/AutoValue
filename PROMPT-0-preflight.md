You are helping me get ready for a hands-on workshop where I will build an app on Catalyst by Zoho.
Do NOT build anything now. Run a read-only readiness check and report PASS or FAIL for each item,
with the exact fix for anything that fails. Do not create, change or delete anything.

1. Folder: the files assets/BUILD-SPEC.md, assets/agent-context.md, assets/api-contract.yaml,
   assets/catalog.json and assets/seed.json exist in the current folder.
2. Node.js: run `node --version` — it must be 22 or newer.
3. Catalyst CLI: run `catalyst --version`, then `catalyst whoami` to check I am logged in (report only whether I am).
   Do NOT run a bare `catalyst project:list`: outside a project folder it waits for me to pick an organization and will hang.
   If you need the CLI project list, add `--org <organization id>` (you get the id in item 5) and show only names and ids.
4. Catalyst skills: tell me which Catalyst skills you can see (names starting with "catalyst"). Expect several
   (for example slate, appsail, datastore, stratus, authentication, quickml).
5. Catalyst MCP: call one harmless read-only Catalyst MCP tool (for example list organizations, then list projects).
   Tell me the organization id, the data center if you can tell, and the project names you can see.
6. Project: is there an EMPTY Catalyst project I created for today (named something like "autovalue")?
   If there are several candidates, list them and ask me which one to use. Check that it has no Data Store tables,
   no AppSail services and no Slate apps yet (read-only listing).
7. Network: confirm you can reach https://docs.catalyst.zoho.com/llms.txt.

Finish with a table: item, PASS/FAIL, and one line of what I should do about each FAIL.
