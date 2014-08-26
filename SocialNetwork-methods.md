**boolean isConnected()**

Check if selected social network connected: true or false

***

**void requestLogin()**

Login to social network

***

**logout()**

Logout from social network

***

**getID()**

Get id of social network
 * 1 - Twitter
 * 2 - LinkedIn
 * 3 - Google Plus
 * 4 - Facebook
 * 5 - Vkontakte
 * 6 - Odnoklassniki

***
**AccessToken getAccessToken()**

Return [AccessToken](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/AccessToken.java) (exept GooglePlus)
***
**requestAccessToken()**

Get [AccessToken](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/AccessToken.java) of social network
***

**requestCurrentPerson()**

Get [SocialPerson](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/persons/SocialPerson.java) of current user
***

**requestSocialPerson(String userID)**

Get [SocialPerson](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/persons/SocialPerson.java) of user by id
***

**requestSocialPersons(String[] userID)**

Get array of [SocialPersons](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/persons/SocialPerson.java) by ids
***

**requestDetailedSocialPerson(String userID)**

Get [detailed profile](https://github.com/gorbin/ASNE/tree/master/library/src/main/java/com/androidsocialnetworks/lib/persons) for user by id
***

**requestDetailedCurrentPerson()**

Get [detailed profile](https://github.com/gorbin/ASNE/tree/master/library/src/main/java/com/androidsocialnetworks/lib/persons) for current user
***

**requestPostMessage(String message)**

Post message to social network
***

**requestPostPhoto(File photo, String message)**

Post photo to social network
***

**requestPostDialog(Bundle bundle)**

Get Share dialog of social network with(message, photo, link)
***

**requestPostLink(Bundle bundle, String message)**

Post link with message to social network
***

**requestCheckIsFriend(String userID)**

Check if user by id is friend of current user
***
**requestGetFriends()**

Get current user friendlist
***

**requestAddFriend(String userID)**

Invite friend by id to current user
***

**requestRemoveFriend(String userID)**

Remove friend by id from current user friends
***
 
**cancelAll()**

Cancel all requests
***
**setOnLoginCompleteListener(OnLoginCompleteListener onLoginCompleteListener)**

Implement [OnLoginCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnLoginCompleteListener.java)
***
**setOnRequestAccessTokenCompleteListener(OnRequestAccessTokenCompleteListener onRequestAccessTokenCompleteListener)**

Implement [OnRequestAccessTokenCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnRequestAccessTokenCompleteListener.java) 
***
**setOnRequestCurrentPersonCompleteListener(OnRequestSocialPersonCompleteListener onRequestCurrentPersonCompleteListener)**

Implement [OnRequestSocialPersonCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnRequestSocialPersonCompleteListener.java) 
***
**setOnRequestSocialPersonCompleteListener(OnRequestSocialPersonCompleteListener onRequestSocialPersonCompleteListener)**

Implement [OnRequestSocialPersonCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnRequestSocialPersonCompleteListener.java) 
***
**setOnRequestDetailedSocialPersonCompleteListener(OnRequestDetailedSocialPersonCompleteListener onRequestDetailedSocialPersonCompleteListener)**

Implement [OnRequestDetailedSocialPersonCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnRequestDetailedSocialPersonCompleteListener.java) 
***
**setOnRequestSocialPersonsCompleteListener(OnRequestSocialPersonsCompleteListener onRequestSocialPersonsCompleteListener)**

Implement [OnRequestSocialPersonsCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnRequestSocialPersonsCompleteListener.java) 
***
**setOnCheckIsFriendListener(OnCheckIsFriendCompleteListener onCheckIsFriendListener)**

Implement [OnCheckIsFriendCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnCheckIsFriendCompleteListener.java) 
***

**setOnPostingMessageCompleteListener(OnPostingCompleteListener onPostingCompleteListener)** 

Implement [OnPostingCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnPostingCompleteListener.java) 
***
**setOnPostingPhotoCompleteListener(OnPostingCompleteListener onPostingCompleteListener)**

Implement [OnPostingCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnPostingCompleteListener.java) 
***
**setOnPostingLinkCompleteListener(OnPostingCompleteListener onPostingCompleteListener)**

Implement [OnPostingCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnPostingCompleteListener.java) 
***
**setOnPostingDialogCompleteListener(OnPostingCompleteListener onPostingCompleteListener)**

Implement [OnPostingCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnPostingCompleteListener.java) 
***
**setOnRequestGetFriendsCompleteListener(OnRequestGetFriendsCompleteListener onRequestGetFriendsCompleteListener)**

Implement [OnRequestGetFriendsCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnRequestGetFriendsCompleteListener.java) 
***
**setOnRequestAddFriendCompleteListener(OnRequestAddFriendCompleteListener onRequestAddFriendCompleteListener)**

Implement [OnRequestAddFriendCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnRequestAddFriendCompleteListener.java) 
***
**setOnRequestRemoveFriendCompleteListener(OnRequestRemoveFriendCompleteListener onRequestRemoveFriendCompleteListener)**

Implement [OnRequestRemoveFriendCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnRequestRemoveFriendCompleteListener.java) 
***