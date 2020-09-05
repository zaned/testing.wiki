# Permissions

The following is a list of permission nodes that are checked in the plugin, and their function:

<table>
    <tr>
        <td><b>Parent Permission</b></td>
        <td><b>Default</b></td>
        <td><b>Description</b></td>
        <td><b>Child Permissions</b></td>
    </tr>
    <tr>
        <td><h4>discordsrv.player</h4></td>
        <td>true</td>
        <td>parent permission of player-related functions of DiscordSRV</td>
        <td>
            <div>discordsrv.chat</div>
            <div>discordsrv.help</div>
            <div>discordsrv.link</div>
            <div>discordsrv.linked</div>
            <div>discordsrv.discord</div>
        </td>
    </tr>
    <tr>
        <td><h4>discordsrv.admin</h4></td>
        <td>op</td>
        <td>parent permission of admin-related functions of DiscordSRV</td>
        <td>
            <div>discordsrv.player</div>
            <div>discordsrv.updatenotification</div>
            <div>discordsrv.bcast</div>
            <div>discordsrv.setpicture</div>
            <div>discordsrv.reload</div>
            <div>discordsrv.debug</div>
            <div>discordsrv.linked.others</div>
            <div>discordsrv.unlink</div>
            <div>discordsrv.unlink.others</div>
        </td>
    </tr>
</table>

Node | Function
--- | ---
<h4>`carbonchat.channel`</h4> | Switching to channels
`carbonchat.channel.others` | Sets other player's selected channel
`carbonchat.setcolor.channelname` | Sets the user's color for the given channel
`carbonchat.reload` | Reloads config
`carbonchat.clearchat.clear` | Clears the chat
`carbonchat.clearchat.exempt` | Prevents your chat from being cleared
`carbonchat.clearchat.notify` | Notifies you that chat has been cleared
`carbonchat.ignore` | Ignores specified player (hides their messages)
`carbonchat.ignore.exempt` | Prevents players from /ignore'ing you
`carbonchat.me` | Says action in chat (/rp)
`carbonchat.nickname` | Allows nicknaming oneself
`carbonchat.nickname.others` | Allows nicknaming others
`carbonchat.message` | Messages specific player
`carbonchat.mute` | Mutes specified player
`carbonchat.mute.exempt` | Prevents you from being 
`carbonchat.shadowmute` | ShadowMutes specified player
`carbonchat.shadowmute.exempt` | Prevents you from being ShadowMuted
`carbonchat.reply` | Replies to person who last messaged you
`carbonchat.spy.channelname` | Shows all messages from specified channel
`carbonchat.toggle` | Shows/Hides specified channel's messages
`carbonchat.channels.channelname.see` | If you can see messages in specified channel
`carbonchat.channels.channelname.use` | If you can send messages in specified channel
`carbonchat.group.groupname` | Gives user the group `groupname`, must be [enabled](Basic-Configuration#primary-group-only)
`carbonchat.channellist` | Allows user to list which channels they can see
`carbonchat.channellist.others` | Allows user to list which channels another user can see
`carbonchat.channellist.bypass` | Allows user to list channels that they or another user cannot see
`carbonchat.formatting` | Allows user to use formatting codes anywhere
`carbonchat.channels.channelname.formatting` | Allows user to use formatting codes in specified channel.
