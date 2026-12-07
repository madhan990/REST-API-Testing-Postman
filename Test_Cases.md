# Manual API Test Cases

| Test Case ID | Test scenario | Steps / Input | Expected result |
|---|---|---|---|
| TC01 | Get an existing post | Send GET `/posts/1` | Status 200; valid JSON with `id=1`, `userId`, `title`, and `body` |
| TC02 | Filter posts by user | Send GET `/posts?userId=1` | Status 200; response is an array; each post has `userId=1` |
| TC03 | Create a post | Send POST `/posts` with title, body, userId | Status 201; response returns submitted values and an id |
| TC04 | Update a post | Send PUT `/posts/1` with updated JSON | Status 200; response returns updated values |
| TC05 | Delete a post | Send DELETE `/posts/1` | Status 200; response is empty or an empty object |
| TC06 | Get a missing post | Send GET `/posts/999999` | Status 404 |

## Execution record
After running each request, fill in:
- Actual status code:
- Test results (Passed/Failed):
- Observed response:
- Defect / remarks:
