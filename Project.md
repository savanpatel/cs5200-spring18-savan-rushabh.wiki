# CS5200 - Project Description

### Team Info
Savan Patel (patel.sav@husky.neu.edu) 

Rushabh Shah (shah.rushabh@husky.neu.edu)

### Problem Statement
BookMyTix is an online movie-shows and ticket management system which serves as a one-stop shop to the customers for buying and looking for the movie shows.

Presently, we are unaware of a common place to look for tickets for different movies and looking for show times at various websites is not convenient.

### Proposed Solution:
An online management system which provides the customer with all the movies and theatres which are currently being shown in the theatres with the prices at one place and also a feature to remind the customers with email.

BookMyTix is an online movie-shows and ticket management system. Customers can create their profile with basic information e.g first name, last name, address, payment, contact, email etc. 
Upon creating a new profile, the admin must approve the user through admin portal.


A customer or user (used interchangeably) can view shows/movies with timings, rates, and locations of the theatre. Upon selection of the show, the user can select the number of tickets for that show. The user is then redirected to a payment gateway to complete the billing information. Upon successful payment, the user receives an email with the movie confirmation with the details using the MailGun API. Customers also have the ability to review the theatres they have been to. Customers can follow a theatre to get real-time updates about new shows being posted by the theatre.


An admin receives a registration request from either movie theatre or customers. Admin is a person who works for BookMyTix. Admin has privileges to suspend, delete, approve (in this case customer entry in the table gets updated with status = active). Admin has privileges to view the total booking for a theatre. Admin can this as an email report to movie theatres. 

Like customers, theatres also create their profiles with basic information like theatre name, location, contact, email. A theatre can have multiple screens. A screen can have attributes like the number of seats, screen type. A show is an entity which has information like theatre name, screen number and time.


### Domain Objects
* Customer: User can create a profile and can book/cancel movie shows.
* Theatre: A business entity that manages the shows and uploads it to the online portal.
* Reviews
* Movies
* Payment

### Goals Users can Accomplish
User
* Search for shows
* Book shows
* Cancel shows
* Email confirmation of the ticket as many times.


Theatre
* Create a movie show
* Cancel a movie show
* View theatre/booking statistics


BookMyTix Employee
* Approve user, theatre profile upon registration request
* Suspend, delete user/theatre profiles.
* View booking stats and send a report as an email.

### Two Relations with other users
* Customers can follow a theatre to get real-time updates about new shows being posted by the theatre.
* Customers also have the ability to review the theatres they have been to.
* Theatre can send employees email notification in case of show timing update or cancellation.
* Theatre can contact BookMyTix admin for customer support through an email.

### Two relations with domain objects
* A customer can book/view/cancel movie show.
* A Customer can rate a movie theatre
* A Customer pays for a movie show (Payment)
* Theatre creates/cancels/updates a Movie Show
* Theatre views BookingDetails for a Screen.

### Relationship with other domain objects
* Customer  can follow a theatre
* Customer can watch many movies
* Theatre has many reviews
* Theatre has movies.
* Movies screen for multiple customers
* Movies can be shown in multiple theatres.






### API Usage
MailGun (https://www.mailgun.com/) is an email sending service that provides API to send 10K emails per month. In BookMyTix system proposed above, an email is sent when
* Show is booked by customer
* Show is updated/ canceled by the theatre.
* Manual reminder is sent by the theatre.
* Customer wants to book info to another email.
* Admin approves a profile.
* Admin suspends/deletes a profile.
* Admin sends a report to Theatre.

Additionally, users (customer, admin, and theatre) take advantage of MailGun API to track their corresponding email status. BookMyTix internally maintains a log in the form of a table of sent email with info like from, to, time, text sent.
