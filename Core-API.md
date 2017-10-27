#Welcome!

This is the core api which runs on 165.227.151.217:8787

This api will accepts the following calls:

## PostStory
- Route: /post
- Method type: POST
- Accepts Json Syntax: 

```{"username": "<string>","post_type": "<string>","pwd_hash": "<string>","post_title": "<string>","post_url": "<string> post_parent": <int>, "hanesst_id": <int>, "post_text": "<string>"}```

## GetLatest
- Route: /post
- Method type: GET

## GetStatust
- Route: /status
- Method type: GET