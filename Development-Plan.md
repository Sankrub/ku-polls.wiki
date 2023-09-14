## Timeline
| Iteration | Features |
|-----------|----------|
| 1         | - A homepage that have questions. |
|           | - Each question is the link to the vote answer. |
|           | - Visitor can select the the question link and then choose the answer. |
|           | - Visitor can vote after making sure of that answer. |
|           | - Visitor can see the total result after voted. |
|           | - Only administrato can be create, delete or edit the question and the answer. |
|2          | - Poll have end date. No voting is allowed after end date.|
|           | - Question has methods for is_published and can_vote with unit tests. |
|           | - Redirect to the index page if visitor go to base url page. |
|           | - User can goes to voting result page directly of each question. |
|           | - User can only vote only one in each question. |
|           | - Configuration data are externalized. |
|           | - Github automatically run unit test. |
|3          | - Implement user authentication, including registration and login features.|
|           | - User must authenticate (login) in order to vote. |
|           | - Allow users to change their votes during the voting period, with the new vote replacing the old one. |
|           | - Unauthenticated users cannot vote, and poll detail page has a link to login page.. |
|           | - Each user has only one vote per poll question. |
|           | - A user can change his previous vote while a poll is open.. |
|           | - Provide instructions for installing and running application. |
|           | - Provide sample data for polls, and instructions how to import it. |

## Software Process
* Iterative and Incremental Development with 1 week iterations
* Iteration plan with goal, milestones, and tasks updated before start of each iteration
* Project board and Issue Tracker are kept up-to-date and show actual status
* Github Flow to manage development using branches
* Unit testing and code review of all code
* Retrospective at the end of each week. A summary of findings is added to each Iteration Plan.


## Tech and Tool
* python - programming language for server-side web application.
* Django web framework used for the application.
* Python extensions as needed, such as python-decouple to externalize configuration.
* Github Wiki for project documents.
* Github Project for backlog, tasks, and work management.
* Pydev IDE (Eclipse) for coding.



