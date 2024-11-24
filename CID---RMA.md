![image](https://github.com/user-attachments/assets/eaf4ae33-304d-466e-9289-291358dfe287)
## Interactions:
| **Interaction ID** | **From**          | **To**                     | **Description**                                                                 |
|---------------------|-------------------|----------------------------|---------------------------------------------------------------------------------|
| **1**              | Browser           | API                        | Makes HTTP requests (GET/POST/DELETE/PUT) to access or modify resources in the backend. |
| **2**              | API               | Business Logic Services    | API forwards requests to the business logic layer for processing and validation. |
| **3**              | Business Logic Services | Data Access Layer      | Business logic sends queries or commands to interact with the database.          |
| **4**              | Data Access Layer | PostgreSQL DB              | Executes SQL queries (e.g., SELECT, INSERT, UPDATE) to read/write data.          |
| **5**              | PostgreSQL DB     | Data Access Layer          | Returns results of database operations back to the data access layer.            |
| **6**              | Data Access Layer | Business Logic Services    | Provides processed data or results from the database to the business logic layer. |
| **7**              | Business Logic Services | API                    | Sends response or processed data back to the API layer for delivery to the client. |
| **8**              | API               | Browser                   | Sends HTTP responses (JSON, XML, HTML) back to the browser for user interaction. |
| **9**              | API               | Mailtrap SMTP              | Sends requests to the SMTP service to deliver transactional or notification emails. |
| **10**             | Mailtrap SMTP     | User email inbox           | Delivers emails (e.g., account verification, password reset) to the user’s email inbox. |

## Possible failures and responses to them:
| **Interaction ID** | **Possible Failure**                 | **Description**                                                                                     | **Response/Triggered Action**                                                           |
|---------------------|--------------------------------------|-----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| **1**              | Invalid HTTP request                | Browser sends malformed or unauthorized requests to the API.                                       | Return HTTP 400/401/403 response; log the issue; notify the user of request error.      |
|                     | Network connectivity issue          | User's device cannot reach the API due to network failure.                                         | Show "Network Error" on the browser; log timeout events; retry after delay.             |
| **2**              | API routing failure                 | API fails to forward the request to the correct business logic service.                           | Return HTTP 500 response; log detailed error for debugging.                             |
|                     | API authentication/authorization failure | Invalid or missing tokens during request validation.                                              | Return HTTP 401/403; notify the user of authentication/authorization failure.           |
| **3**              | Missing or incorrect query parameters | Business logic receives invalid or incomplete data from the API.                                   | Log invalid requests; return HTTP 400 response with validation error details.           |
|                     | Business logic processing error     | Bug or failure in processing logic, such as null pointer exceptions.                              | Return HTTP 500; log the error; trigger an alert to the development team.               |
| **4**              | Database connection timeout         | Data Access Layer cannot establish a connection to PostgreSQL DB.                                 | Log timeout error; trigger error response to API; retry with exponential backoff.       |
|                     | Query execution failure             | Invalid SQL query or resource deadlock during query execution.                                    | Log query error; return HTTP 500 to API with "Internal Server Error" message.           |
| **5**              | Database schema mismatch            | Query attempts to access nonexistent or mismatched schema/table.                                  | Log schema mismatch error; notify database administrator.                               |
|                     | Insufficient database resources     | Database runs out of memory or connections due to high traffic.                                   | Trigger a scaling event; log resource exhaustion; return HTTP 503 to clients.           |
| **6**              | Data serialization/deserialization failure | Errors in converting database results into usable objects.                                        | Log serialization error; return HTTP 500 to API; fix data formatting issue.             |
|                     | Inconsistent data integrity         | Data Access Layer returns corrupted or incomplete data to Business Logic Services.                | Validate data integrity; log issue; trigger alert to review database consistency.        |
| **7**              | API response timeout                | Business Logic Services fail to provide a timely response to the API.                             | Return HTTP 504 to browser; log timeout event; investigate performance bottlenecks.      |
|                     | Unhandled exception in business logic | Business Logic Services encounter unexpected runtime errors.                                       | Return HTTP 500 to API; log stack trace; notify development team for debugging.         |
| **8**              | Browser API communication timeout   | Slow server response causes the browser to time out.                                              | Show "Request Timed Out" message; retry the request; log performance issue.             |
|                     | Invalid API response format         | API returns data in an unexpected or unreadable format.                                            | Show "Error Processing Response" in browser; log response validation error.             |
| **9**              | SMTP service unavailability         | Mailtrap SMTP service is down or unreachable.                                                     | Queue email for retry; log outage and notify infrastructure team of SMTP issue.         |
|                     | Email formatting failure            | API sends malformed email content or headers to SMTP.                                              | Log formatting error; retry with corrected email structure; notify developers.          |
| **10**             | Email delivery failure              | User email inbox rejects or blocks the email (e.g., invalid address, spam filter).                | Log delivery failure; retry delivery; notify user to update email address if needed.    |
|                     | Slow SMTP processing                | Email gets delayed due to high SMTP service load.                                                  | Log delayed delivery; monitor SMTP performance; escalate if delay persists.             |
