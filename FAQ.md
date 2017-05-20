# Table of contents
<!-- TOC -->

- [Table of contents](#table-of-contents)
    - [HTTP 401 Errors](#http-401-errors)

<!-- /TOC -->

## HTTP 401 Errors

``HTTP 401 Unauthorized, {"code": 0, "message": "401: Unauthorized"}``

You may be getting a 401 error if you forgot to prefix your token with`Bot `. Discord requires that you do so to authenticate with a bot user.

example:
``` go 
discordgo.New(`Bot 123456789012345627`)
```