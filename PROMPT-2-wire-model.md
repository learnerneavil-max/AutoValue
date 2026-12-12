My QuickML price-prediction endpoint is published. Wire it into AutoValue as the real valuation provider.

1. FIND THE ENDPOINT. Using the Catalyst MCP, in my AutoValue project, list my QuickML endpoints, open the
   published endpoint for my "Car Price" model, and read its endpoint key and its sample request. If you cannot get
   them through the MCP, tell me and I will paste the endpoint key. The key is a SECRET: never print it, log it,
   commit it, or put it in the website; refer to it only as QUICKML_ENDPOINT_KEY.
2. CHECK THE INPUTS. The model takes exactly these 17 text/number inputs (the price is what it predicts):
   new&used, Exterior color, Interior color, Drivetrain, Fuel type, Transmission, Engine, Mileage, Entertainment,
   Safety, Seating, Accidents or damage, 1-owner vehicle, Personal use only, brand, Year, Model.
   Compare with the sample request from the endpoint; if they differ, the endpoint's sample wins and you tell me.
3. ADD THE PROVIDER (api/src/valuation/ — one new file plus one line in the provider switch; keep the mock):
   - Use @zcatalyst/quickml: `new QuickML(app).runInference(process.env.QUICKML_ENDPOINT_KEY, record)` with the
     admin-scope `app` from zcAuth.init(req, { scope: 'admin' }). The response looks like
     { "result": [13178.62], "status": "success" } — use Number(result[0]).
   - Build `record` as an object of STRINGS with exactly the 17 keys above:
     Drivetrain, Fuel type, Transmission, Engine, Entertainment, Safety, Seating = the catalog's typical values for the
     model, EXACTLY as stored (padding spaces included — never trim them); "new&used" = "Used";
     "Exterior color" and "Interior color" = "Not mentioned"; Mileage = the seller's mileage as a string;
     Year = the year as a string; brand = the RAW brand key from the catalog; Model = the model name;
     "Accidents or damage": none → "None Reported", reported → "At Least 1 Accident Or Damage Reported", unknown → "Not mentioned";
     "1-owner vehicle" and "Personal use only": yes → "Yes", no → "No", unknown → "Not mentioned".
   - Range stays estimate × 0.85 … × 1.15. If QuickML fails: POST /api/valuations → 502 with a friendly message and the
     listing can still be published without an estimate. Never log or return the key.
   - Add a unit test: the record has exactly the 17 keys and every value is a string.
4. CONFIGURE AND DEPLOY. Set in the API's environment: VALUATION_PROVIDER=quickml and QUICKML_ENDPOINT_KEY=<the key>.
   Preferred: add them to `env_variables` in api/app-config.json (and make sure that file is in .gitignore), then
   `catalyst deploy --only appsail:autovalue-api`. If you are not allowed to write the key to a file, tell me to set the two
   variables in the Catalyst console (AppSail → autovalue-api → environment variables) and wait for me.
5. VERIFY. GET /api/health must say "provider":"quickml". Send one real record through the MCP "predict" tool (or the
   endpoint's Model Tester) and show me that your provider's number for the same record matches. Then RE-SEED the
   marketplace so the demo listings are valued by my model: POST /api/admin/seed?reset=1&offset=0&limit=40 with the
   x-seed-secret header, repeating with the returned `next` until it is null. Check that the listings now report
   valuationProvider "quickml".
6. REPORT briefly: what changed, what you verified, anything not done. Then ask me to sell a car in the site and compare the
   estimate with what I expect.
