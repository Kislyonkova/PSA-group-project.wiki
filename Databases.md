# 6 databases
Users, friends, playlists, songs, users’ playlists and artists. The highlighted columns identify the connections between the databases. 

## Users
The first database will contain the information about the users which their insert during the registration. Here we will store their user IDs, names and usernames, passwords and photos. We might also collect their email addresses. 
![1](https://vk.com/doc101694755_482516020?hash=bbaeddff9acf48f994&dl=412d216269c2e9f424&wnd=1)

## Friends 
This database will contain information about one’s friends who use the application. We will need it for our recommendation system since it will provide suggested playlists based on friends’ playlists. 
![2](https://vk.com/doc101694755_482516003?hash=f5ee13711c79dfa6d5&dl=99dc56933f66dbbb6e&wnd=1)

## Playlists
Here we will have the information about the palylists themselves. It includes the ID, name and description, hashtags to differentiate the playlists, photo of the playlist and the songs included.
![3](https://vk.com/doc101694755_482516005?hash=951a9216a6b890dc2b&dl=510f5e83542c7e49b8&wnd=1)

## Songs
Next, the information about the songs – here we will store song’s ID, genre (also used in recommendation system), photo and the name of the artist. 
![4](https://vk.com/doc101694755_482516006?hash=e3b9e5d51af1940afa&dl=6a4433e841a6119a24&wnd=1)

## Users'playlists 
Fifth database connects users with added playlists. Here we use users’ ID and list IDs of all playlists added by the user.
![5](https://vk.com/doc101694755_482516007?hash=42adb9e5877f1f183c&dl=77c6febcf03aafd3c0&wnd=1)

## Artists  
Here we have the info about the artist – ID, name, list of their albums, and songs – which we will also use in our recommendation system. 
![6](https://vk.com/doc101694755_482516009?hash=f324f17b54097a43a3&dl=49d4365dfd94a5aa97&wnd=1)
