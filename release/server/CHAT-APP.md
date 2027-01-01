# Make the chat app

This page is for a person who is setting up a Wonk Kits factory and needs the Slack app that the factory works through. The factory is a program on your own server that makes changes in your project. You and the factory write to each other in Slack, a chat service, and Slack lets a program take part only through an app. You make this app yourself, in your browser, and it belongs to you.

You need a Slack workspace in which you may add apps. A workspace is the place in Slack that a group of people shares.

**Here are the steps:**

1. **Create the app.** You paste a prepared description of the app, and Slack makes the app from it.
2. **Get the bot token.** This is the first secret text. With it the factory reads and writes messages.
3. **Get the app-level token.** This is the second secret text. With it the factory opens its connection to Slack.
4. **Create the channel.** You make a private conversation for you and the app.

A token is a long text that a program uses to sign in, as a person uses a password. The installer, the program that sets up the factory on your server, asks for both tokens. Keep them in your password manager until then.

**Never paste a token into a chat, an issue or a file of a repository.** Give it only to the installer.

## 1. Create the app

Slack can make an app from a manifest, a description of the whole app in one block of text. The block below names the app, the rights it needs and the messages it is told about.

In your browser:

1. Open `https://api.slack.com/apps` and sign in.
2. Choose **Create New App**, then **From a manifest**, then your workspace.
3. Choose **JSON**, delete what is in the box, paste the block below and confirm. The app is named `factory`. If you want another name, change it in both places in the block first.

```json
{
  "display_information": { "name": "factory" },
  "features": {
    "app_home": {
      "home_tab_enabled": true,
      "messages_tab_enabled": true,
      "messages_tab_read_only_enabled": false
    },
    "bot_user": { "display_name": "factory", "always_online": true }
  },
  "oauth_config": {
    "scopes": {
      "bot": [
        "app_mentions:read",
        "channels:history",
        "channels:read",
        "chat:write",
        "files:read",
        "files:write",
        "groups:history",
        "groups:read",
        "im:history",
        "reactions:write"
      ]
    }
  },
  "settings": {
    "event_subscriptions": {
      "bot_events": [
        "app_home_opened",
        "app_mention",
        "member_joined_channel",
        "message.channels",
        "message.groups",
        "message.im"
      ]
    },
    "interactivity": { "is_enabled": true },
    "org_deploy_enabled": false,
    "socket_mode_enabled": true,
    "token_rotation_enabled": false
  }
}
```

**You should see:** the page of your new app, with its name at the top. The next two steps begin on this page.

> **How to undo this step:** on the app's page, choose **Basic Information**. At the bottom, choose **Delete App**.

## 2. Get the bot token

Slack makes the bot token when you install the app in your workspace.

1. On the app's page, choose **Install App**, then **Install to Workspace**, and allow it.
2. Copy the **Bot User OAuth Token**. It begins with `xoxb-`.
3. Put it into your password manager.

## 3. Get the app-level token

With this token your server opens the connection to Slack, so Slack never has to reach your server from outside. The block you pasted cannot create this token, so you create it by hand.

1. On the app's page, choose **Basic Information** and go to **App-Level Tokens**.
2. Choose **Generate Token and Scopes** and give the token any name.
3. Add the one right `connections:write`, then choose **Generate**.
4. Copy the token. It begins with `xapp-`. Put it into your password manager.

The app's page shows other secret texts too, such as a signing secret. The factory uses none of them.

## 4. Create the channel

A channel is a shared conversation in Slack. The factory takes requests from the channel you choose. Everybody in that channel can start work that uses your Claude Code account (the account of the coding AI), so begin with a channel in which you are the only person.

In Slack:

1. Create a **private** channel with only you in it. Other people cannot see a private channel unless they are invited.
2. Invite the app to the channel. Write this message in the channel, with your app's name in place of `factory`:

   ```text
   /invite @factory
   ```

**You should see:** the app among the members of the channel.

The Slack part is now done. Go back to [the set-up page](SETUP.md). The installer finds the channel and your own member ID (the code by which Slack knows you) by itself.

## What each right is for

A right is a permission that Slack gives the app. This table is for a person who wants to know why the app asks for each one. You do not have to do anything here.

| Right | What the factory does with it |
|---|---|
| `app_mentions:read` | Receives the messages that mention it by name |
| `channels:history`, `groups:history` | Reads the thread (a message and the replies below it) in which it was mentioned, and receives new replies, in public and in private channels |
| `im:history` | Receives direct messages to it |
| `channels:read`, `groups:read` | Finds the channels it is in, their names and their members |
| `chat:write` | Answers, shows progress and posts approval cards, the messages with a button by which you approve a change |
| `reactions:write` | Marks a message as seen |
| `files:read`, `files:write` | Reads files you attach, and posts reports as files |
| `connections:write`, on the app-level token | Opens the connection to Slack from your server |

The installer checks that every one of these rights is there. Leave **Interactivity** switched on in the app's settings, because the buttons on the cards need it. Leave the **Home** tab switched on too, because the factory shows its state there.

## If something does not work

Most of these lines are shown by the installer on your server.

| What you see | What to do |
|---|---|
| `The chat refused this key.` | Copy the whole token again. Give the bot token (`xoxb-`) to the first question and the app-level token (`xapp-`) to the second |
| `The app lacks rights:` and a list | On the app's page, under **OAuth & Permissions**, add the rights in the list. Install the app again in your workspace and paste its new bot token |
| `Socket Mode is not switched on, or the token lacks the right connections:write` | Socket Mode is the kind of connection that your server opens to Slack. On the app's page, switch on **Socket Mode**. Give the app-level token the right `connections:write`, or make a new token with that right. Then start the installer again |
| `The app is in no channel yet.` | Invite the app to your channel, as step 4 of this page shows. Then press Enter |
| `DOES NOT WORK: the connection to the chat` | Check both tokens on the app's page. If you made a new one, start the installer again. It asks again for a token that Slack refuses, and it restarts the factory so that the factory uses the new one |
| The factory runs, but it answers only some messages | Another program uses the same app, and Slack gives each message to only one of the two. Make one app for each factory |
| The factory runs, but it answers no message | On the app's page, under **Event Subscriptions**, check that the six events are there that the block in step 1 lists under `bot_events` |
