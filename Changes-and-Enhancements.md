### With an extra day
* I would refactor the code so that I don't have to use session storage for userId and clock in/out status
   * Session storage does not update as fast as state which caused bugs in the clock in/ out button wording and the log out functionality
* Add validations to the data being passed into the database
* Change the state of the activity logs when edit is called
* Add unit tests
* Encrypt passwords

### With an extra month
* "Prettify" it with CSS
* Load test the application
* Get code coverage up to at least 85%
* Add the ability of users to add accounts
* Add more graceful error handling
* Implement TDD for all new enhancements

### Learnings
* As I've been focused primarily on back end for the past few years, learning React and doing a project in it with 48 hours was not the best of ideas
* Heroku handles SSL differently which sometimes results in cert issues. SSL validation has to be turned off at least in the free tier, or upgrade to paid tier and provide your own cert

* 

