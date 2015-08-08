Public connector uses a free firebase account to store all the chat rooms and their contents.

***
[FireBase URL](http://publicconnector.firebaseio.com)
***
From there the child elements are the [private](http://publicconnector.firebaseio.com/private) chat rooms and the [public](http://publicconnector.firebaseio.com/private) rooms.

When joining a room, you can either join a random public room, or enter the password and chat room name to access the private rooms.

From the public and private room headers, the individual chat rooms will be stored there, with the chat conversations as children of that header.

For example, one public chat conversation would be formatted as:
     `http://publicconnector.firebaseio.com/public/chatRoomName/ChatMessage/`