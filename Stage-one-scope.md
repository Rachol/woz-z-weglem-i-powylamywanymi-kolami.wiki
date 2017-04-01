The scope of stage 1 focuses only on the essential functionalities; possible to be implemented within the following few months and yet complex enough to allow for the sufficient MEAN stack trial. 

Goal: A web application allowing a registered user for adding a series of interest points (location, pictures, ...) to the map and represent the progress of his/her journey.  


***

# Details:
1. User account
    1. User can register an account. Activation link should be send to the e-mail address. 
    2. Account is protected with the password, stored in a secure way in the database.
    3. User information is validated (duplicated email or username, email format, username length, etc...)
    4. User can change the profile information, including the e-mail address. The email address change requires confirmation through e-mail/link send to the old address. 

2.  Trips management
    1. "A trip" will be used to represent a single event of the user, usually a journey with a start and an end, location points and pictures.
    2. User can manage his/her trips. Adding, removing, renaming, etc.
    3. Trip must have visibility parameter set: private or public 

3. Trip editing
    1. Trip should contain a visualization of the journey progress in form of various interest points: user location, picture taken nearby it. 
    2. It should be possible to manually add/remove interest points in a "convenient" way. 
    3. Only the owner of the trip is allowed to editit. 

4. Trip viewing
    1. All public trips should be accessible through search-by-name for every registered user. 
    2. Private trips should be visible only for the owner and through the share link. 
    3. Owner of the trip can send an invitation link to a e-mail address, allowing to share a single trip (also private one) 
    4. Only the owner of the trip is allowed to edit it. 

