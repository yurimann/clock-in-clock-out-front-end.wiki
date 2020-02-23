# Back end design
I used the MVC pattern for the nodeJS back end. The structure is as follows:
* Routes - Contains the API endpoints
* Controllers - Contains the business logic, which in this case was the password matching for users
* Gateways - Contains all the interactions with the Postgres database

# Database Schema
I decided to go with a 1 to many relationship for the database.
### Users
    user_id bigint primary key,
    first_name text,
    last_name text,
    email text,
    password text

### Clocking 
    clocking_id bigint  primary key,
    user_id bigint foreign key,
    clock_in text,
    clock_out text

I think that this structure is easily maintainable. If the data in clocking gets too large, archiving can be done.

