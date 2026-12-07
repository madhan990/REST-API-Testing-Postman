# Beginner REST API Testing Project (Postman)

## Project goal
Test a sample REST API using Postman. The collection covers GET, POST, PUT, DELETE, response checks, response-time checks, and one negative test.

## Tools
- Postman
- JSONPlaceholder sample API: https://jsonplaceholder.typicode.com
- JSON

## Files
- `Beginner_REST_API_Testing.postman_collection.json` — import this collection into Postman.
- `JSONPlaceholder.postman_environment.json` — optional environment with the `baseUrl` variable.
- `Test_Cases.md` — manual test case list and expected results.

## Setup
1. Install/open Postman.
2. Select **Import** and import the collection JSON.
3. (Optional) Import the environment JSON and select **JSONPlaceholder - Local** from the environment selector.
4. Open the collection and run each request.
5. Open the **Test Results** tab for each request. You can also run the whole collection with **Run**.

## Test coverage

| ID | Scenario | Method | Endpoint | Expected result |
|---|---|---|---|---|
| TC01 | Fetch an existing post | GET | `/posts/1` | 200; JSON has id, userId, title, body |
| TC02 | Filter posts by user | GET | `/posts?userId=1` | 200; array; every item has userId 1 |
| TC03 | Create a post | POST | `/posts` | 201; response contains submitted values and an id |
| TC04 | Update a post | PUT | `/posts/1` | 200; response contains updated values |
| TC05 | Delete a post | DELETE | `/posts/1` | 200; empty/object response |
| TC06 | Request a missing post | GET | `/posts/999999` | 404 |

## Important note about this sample API
JSONPlaceholder is a fake/demo API. POST, PUT, and DELETE simulate write operations; changes are not permanently saved. This is expected behaviour for this practice service, not a Postman defect.

## What to learn from this project
- HTTP methods: GET (read), POST (create), PUT (update), DELETE (delete)
- Status codes: 200, 201, 404
- Request headers and JSON request bodies
- Response validation using Postman's `pm.test` and `pm.expect`
- Basic negative testing and response-time validation

## Resume description (use only after you run and understand the collection)
**REST API Testing Using Postman**
- Created and executed Postman test cases for GET, POST, PUT, and DELETE endpoints using a sample REST API.
- Validated HTTP status codes, JSON response fields, response headers, and response time using Postman test scripts.
- Performed positive and negative API testing and documented expected results.

Do not claim the project as completed until you have imported and executed it yourself.
