In Radius when the request is examined by the radius server, it asks: "Can I handle this request?" The response to that question depends on the server authentication types you have enabled, the request, and what the server can look up in a database.
Afterward, the server will begin requesting information from the modules in the authorize section: Can you handle this, Unix module?
Or it might simply believe that it must add something to every request.
The module will state: I can't authenticate this person right now (I was just informed to approve them), but my friend in the Authenticate section can if it feels it has a chance of doing so.
"Hey, make me the Auth-Type!"
In the absence of anything the module recognizes, or doesn't need to look up, it simply does nothing.