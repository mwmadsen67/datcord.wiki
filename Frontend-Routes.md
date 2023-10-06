## Frontend Routes

Overall Project Structure:
+ Root
  + App
    + ServerSidebar
      + `ServerIndex`
    + Main

All in Main:
+ `/`
  + `Splash`
+ `/login`
  + `LoginForm`
+ `/signup`
  + `SignupForm`
+ `/channels/@me`
  + `Sidebar`
    + `DMIndex`
      + `DMIndexItem`
    + `FriendIndex`
      +`FriendIndexItem`
+ `/channels/@me/:dmId
  + `Sidebar`
    + `DMIndex`
      + `DMIndexItem`
    + `MessageIndex`
      + `MessageIndexItem`
    + `UserProfile`
+ `/channels/:serverId/:channelId`
  + `ChannelIndex`
    + `ChannelIndexItem`
  + `MessageIndex`
    + `MessageIndexItem`
    
Modals
+ `UserProfileCard`
+ `ChannelForm`
+ `ServerForm`
