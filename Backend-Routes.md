# API Endpoints

### users
* GET api/users
  * returns all users
* GET api/users/id/events
  * returns all events a user is attending
* POST api/users
  * sign-up for an account

### session
* PUT api/session
  * logs into an account
* GET api/session
  * automatically logs in a user if there is an available token
* DELETE api/session
  * logs out of session

### events
* POST api/events
  * creates a new event
* PUT api/events/id
  * edits an existing event
* GET api/events/id
  * returns an existing event
* DELETE api/session
  * deletes an existing event

### csrf
* GET api/csrf
  * returns whether or not a token matches the csrf