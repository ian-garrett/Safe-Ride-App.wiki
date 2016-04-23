I was a little slow getting on the documentation wagon, but it is as follows:

Week 1: Not a whole lot

Week 2: Planned project with group, chose language stack, got Mongo running on IX for backend.

Week 3: Created basic flask app that sends entries in a DB back in forth between two sections; the entry submitter and the entry viewer. These will be separated into two different pages, where the rider page will be found at the standard URL and the dispatcher page will be reached via a token + login credentials.

-04/16 After some work today I have what is close to a minimum viable product. I have rides showing up as I      want them to in the dispatcher view. I have everything pretty well styled. What I want to add in the next several days is live calendar, separate two pages, distance checking, address completion, and session objects to help reduce crudeness of current refresh-to-update scheme.

Week4: Thus far (4/20) I have separated the pages, allowed for a delete scheme that does not need to reload the page to update. I have also implemented the strike system and student account creation. I plan on implementing a method for live-updating the dispatcher page with new requests, rather than having to refresh the page.

-04/22: The final push is upon us. I need to add error-handling, secure login screen, switch login from hardcoded to fetched from mongoDB. Also want to separate rides by assignment status and provide the user with some basic information like number of each type of rides and number of completed rides vs. no shows. That should just about do it.