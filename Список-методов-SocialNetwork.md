**boolean isConnected()**

Метод, который возвращает true или false в зависимости от того подключена ли выбранная социальная сеть 

***

**void requestLogin()**

Запрос логина с глобальным слушателем

***

**requestLogin(OnLoginCompleteListener onLoginCompleteListener)**

Запрос логина с локальным слушателем

***

**logout()**

Выход из выбранной социальной сети

***

**getID()**

Получение id социальной сети
 * 1 - Twitter
 * 2 - LinkedIn
 * 3 - Google Plus
 * 4 - Facebook
 * 5 - Vkontakte
 * 6 - Odnoklassniki

***
**AccessToken getAccessToken()**

Метод, который возвращает [AccessToken](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/AccessToken.java), недоступно для GooglePlus
***
**requestAccessToken()**

Запрос [AccessToken](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/AccessToken.java) с глобальным слушателем
***
**requestAccessToken(OnRequestAccessTokenCompleteListener onRequestAccessTokenCompleteListener)**

Запрос [AccessToken](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/AccessToken.java) с локальным слушателем
***
**requestCurrentPerson()**

Запрос [SocialPerson](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/persons/SocialPerson.java) для текущего пользователя с глобальным слушателем
***
**requestCurrentPerson(OnRequestSocialPersonCompleteListener onRequestSocialPersonCompleteListener)**

Запрос [SocialPerson](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/persons/SocialPerson.java) для текущего пользователя с локальным слушателем
***
**requestSocialPerson(String userID)**

Запрос [SocialPerson](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/persons/SocialPerson.java) для указанного пользователя с глобальным слушателем
***
**requestSocialPerson(String userID, OnRequestSocialPersonCompleteListener onRequestSocialPersonCompleteListener)**

Запрос [SocialPerson](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/persons/SocialPerson.java) для указанного пользователя с локальным слушателем
***
**requestSocialPersons(String[] userID)**

Запрос [SocialPerson](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/persons/SocialPerson.java) для указанного массива пользователей с глобальным слушателем
***
**requestSocialPersons(String[] userID, OnRequestSocialPersonsCompleteListener onRequestSocialPersonsCompleteListener)**

Запрос [SocialPerson](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/persons/SocialPerson.java) для указанного массива пользователей с локальным слушателем
***
**requestDetailedSocialPerson(String userID)**

Запрос [подробных данных](https://github.com/gorbin/ASNE/tree/master/library/src/main/java/com/androidsocialnetworks/lib/persons) для указанного пользователя с глобальным слушателем
***
**requestDetailedSocialPerson(String userID, OnRequestDetailedSocialPersonCompleteListener onRequestDetailedSocialPersonCompleteListener)**

Запрос [подробных данных](https://github.com/gorbin/ASNE/tree/master/library/src/main/java/com/androidsocialnetworks/lib/persons) для указанного пользователя с локальным слушателем
***
**requestDetailedCurrentPerson()**

Запрос [подробных данных](https://github.com/gorbin/ASNE/tree/master/library/src/main/java/com/androidsocialnetworks/lib/persons) для текущего пользователя с глобальным слушателем
***
**requestDetailedCurrentPerson(OnRequestDetailedSocialPersonCompleteListener onRequestDetailedSocialPersonCompleteListener)**

Запрос [подробных данных](https://github.com/gorbin/ASNE/tree/master/library/src/main/java/com/androidsocialnetworks/lib/persons) для текущего пользователя с локальным слушателем
***
**requestPostMessage(String message)**

Постинг указанного сообщения с глобальным слушателем
***
**requestPostMessage(String message, OnPostingCompleteListener onPostingCompleteListener)**

Постинг указанного сообщения с локальным слушателем
***
**requestPostPhoto(File photo, String message)**

Постинг указанного сообщения с фото с глобальным слушателем
***
**requestPostPhoto(File photo, String message, OnPostingCompleteListener onPostingCompleteListener)**

Постинг указанного сообщения с фото с локальным слушателем
***
**requestPostDialog(Bundle bundle)**

Вызов диалога для постинга сообщения с глобальным слушателем
***
**requestPostDialog(Bundle bundle, OnPostingCompleteListener onPostingCompleteListener)**

Вызов диалога для постинга сообщения с локальным слушателем
***
**requestPostLink(Bundle bundle, String message)**

Постинг указанного сообщения с ссылкой с глобальным слушателем
***
**requestPostLink(Bundle bundle, String message, OnPostingCompleteListener onPostingCompleteListener)**

Постинг указанного сообщения с ссылкой с локальным слушателем
***
**requestCheckIsFriend(String userID)**

Проверка является ли указанный пользователь другом текущего пользователя с глобальным слушателем
***
**requestCheckIsFriend(String userID, OnCheckIsFriendCompleteListener onCheckIsFriendCompleteListener)**

Проверка является ли указанный пользователь другом текущего пользователя с локальным слушателем
***
**requestGetFriends()**

Запрос на получения листа друзей пользователей с глобальным слушателем
***
**requestGetFriends(OnRequestGetFriendsCompleteListener onRequestGetFriendsCompleteListener)**

Запрос на получения листа друзей пользователей с локальным слушателем
***
**requestAddFriend(String userID)**

Запрос на добавление друга по указанному id с глобальным слушателем
***
**requestAddFriend(String userID, OnRequestAddFriendCompleteListener onRequestAddFriendCompleteListener)**

Запрос на добавление друга по указанному id с локальным слушателем
***
**requestRemoveFriend(String userID)**

Запрос на удаление друга по id с глобальным слушателем
***
 **requestRemoveFriend(String userID, OnRequestRemoveFriendCompleteListener onRequestRemoveFriendCompleteListener)**

Запрос на удаление друга по id с локальным слушателем
***
**cancelAll()**

Отмена всех запросов
***
**setOnLoginCompleteListener(OnLoginCompleteListener onLoginCompleteListener)**

Подключение [OnLoginCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnLoginCompleteListener.java) слушателя
***
**setOnRequestAccessTokenCompleteListener(OnRequestAccessTokenCompleteListener onRequestAccessTokenCompleteListener)**

Подключение [OnRequestAccessTokenCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnRequestAccessTokenCompleteListener.java) слушателя
***
**setOnRequestCurrentPersonCompleteListener(OnRequestSocialPersonCompleteListener onRequestCurrentPersonCompleteListener)**

Подключение [OnRequestSocialPersonCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnRequestSocialPersonCompleteListener.java) слушателя
***
**setOnRequestSocialPersonCompleteListener(OnRequestSocialPersonCompleteListener onRequestSocialPersonCompleteListener)**

Подключение [OnRequestSocialPersonCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnRequestSocialPersonCompleteListener.java) слушателя
***
**setOnRequestDetailedSocialPersonCompleteListener(OnRequestDetailedSocialPersonCompleteListener onRequestDetailedSocialPersonCompleteListener)**

Подключение [OnRequestDetailedSocialPersonCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnRequestDetailedSocialPersonCompleteListener.java) слушателя
***
**setOnRequestSocialPersonsCompleteListener(OnRequestSocialPersonsCompleteListener onRequestSocialPersonsCompleteListener)**

Подключение [OnRequestSocialPersonsCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnRequestSocialPersonsCompleteListener.java) слушателя
***
**setOnCheckIsFriendListener(OnCheckIsFriendCompleteListener onCheckIsFriendListener)**

Подключение [OnCheckIsFriendCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnCheckIsFriendCompleteListener.java) слушателя
***

**setOnPostingMessageCompleteListener(OnPostingCompleteListener onPostingCompleteListener)** 

Подключение [OnPostingCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnPostingCompleteListener.java) слушателя
***
**setOnPostingPhotoCompleteListener(OnPostingCompleteListener onPostingCompleteListener)**

Подключение [OnPostingCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnPostingCompleteListener.java) слушателя
***
**setOnPostingLinkCompleteListener(OnPostingCompleteListener onPostingCompleteListener)**

Подключение [OnPostingCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnPostingCompleteListener.java) слушателя
***
**setOnPostingDialogCompleteListener(OnPostingCompleteListener onPostingCompleteListener)**

Подключение [OnPostingCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnPostingCompleteListener.java) слушателя
***
**setOnRequestGetFriendsCompleteListener(OnRequestGetFriendsCompleteListener onRequestGetFriendsCompleteListener)**

Подключение [OnRequestGetFriendsCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnRequestGetFriendsCompleteListener.java) слушателя
***
**setOnRequestAddFriendCompleteListener(OnRequestAddFriendCompleteListener onRequestAddFriendCompleteListener)**

Подключение [OnRequestAddFriendCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnRequestAddFriendCompleteListener.java) слушателя
***
**setOnRequestRemoveFriendCompleteListener(OnRequestRemoveFriendCompleteListener onRequestRemoveFriendCompleteListener)**

Подключение [OnRequestRemoveFriendCompleteListener](https://github.com/gorbin/ASNE/blob/master/library/src/main/java/com/androidsocialnetworks/lib/listener/OnRequestRemoveFriendCompleteListener.java) слушателя
***