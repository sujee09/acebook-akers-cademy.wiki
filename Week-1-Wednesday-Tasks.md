Sprint objective - Have a CI/CD app for client to sign up/in to.

Division of tasks:

* Cathal, AJ: Combining posts and users
* Sujee, Will, Chris: Refining user sign up

Lessons Learned:

* Got encryption working with the bcrypt gem: understand the use of has_secure_password, and the need for password_digest attribute in database. Key learning: easier to do this from the outset, rather than re-implementing.
* Learning about the rails/rspec/capybara test environment (e.g. feature vs controller vs system vs model) and the difference in form_for and form_with for rendering html user forms, and the necessity to check the resulting html in the console to support capybara tests (picking up names correctly).
* Implement the columns in the database upfront, rather than changing. ActiveRecord documentation is helpful.

Things to improve:

* Feature test coverage, and testing generally in rails.

Over-runs:

* Feel like we're still on track for this sprint. Tomorrow we need to update tests for redirects, and merge two pull requests before movning onto sign_in/sign_out, and removing ids from urls (to_prarms).

* Merging 


