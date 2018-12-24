# 6 databases
Users, friends, playlists, songs, users’ playlists and artists. The highlighted columns identify the connections between the databases.  
**For now, we store data only about users and playlists.**

## Users
The first database contains the information about the users which their fill during the registration. Here we will store their user IDs, logins, names, about, hashed passwords and photos. We also collect their email addresses.

## Friends 
This database will contain information about one’s friends who use the application. We will need it for our recommendation system since it will provide suggested playlists based on friends’ playlists. 

## Playlists
Here we have the information about the palylists themselves. It includes the ID, title and description, hashtags to differentiate the playlists, cover of the playlist and the songs included. Also author's name and login.

## Songs
Next, the information about the songs – here we will store song’s ID, genre (also used in recommendation system), photo and the name of the artist. 

## Users'playlists 
Fifth database will connect users with added playlists. Here we use users’ ID and list IDs of all playlists added by the user.

## Artists  
Here we will have some info about the artist – ID, name, list of their albums, and songs – which we will also use in our recommendation system. 
