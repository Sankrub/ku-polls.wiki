# Goal
Add the end date, which represents ending date of each question, and provide additional functionality for both the publish date and end date. Crearte new features and redesign template of each page. Additionally, create a unit test for test the functions. 
# Milestone
1. Plan to done this iteration2 before due date.
2. Application add end date for voting.
3. Administrators can set the ending date of voting.
4. Configuration data are externalized.
5. Complete iteration2
# Features
1. Only administator can set the end date of each question (can be null so it will allow voting anytime).
2. Catch any question that have wrong published date or end date of voting (The question won't release until the date).
3. Redirect to the index page if visitor go to base url page.
4. Redirect to the index page and show error message if visotor goes to detail page when voting is not allowed.
5. User can goes to voting result page directly of each question.
6. User can go back to list of polls(index page) from detail page.
7. User can only vote only one in each question.
8. Configuration data are externalized.
9. Github automatically run unit test.
