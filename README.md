[![REST API Automation Tests](https://github.com/saurabh-pandey7/postman-api-testing-collection/actions/workflows/api-tests.yml/badge.svg)](https://github.com/saurabh-pandey7/postman-api-testing-collection/actions/workflows/api-tests.yml)
# JSONPlaceholder REST API QA
Portfolio prepared for Saurabh Pandey. Public demo: https://jsonplaceholder.typicode.com/.
## Run
1. Import the collection JSON and environment JSON into Postman.
2. Select JSONPlaceholder Public Demo. Confirm baseUrl is the public demo URL.
3. Open Collection Runner, run the 10 requests, inspect assertions and export actual run results.
4. Optional: with Newman installed, run:
```bash
newman run JSONPlaceholder.postman_collection.json -e JSONPlaceholder.postman_environment.json -r cli,json --reporter-json-export run-results.json
```
No credentials required. POST, PUT, PATCH and DELETE are simulated and do not persist.
## Evidence
Four read-only GET checks were executed independently using Python HTTP requests and JSON assertions; see API_HTTP_Execution_Evidence.json. The Postman collection itself has not been executed. Remaining requests are authored, not run.
