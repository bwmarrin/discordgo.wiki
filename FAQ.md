# Contents
<!-- TOC -->

- [HTTP 401 Errors](#http-401-errors)
- [Sending embeds](#sending-embeds)
    - [Creating an embed](#creating-an-embed)
    - [Simplifying Embeds](#simplifying-embeds)
- [Get the time a snowflake was created](#get-the-time-a-snowflake-was-created)

<!-- /TOC -->

# HTTP 401 Errors

``HTTP 401 Unauthorized, {"code": 0, "message": "401: Unauthorized"}``

You may be getting a 401 error if you forgot to prefix your token with `Bot `. Discord requires that you do so to authenticate with a bot user.

example:
``` go 
discordgo.New(`Bot 123456789012345627`)
```


# Sending embeds
Embeds are sent through the [ChannelMessageSendEmbed](https://godoc.org/github.com/bwmarrin/discordgo#Session.ChannelMessageSendEmbed) method.
To do so, you will need to create an embed.

## Creating an embed
```golang
embed := &discordgo.MessageEmbed{
    Author:      &discordgo.MessageEmbedAuthor{},
    Color:       0x00ff00, // Green
    Description: "This is a discordgo embed",
    Fields: []*discordgo.MessageEmbedField{
        &discordgo.MessageEmbedField{
            Name:   "I am a field",
            Value:  "I am a value",
            Inline: true,
        },
        &discordgo.MessageEmbedField{
            Name:   "I am a second field",
            Value:  "I am a value",
            Inline: true,
        },
    },
    Image: &discordgo.MessageEmbedImage{
        URL: "https://cdn.discordapp.com/avatars/119249192806776836/cc32c5c3ee602e1fe252f9f595f9010e.jpg?size=2048",
    },
    Thumbnail: &discordgo.MessageEmbedThumbnail{
        URL: "https://cdn.discordapp.com/avatars/119249192806776836/cc32c5c3ee602e1fe252f9f595f9010e.jpg?size=2048",
    },
    Timestamp: time.Now().String(),
    Title:     "I am an Embed",
}

session.ChannelMessageSendEmbed(channelid, embed)
```

## Simplifying Embeds
Because creating an embed is a lot of typing, you could simplify it by creating a struct that anonymously embeds the *discordgo.MessageEmbed and use that to create helper functions.

[Here is an example, which copies discord.js's helper functions for embeds](https://gist.github.com/Necroforger/8b0b70b1a69fa7828b8ad6387ebb3835).
Using this, the previous method of creating an embed would become

```golang
embed := NewEmbed().
    SetTitle("I am an embed").
    SetDescription("This is a discordgo embed").
    AddField("I am a field", "I am a value").
    AddField("I am a second field", "I am a value").
    SetImage("https://cdn.discordapp.com/avatars/119249192806776836/cc32c5c3ee602e1fe252f9f595f9010e.jpg?size=2048").
    SetThumbnail("https://cdn.discordapp.com/avatars/119249192806776836/cc32c5c3ee602e1fe252f9f595f9010e.jpg?size=2048").
    SetColor(0x00ff00).

session.ChannelMessageSendEmbed(embed)
```

# Get the time a snowflake was created
A snowflake is what discord uses for its ID system, (e.g) `user.ID`, `channel.ID`, `guild.ID`.

```golang
// CreationTime returns the creation time of a Snowflake ID relative to the creation of Discord.
// Taken from https://github.com/Moonlington/FloSelfbot/blob/master/commands/commandutils.go#L117
func CreationTime(ID string) (t time.Time, err error) {
	i, err := strconv.ParseInt(ID, 10, 64)
	if err != nil {
		return
	}
	timestamp := (i >> 22) + 1420070400000
	t = time.Unix(timestamp/1000, 0)
	return
}
```
