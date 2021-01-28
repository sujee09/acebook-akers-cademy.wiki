Sprint objective - Sign_in sign out and connect posts to users

Division of tasks:

Cathal, Chris, Sujee: implement user signin, and signout
AJ, Will: fix heroku bug, remove userid from web urls

Lessons Learned:

* clear the heroku database when updating database (heroku pg:reset DATABASE_URL), then migrate (heroku run rake db:migrate)
* the to_params method can override the url parameters to replace id out of url
* sometimes it is better to override the default restful routes



Over-runs:
* edit userflow for signup flow

*fix our css issues as they are not being picked up by heroku