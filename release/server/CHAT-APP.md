# Make the chat app in Slack

This page is for a person who is setting up a Wonk Kits factory and needs the Slack app that the factory works through. The factory is a program on your own server that makes changes in your project. You and the factory write to each other in Slack, a chat service, and Slack lets a program take part only through an app. You make this app yourself, in your browser, and it belongs to you.

Slack is the one chat service that Wonk Kits supports today. Pages for other chat services will stand beside this one later.

**You can follow this page in two ways:**

- **With an AI assistant on your own computer,** such as Claude Code, Claude Desktop or the desktop app of another AI. If it already leads you through [the set-up page](SETUP.md), it opens this page by itself. To use this page alone, give it this page and write: `Read this page and do its steps with me, one at a time. Follow its part for AI assistants exactly.` An assistant that can only chat works too: paste the whole page into it, and it tells you what to press and type.
- **By hand.** Do the same steps yourself, in the order in which they stand here. You can skip the part for AI assistants.

**Here are the steps:**

1. **Create the app.** You paste a prepared description of the app, and Slack makes the app from it.
2. **Create the channel.** You make a private conversation for you and the app.

The app needs two tokens. A token is a long text that a program uses to sign in, as a person uses a password. You do not need them for these steps. The installer, the program that sets up the factory on your server, asks for them later. The installer shows the steps for each token at the moment it asks for it. The part [The keys you will need later](#the-keys-you-will-need-later-and-where-each-one-is) says where each one is.

**Never give a key to an AI assistant.** Do not paste a token, a password or a key file into the conversation with it, and do not put one into a chat, an issue or a file of a repository. You copy each key yourself, from the page that shows it straight into the installer.

## First: is there room for one more app?

A workspace on Slack's free plan holds 10 apps. If yours is full, Slack refuses the new app with the words "has reached its app limit", and only at the end of the form. So look first.

1. Open `https://slack.com/apps/manage` and choose your workspace. **You should see:** the list of the apps that are installed, and a notice at the top if the limit is reached.
2. If 10 apps stand there, make room in one of two ways:
   - **Remove an app that you no longer use.** In its row, press the three dots **...** and choose **Uninstall**. Check that Slack names the app you meant before you confirm. The button is in this menu, not on the app's own page.
   - **Make the factory's app in another workspace.** A new free workspace is made at `https://slack.com`. The private channel is then in that workspace too.

## Your choices

Decide these before you begin. Everything else on this page is fixed.

| Question | What we recommend |
|---|---|
| **Which Slack workspace is the app for?** A workspace is the place in Slack that a group of people shares. You must be allowed to add apps in it | A workspace of your own, or one in which you may try things. There is no standard answer, so this one must come from you |
| **What is the app called?** You write this name with an `@` in front when you ask the factory for something | `factory` |
| **Which channel will you use to ask for work?** A channel is a shared conversation in Slack. You can make a new private channel, or use a private channel that you already have and in which you are the only person | A new private channel |
| **What is the new channel called?** Slack wants small letters and no spaces | Any name that is free in your workspace, for example `factory-work` |

## If you are an AI assistant helping with this page

The person who gave you this page wants your help with it. This part is for you. This page is one step of the set-up page, `SETUP.md`, which stands in the same folder. If you lead the person through that page already, ask here only what they have not answered yet, and go back to it at the end.

**The end result:** one Slack app, made from the block of text in step 1, in the workspace the person named, and one private channel with only that person in it. Nothing more. The app is created, but not yet installed in the workspace.

**How to work:**

- First look whether the workspace has room for one more app, as the part "First: is there room for one more app?" says. Looking needs no yes. If it is full, tell the person the names of the apps that stand there and the two ways on, with your recommendation. Only the person removes an app: open the list for them and say which menu holds **Uninstall**.
- Then ask the person the questions under "Your choices", one in each message, and give the recommendation with it. Wait for the answer before you ask the next. Do not choose a workspace for the person, even if only one is shown.
- Then repeat the choices in one short message, together with what you are going to make: the app with its name and workspace, the block of text of step 1 that it is made from, and the channel with its name. Ask once whether you may begin.
- **One yes for each step, not for each click.** Before a step, tell the person in a few lines what you are going to do in it from beginning to end: what will be made, with which names and where, and what you will leave to them. Ask once whether you may do it. After the yes, carry the whole step out without asking again. Then say what you did and what the person should see. Stop inside a step only for something on the list "What you must not do", or when what you find would change the result the person agreed to. A button or a page that only has another name than here is no reason to stop: take the one that plainly means the same, and say so afterwards. What you cannot do, or must not do, you give to the person: say exactly what to press or type, and wait until they say that it is done.
- After the yes, create the app and the channel without asking again.
- **Put the block into the box as typed or pasted text.** Slack's box does not take in a text that a script sets from outside, and the app would then be made with no rights. Before you press **Create**, check that the summary shows 10 rights and 6 events. If it shows 0, go back and put the block in again.
- **Pressing Create opens a page with secret values.** Slack goes straight to the app's page **Basic Information**, which shows its secrets. Do not take a picture of that page and do not read it. Go at once to `https://api.slack.com/apps` and check there that the app stands in the list.
- After each step, check that what "You should see" describes is there. If a page or an answer differs from these steps in a way that changes the result, say what you see and ask. Do not guess.

**What you must not do:**

- Do not create, show, read, copy, store or type a token, a key file, a password or any other secret text. If the person gives you one, do not use or repeat it. Tell them to make it invalid at the service it came from, and to make a new one when the installer asks for it.
- Do not look at the screen, the clipboard or the person's terminal window while a key is shown or pasted there, and do not search the person's computer for keys.
- Do not open the page **OAuth & Permissions** of the app. It shows the bot token once the app is installed.
- Do not press **Install to Workspace**. It installs the app and makes the bot token. The person does this later, when the installer asks for that token.
- On the page **Basic Information**, do not press a button that begins with **Generate**, which makes an app-level token, and do not press a button that shows a hidden text.
- Do not sign in for the person, and do not confirm a sign-in or a code.
- Do not accept terms or conditions for the person. This includes a button whose text says that pressing it accepts terms.
- Do not use another workspace than the one the person named, do not invite anybody to the channel, and do not change or delete any other app, channel or setting.

Where a step needs one of these, stop, tell the person exactly what to press or type, and wait until they say that it is done.

**At the end,** tell the person:

- what was made: the name of the app, the workspace and the name of the channel;
- what is left for them: to go on with the set-up page, `SETUP.md`. Its installer asks later for the two tokens, and then for the app to be invited to the channel. They copy the tokens from Slack into the installer themselves, without you.

## 1. Create the app

Slack can make an app from a manifest, a description of the whole app in one block of text. The block below names the app, the rights it needs and the messages it is told about.

In your browser:

1. Open `https://api.slack.com/apps` and sign in yourself. **You should see:** a page with the button **Create New App**.
2. Choose **Create New App**, then **From a manifest**. Slack may call this choice **Paste a manifest** and show it under **From scratch**. **You should see:** a question about the workspace, or a box for the manifest. Slack asks which workspace the app is for, either before or after you paste the block. Choose your workspace when it asks.
3. Choose **JSON** and delete what is in the box. Paste the block below. If you chose another name than `factory`, change it in both places in the block: after `"name"` and after `"display_name"`. Change nothing else. **You should see:** the block in the box, with the name you chose in both places.
4. Choose **Next**. **You should see:** a summary of the app with 10 rights (Slack calls them scopes) and 6 events. Slack may not repeat the name and the workspace here; they were on the page before. If the summary shows 0 rights, go back and paste the block again. Then choose **Create**. Slack opens the app's page **Basic Information**. If Slack asks you to accept terms, read them and decide yourself.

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

**You should see:** the page of your new app, with its name at the top. Slack may offer to install the app now. You do not have to: the installer tells you when it is time.

> **How to undo this step:** on the app's page, choose **Basic Information**. At the bottom, choose **Delete App**.

## 2. Create the channel

The factory takes requests from the channel you choose. Everybody in that channel can start work that uses your Claude Code account (the account of the coding AI), so begin with a channel in which you are the only person.

If you chose a private channel that you already have, check that you are the only person in it. This step is then done. To make a new one:

1. Open Slack itself, in the app or in your browser, in the same workspace. **You should see:** the list of your channels at the side.
2. Press the plus sign in that list and choose to create a channel. If Slack offers templates, take a blank channel. **You should see:** a box for the name.
3. Type the name you chose, and set the channel to **private**. Other people cannot see a private channel unless they are invited.
4. Create the channel. If Slack asks whom to add, add nobody.

**You should see:** the new channel in your list, with a lock beside its name.

You do not invite the app to the channel now. Slack lets you invite the app only after the app is installed in your workspace, and the installer has a step for that. When the installer finds the app in no channel, it asks you to invite it and shows the line to type.

The Slack part is now done. Go back to [the set-up page](SETUP.md).

## The keys you will need later, and where each one is

You do not have to copy or save anything now. Later, on your server, the installer asks for these two keys, one after the other, and shows the steps for each. You then copy the key straight from the page in Slack into the installer. When you paste it, nothing appears on the screen. That is on purpose, so that nobody can read it there.

Both are on the page of your app: open `https://api.slack.com/apps` and choose your app.

| Key, and how the installer asks for it | What it is for | Where it is | What it looks like |
|---|---|---|---|
| **The bot token.** `Bot token of your chat app` | The factory reads and writes messages with it | In the left menu, **OAuth & Permissions**, under **Bot User OAuth Token**. It is there only after you have installed the app in your workspace with **Install to Workspace** | A long text that begins with `xoxb-` |
| **The app-level token.** `App-level token of your chat app` | The factory opens its connection to Slack with it | In the left menu, **Basic Information**, under **App-Level Tokens**. You make it there when the installer asks, and give it the right `connections:write` | A long text that begins with `xapp-` |

The installer finds the channel by itself. It also finds your own member ID, the code by which Slack knows you, and asks only if several people are in the channel.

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
| Slack says that your workspace has reached its app limit | A workspace on the free plan of Slack holds 10 apps. The part "First: is there room for one more app?" at the top of this page says how to remove one that you no longer use, or make the app in another workspace |
| `The chat refused this key.` | Copy the whole token again. Give the bot token (`xoxb-`) to the first question and the app-level token (`xapp-`) to the second |
| `The app lacks rights:` and a list | On the app's page, under **OAuth & Permissions**, add the rights in the list. Install the app again in your workspace and paste its new bot token |
| `Socket Mode is not switched on, or the token lacks the right connections:write` | Socket Mode is the kind of connection that your server opens to Slack. On the app's page, switch on **Socket Mode**. Give the app-level token the right `connections:write`, or make a new token with that right. Then start the installer again |
| `The app is in no channel yet.` | Invite the app to your channel by typing the line that the installer shows, for example `/invite @factory`. Then press Enter |
| `DOES NOT WORK: the connection to the chat` | Check both tokens on the app's page. If you made a new one, start the installer again. It asks again for a token that Slack refuses, and it restarts the factory so that the factory uses the new one |
| The factory runs, but it answers only some messages | Another program uses the same app, and Slack gives each message to only one of the two. Make one app for each factory |
| The factory runs, but it answers no message | On the app's page, under **Event Subscriptions**, check that the six events are there that the block in step 1 of this page lists under `bot_events` |
