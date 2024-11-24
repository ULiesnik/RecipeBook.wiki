# Functional metrics
| **Metric**               | **Description**                                                | **Measurement Unit**         | **Connection to Functional Requirements**                                                                 |
|---------------------------|----------------------------------------------------------------|-------------------------------|-----------------------------------------------------------------------------------------------------------|
| **User Signups**          | Number of new users registered over time.                     | Count                        | Monitors the user onboarding functionality. Helps identify if signup processes are user-friendly.         |
| **Active Users**          | Number of users actively engaging with the platform daily/weekly/monthly. | Count                        | Tracks user retention and engagement. Ensures the application is effectively attracting and keeping users. |
| **Recipe Uploads**        | Number of recipes created and uploaded by users.              | Count                        | Measures the utilization of the recipe creation functionality. Helps assess the feature’s relevance.      |
| **Likes per Recipe**      | Average number of likes received per recipe.                  | Count                        | Evaluates user interaction and engagement with uploaded recipes.                                          |
| **Comments per Recipe**   | Average number of comments left per recipe.                   | Count                        | Measures community engagement and use of the comment functionality.                                       |
| **Recipe Popularity**     | Number of views per recipe.                                   | Count                        | Tracks content popularity. Helps identify trending recipes for potential recommendations.                 |
| **Average Time Spent**    | Average time users spend on a recipe page.                    | Seconds                      | Measures user engagement with recipe content. Validates the interest in detailed recipe instructions.      |
| **Failed Logins**         | Number of failed login attempts.                              | Count                        | Monitors the login system's robustness and detects potential brute force attacks.                         |
| **Email Open Rate**       | Percentage of users opening emails sent from the app.         | Percentage (%)               | Evaluates the effectiveness of email communication and engagement through Mailtrap.                       |
| **Search Queries**        | Number of searches performed and success rate of queries returning results. | Count / Percentage (%)       | Assesses the efficiency of the search functionality and its relevance to user needs.                      |
| **Server Response Time**  | Average response time of the application to user requests.    | Milliseconds (ms)            | Monitors system performance and compliance with performance requirements.                                 |
| **Error Rate**            | Percentage of failed operations (e.g., failed uploads, API errors). | Percentage (%)               | Identifies potential issues in core functionalities and backend reliability.                              |
| **Image Upload Success**  | Number of successful vs. failed image uploads.                | Count / Percentage (%)       | Tracks performance of image upload and validation processes.                                              |
| **Recipe Categories Usage** | Number of recipes per category.                             | Count                        | Helps understand user preferences and guides feature enhancements like tailored recommendations.          |
| **User Retention Rate**   | Percentage of users returning to the app after a set time (e.g., 7 or 30 days). | Percentage (%)               | Monitors long-term user engagement and satisfaction with the platform.                                    |
| **Abandoned Sessions**    | Number of users who abandon the app after starting certain actions (e.g., incomplete signups). | Count                        | Indicates usability issues or pain points in user workflows.                                              |

# Funnels
There are a few funnels which may be created to visualize how users interact with different features and track their progression through a series of steps. For example:

### Onboarding Funnel
* Reveals if the signup process or initial experience is discouraging users.
* **Metrics used:** Search queries, User signups, Active users, Recipe uploads.

### Content Engagement Funnel
* Identifies how effectively recipes drive user engagement and participation.
* **Metrics used:** Recipe popularity, Average time spent, Likes per recipe, Comments per recipe

