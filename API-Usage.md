Welcome to the chateau wiki!

## Resource /Channel

### GET `/Channel?url=<full_url>`
This endpoint returns a channel id which is subsequently used to listen to the socketio channel.
```
{ id: "5b36ec2262fcb4f0c91cf9da" }
```

### GET `/Channel/<channel_id>/messages?page=<page_number>`
This returns the messages in that channel. Currently the page-size is 20.
page = 0 will return latest 20 messages, page = 1 will return next 20 messages (skipping last 20)