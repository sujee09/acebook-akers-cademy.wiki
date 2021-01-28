Sprint objective - Sign_in sign out and connect posts to users

Division of tasks:

Cathal, Chris, Sujee: implement user signin, and signout
AJ, Will: fix heroku bug, remove userid from web urls

Lessons Learned:

* clear the heroku database when updating database (heroku pg:reset DATABASE_URL), then migrate (heroku run rake db:migrate)

Over-runs:
