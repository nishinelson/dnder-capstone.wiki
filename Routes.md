# Front end Routes


## /
* GET /
  * splash page for users to login or sign up. Users must be logged in to access app.

## /Profile
* GET /Profile
  * once a user logs in or signs up they'll be redirected to their profile page.
  * logged in users will see their info, their player and/or dm cards, and their party chats.

## /Profile/:id
* GET /Profile/:id
  * if user clicks on another user's card/name they'll be directed to that user's profile page.

## /PC
*GET /PC
  * returns a PC form for the user to add to their profile.

## /PC/:id/edit
*GET /PC/:id/edit
  * allows users to edit their PC cards

## /DM
*GET /DM
  * returns a DM form for the user to add to their profile.
POST /DM 
  * updates the DM table with the user's DM info.

## /DM/:id/edit
* GET /DM/:id/edit
  * allows users to edit their DM cards.


## /SEARCH
* GET /Search
  * returns a stack of PC or DM cards for the user to swipe through.

## /Chat
* GET /Chat
  * returns a chat page that the user is a part of.

***

# Back end Routes


## /Profile
* GET /Profile
  * gets user info, PC or DM cards, and party chats.
* POST /Profile
  * allows user to edit their info.

## /PC
*POST /PC
  * updates the PC table with the user's PC info.

## /PC/:id
* GET /PC/:id
  * returns a users PC card info
* DELETE /PC/:id
  * deletes a user's owned PC card

## /PC/:id/edit
* POST /PC/:id/edit
  * updates a user's PC card

## /DM
*POST /DM
  * updates the PC table with the user's PC info.

## /DM/:id
* GET /DM/:id
  * returns a users DM card info
* DELETE /DM/:id
  * deletes a user's owned DM card

## /DM/:id/edit
* POST /DM/:id/edit
  * updates a user's DM card

## /Search/:location
* GET /Search/:location
  * return all user's PC or DM cards based on location

## /Search/:remote
* GET /Search/:remote
  * return all users PC or DM cards with remote type.

## /Swipe/:userId/:otherId/:direction
* POST /Swipe/:userId/:otherId/:direction
  * depending on the direction a user will add the selected user to their matches table and if the selected user also swipes right then they will be added to a party chat together.

## /Chat/:id
* POST /Chat/:id
  * users can live chat with other users they've matched with.
*DELETE /Chat/:id
  * users can leave party chats




