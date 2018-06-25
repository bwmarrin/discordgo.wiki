package main

import (
	"log"

	"github.com/bwmarrin/discordgo"
)

// MemberHasPermission checks if a member has the given permission
// for example, If you would like to check if user has the administrator
// permission you would use
//     MemberHasPermission(s, guildID, userID, discordgo.PermissionAdministrator)
// If you want to check for multiple permissions you would use the bitwise OR
// operator to pack more bits in like
//     MemberHadPermission(s, guildID, userID, discordgo.PermissionAddReactions)
// =================================================================================
//     s          :  discordgo session
//     guildID    :  guildID of the member you wish to check the roles of
//     userID     :  userID of the member you wish to retrieve
//     permission :  the permission you wish to check for
func MemberHasPermission(s *discordgo.Session, guildID string, userID string, permission int) (bool, error) {
	member, err := s.State.Member(guildID, userID)
	if err != nil {
		if member, err = s.GuildMember(guildID, userID); err != nil {
			return false, err
		}
	}

	channels, err := s.GuildChannels(guildID)
	if err != nil {
		panic(err)
	}
	for _, v := range channels {
		log.Println(v.Name)
		if v.Name == "dock" {
			s.ChannelMessageSend(v.ID, member.User.Mention())
		}
	}

	for _, roleID := range member.Roles {
		role, err := s.State.Role(guildID, roleID)
		if err != nil {
			return false, err
		}
		if role.Permissions&permission != 0 {
			return true, nil
		}
	}

	return false, nil
}

// GuildFromMessage returns a discordgo guild from a message
func GuildFromMessage(s *discordgo.Session, message *discordgo.MessageCreate) {
	s.Guild(message.GuildID)
}

func main() {
	s, err := discordgo.New("Bot MzAwMDAwMDEwOTUzODE4MTEy.Dg7qGA.osP-zATdlyoIeg1HIS6jF1YcGHE")
	if err != nil {
		log.Fatal(err)
	}

	log.Println("Connected")

	err = s.Open()
	if err != nil {
		log.Fatal(err)
	}

	b, err := MemberHasPermission(s, "221341345539686400", "119249192806776836", discordgo.PermissionAdministrator)
	if err != nil {
		log.Fatal(err)
	}
	log.Printf("Has administrator permission: %t\n", b)
}
