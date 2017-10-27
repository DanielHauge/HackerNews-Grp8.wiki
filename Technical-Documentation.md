# Welcome!

This is the go website api which runs on 165.227.151.217:9191

This api will accepts the following calls:

## PostStory

This call is to post stories or comments, it will run concurrently, but is not guarenteed to be succesfully insertet. But if it can be succesfull insertet, it will at some point.

- Route: /post
- Method type: POST
- Accepts Json & text/plain Syntax:

```{"username": "<string>","post_type": "<string>", "pwd_hash": "<string>","post_title": "<string>",'post_url": "<string>", "post_parent": <int>, "hanesst_id": <int>, "post_text": "<string>"} ```

- Example:

```{"post_title": "NYC Developer Dilemma", "post_text": "", "hanesst_id": 4, "post_type": "story", "post_parent": -1, "username": "onebeerdave", "pwd_hash": "fwozXFe7g0", "post_url": "http://avc.blogs.com/a_vc/2006/10/the_nyc_develop.html"}```

- Return of Example:

```Publishing to RQ for DB Insertion```

## GetLatest

This call will return the latest ingested story or comment which was sent by the simulator program.

- Route: /latest
- Method type: GET

## GetStatus

This call is only used by the core API to check if status is okay.

- Route: /status
- Method type: GET

## CreateUser

This call is to create users, it will run concurrently, but is not guarenteed to be succesfully insertet. But if it can be succesfull insertet, it will at some point.

- Route: /create
- Method type: POST
- Accepts Json & text/plain Syntax:

```{"username": "<string>","password": "<string>","email_addr": "<string>"}```

- Example:

```{"username": "Retrospective","password": "Th1sp4ssw0rdW1llN3verG3tH4ck3d","email_addr": "Retrospective@icloud.com"}```

- Return of Example:

```Publishing to RQ for DB Insertion: 200 OK```

## Login

This call is to verify users, it will see if username and password is correct and respond accordingly.

- Route: /login
- Method type: POST
- Accepts Json & text/plain Syntax:

```{"username": "<string>","password": "<string>"}```

- Example:

```{"username": "farmer","password": "xMBVi4fAO5"}```

- Return of Example:

``` Succesfull - User is logged in with 200OK as http status, it will return 406 if not correct ```

## GetLatestStories

This call will return an array of stories. dex:0 dex_to 100 will return last 100 threads, dex:100,dex_to:200 will return the 100 threads before the very newest 100 threads

- Route: /stories
- Method type: POST
- Accepts Json & text/plain Syntax:

```{"dex": <int>,"dex_to": <int>}```

- Example:

```{"dex": 0,"dex_to": 100} ```

-Return for dex:0-dex_to:2 =

```{"stories":[{"id":446,"title":"How Important is the .com TLD?","username":"python_kiss","points":0,"time":"15 Minutes Ago","url":"http://www.netbusinessblog.com/2007/02/19/how-important-is-the-dot-com/","commentamount":0}]}```

## GetStoryByID

This call is not implementet yet, but it works and will return a static story.

- Route: /stories/{storyid}
- Method type: GET
- Return for 174 =

```{"thread":{"id":173,"title":"_","username":"akkartik","points":0,"time":"24 Minutes Ago","url":"http://alwayson.goingon.com/permalink/post/9894","commentamount":0},"comments":[{"id":76,"comment":"I've gotten used to using submit to find the reddit discussion for a page. Turns out there's no duplication-detection here on news.yc yet. Apologies.\n\nNice that they allow editing the title.","username":"akkartik","points":0,"time":"24 Minutes Ago"}]}```

## GetComments

This call is to create users, it will run concurrently, but is not guarenteed to be succesfully insertet. But if it can be succesfull insertet, it will at some point.

- Route: /comments/{storyid}
- Method type: GET
- Return of Example:

```Same as above, but without the story aswell, just an array of comments```

## RecoverPassword

This call will send an email to the address which is linked with the username provided.

- Route: /recover
- Method type: POST
- Accepts Json & text/plain Syntax:

```{"username": "<string>"}```

- Example:

```{"username": "farmer"}```

- Return of Example: - Note: For security reasons: it will allways send this regardless if it succeds or not

```An Email has been sent to the specified email linked with the username provided: 200OK```

## UpdatePassword

This call will change the password of the user.

- Route: /update
- Method type: POST
- Accepts Json & text/plain Syntax:

```{"username": "<string>", "password": "<string>", "new_password": "<string>"}```

- Example:

```{"username": "farmer", "password": "currentpassword", "new_password": "newpassword"}```

- Return of Example:

```Succesfully Changed Password with 200 OK and 406 if not correct credentials.```