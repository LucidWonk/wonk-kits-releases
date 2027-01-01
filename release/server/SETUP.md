# Set up your own factory

This page installs Wonk Kits on a server of your own. The easiest way is to let an AI assistant on your own computer carry it out with you, such as Claude Code, Claude Desktop or the desktop app of another AI. Open the assistant and give it these lines:

```text
Read the page https://github.com/LucidWonk/wonk-kits-releases/blob/main/release/server/SETUP.md
Carry out the set-up with me, step by step. Follow its part for AI assistants exactly.
```

If you have the unpacked folder of the factory on your own computer, you can name the file `release/server/SETUP.md` in that folder instead. The assistant then goes through all the steps with you, and opens the other pages when they are needed.

**You can also do it in two other ways:**

- **With an assistant that can only chat,** for example in your browser. Copy this whole page and paste it into the assistant, with the last line from above. It tells you what to press and type.
- **By hand.** Do the same steps yourself, in the order in which they stand here. You can skip the part for AI assistants.

Wonk Kits is a software factory: a program that takes your requests in a Slack channel, has a coding AI make the change in your project, checks the change, and asks for your approval before the change becomes part of your project. This page is for a person who sets one up for the first time.

**Never give a key to an AI assistant.** Do not paste a token, a password or a key file into the conversation with it, and do not put one into a chat, an issue or a file of a repository. The installer, the program that sets up the server, asks for each key. You start the installer yourself, in your own terminal, the window in which you type commands. You copy each key yourself, from the page that shows it straight into that window.

**What the installation needs:**

- **A server of your own** that is used for nothing else. It runs Ubuntu Server 26.04 or later on a 64-bit Intel or AMD processor and reaches the internet. We recommend 8 processors, 16 GB of memory and 60 GB of disk. The least is 4 GB of memory and 20 GB of free disk.
- **A user name on the server that may use `sudo`,** which means that it may act as the administrator.
- A virtual server is fine.
- **A GitHub account with a small test project.** GitHub is the website where your code is kept. The project must hold at least one file, for example a README, and should have no open pull requests, which are proposed changes that wait for approval.
- **A Slack workspace in which you may add an app.** Slack is the chat service in which you talk to the factory. A workspace on Slack's free plan holds 10 apps, so one place must be free.
- **A subscription of the coding AI,** which today is Claude Code, and Claude Code installed on your own computer.

The set-up helps you to make whatever on this list is missing, and everything it sets up by default uses free plans and free software. The set-up and every request use AI tokens under your AI license. AI tokens are the units in which a vendor counts the work of its AI.

If something in this list is not there yet, step 1 helps you to set it up. The app in Slack and the app at GitHub, through which the factory works, are made in step 1 too.

**Here are the steps to get started:**

1. **Get these ready.** You go through what the installation needs, one thing at a time, and set up what is not there yet. Then you make the two apps. No key has to be ready yet. This step takes the longest.
2. **Check the server.** Five commands show whether the server is fit for the factory.
3. **Download the factory.** One command downloads the factory to the server and unpacks it.
4. **Start the installer.** The installer is a program that sets up the server for you. You start it with one command.
5. **Answer the installer's questions.** The installer asks for the keys. Before each key it shows what the key is for and the steps to get it.
6. **Send a first message to the factory.** You write one message in your Slack channel, and the installer checks that the factory answers.
7. **Ask for a first small change.** You ask the factory to change one line in your test project, and you approve the change.

You write no code. The factory is downloaded as a finished program, so nothing has to be built on your server.

The installer changes nothing until you agree. It first shows what it is going to do, and it starts only when you type `yes`. If the installer stops before the end, you run the same command again and it continues from the step where it stopped. If you want to remove the factory from the server later, [one command removes it](TAKE-DOWN.md).

## Your choices

These are all the decisions on the way. You do not have to answer them all now: each one comes up in the step that is named. Everything else is fixed, or the installer finds it by itself.

| Question | When | What we recommend |
|---|---|---|
| **Which server will the factory run on?** You need its address and a user name on it that may use `sudo` | Step 1 | A server that is used for nothing else |
| **Which project at GitHub is the test project?** You can use one that you have or make a new one. A new one needs a name, and you decide whether other people can see it | Step 1 | A new, small one with a README and no open pull requests. You can choose private, so that only you see it |
| **Which Slack workspace, which name for the app, and which channel?** | Step 1, with the page for the chat app | The name `factory`, and a new private channel with only you in it. Only you can name the workspace |
| **Which GitHub account owns the app, which name does the app get, and which web address goes into its form?** | Step 1, with the page for the code host app | The account that holds the test project, the name `<your name>-factory`, and the address of your own page at GitHub |
| **From which address do you download the factory?** | Step 3 | The address in the command of step 3. Use no other |
| **Should the installation start?** The installer first shows what it is going to do | Step 4 | `yes`, after you have read it |
| **Which channel, which person and which project?** The installer asks only when it finds more than one | Step 5 | Your private channel, yourself, and the test project |
| **May the first change become part of the test project?** | Step 7 | Look at the change first, then decide |

## If you are an AI assistant helping with this page

The person who gave you this page wants you to carry it out with them. This part is for you. You work on their own computer, or you can only chat with them. You lead them through the whole installation, from getting things ready to the first small change. They may never have done anything like it.

**The end result:** a factory that runs on the person's server, has answered a message in their Slack channel, and has made one small change in their test project. Nothing more.

**The other pages.** Open each one yourself when its step comes, and not before, and follow its own part for AI assistants. If you cannot open it, ask the person to paste it here. The first four are in the same folder as this page: take the address or the path of this page and put the other file name at its end. The last two are in the folder `docs`, at `../../docs/` from here.

| File | What it is for | When |
|---|---|---|
| `CHAT-APP.md` | Makes the app in Slack and the private channel | Step 1 |
| `CODE-HOST-APP.md` | Makes the app at GitHub | Step 1 |
| `TAKE-DOWN.md` | Removes the factory from the server | Only when the person wants to remove it |
| `NETWORK.md` | Tests the rules that keep the factory's work away from the person's network | Only when the person asks for that test, after step 7 |
| `docs/COSTS-AND-NEEDS.md` | Helps to choose a server, and describes the optional parts | Only when the person has no server yet, or asks about an optional part |
| `docs/REPORTING.md` | Says how to report a problem | When something fails and this page has no answer |

Do not use the page `SET-UP-WITH-PIPELINE.md`. It is for the makers.

**The order of your walk.** Take one step at a time. For each one, say what it is for, do it with the person, and go on only when they have confirmed what they see.

1. **State what the installation needs.** This is your first message. Say in one or two sentences what the person will have at the end. Then give the list "What the installation needs" from the top of this page, as facts and in short form, and say once: "The set-up helps you to make whatever on this list is missing, and everything it sets up by default uses free plans and free software. The set-up and every request use AI tokens under your AI license." Say that you will now go through the list one thing at a time, and ask only about the first: is there a server already? Ask nothing else in this message.
2. **The server.** If there is one, ask for its address and the user name. The person may keep both to themselves and put them into the commands on their own. If there is none, offer to help: use the list "The server" in step 1 to choose a machine with the person, which can be a computer they own, a virtual server on it, or a server at a hosting service. The person orders or installs it.
3. **The GitHub account and the test project.** Ask whether there is an account. If not, the person makes one at `https://github.com`, and you wait. Then ask whether there is a project that fits. If yes, ask for its name. If not, offer to make one with them: a new repository with a README. If you can run commands and the program `gh` is on the person's computer, check the project yourself and say what you found: `gh repo view <owner>/<project> --json visibility,isEmpty` shows whether it holds a file, and `gh pr list -R <owner>/<project> --state open` lists the open pull requests.
4. **The Slack workspace.** Ask whether there is one in which the person may add an app. If yes, ask which. If not, the person makes one at `https://slack.com`, and you wait. Then make sure that the workspace has room for one more app, before anything else is chosen: the page `CHAT-APP.md` says under "First: is there room for one more app?" how to look.
5. **The coding AI.** Ask whether the person has a subscription of Claude Code. If not, they take one out themselves, and you wait. Then ask whether Claude Code is installed on their own computer. If it is not, offer to help, by the page that step 1 names. Its token is not made yet.
6. **What to know.** Tell the person the points of the list "Know this before you continue" in step 1, briefly and calmly. Leave no point out. Then go on to the next step in the same message; do not ask whether you may.
7. **The chat app and the private channel,** with `CHAT-APP.md`. Then **the code host app,** with `CODE-HOST-APP.md`.
8. Step 2: the person signs in to the server once in their own terminal window, so that their computer knows the server. Then check the server.
9. Step 3: the download. Its command uses `sudo`, so it may ask for a password.
10. Step 4: the person starts the installer in their own terminal, reads what it is going to do, and decides about the `yes`.
11. Step 5: the questions of the installer. See "While the installer runs" below.
12. Step 6: the person writes the first message in Slack.
13. Step 7: the person asks for the first small change, looks at it, and decides about the approval.
14. Say what was made and what is running, that each request from now on uses AI tokens under their AI license, and where the page says how to switch the factory off and how to remove it. Tell the person to delete the `.pem` file from their own computer when the factory works: the server has its own copy.

If the conversation is interrupted, the person can paste this page again and say which step was the last one that worked.

**How to work:**

- Ask one thing in each message, and wait for the answer. Do not send a list of questions, and do not offer a menu of combined answers.
- Say what is needed as a fact before you ask whether it is there. If it is there, take what you need to know and go on. If it is not, offer to help, and do it with the steps of this page.
- Do not ask whether the person has read a page. Tell them what they need from it when its step comes.
- Ask for a choice when its step comes, and give the recommendation with it. Do not choose for the person.
- **Ask so that a short answer is clear.** When there are two ways on, do not ask "this or that?", because "yes" then says nothing. Name your recommendation and ask whether to take it, or give each way a short name that the person can answer with.
- **Looking needs no yes.** A command or a page that only reads, and shows nothing secret, you run or open without asking, and you say what you found. Examples: whether the test project fits, whether `claude --version` answers, how many apps a workspace holds. Ask only before something is made, changed or removed.
- **Do not ask whether you may go on.** When a step is done and nothing in the next one needs a decision yet, begin it.
- **When a step is the person's, bring them to the place.** If you can use their browser, open the page on which the step is done and say which button it is. Then leave the press to them. Do not only describe the way there.
- **In a browser, press a button by its name and check what happened.** A page can move while you work. After each press, look whether the page shows what you expected before you take the next one. After you put a text into a box, check that the page took it in.
- **Work from this page and from what the person tells you.** If you have notes of your own about this person from earlier work, do not build on them without asking, and do not fill the conversation with them.
- **One yes for each step, not for each click.** Before a step, tell the person in a few lines what you are going to do in it from beginning to end: what will be made, with which names and where, and what you will leave to them. Ask once whether you may do it. After the yes, carry the whole step out without asking again. Then say what you did and what the person should see. Stop inside a step only for something on the list "What you must not do", or when what you find would change the result the person agreed to. A button or a page that only has another name than here is no reason to stop: take the one that plainly means the same, and say so afterwards. What you cannot do, or must not do, you give to the person: say exactly what to press or type, and wait until they say that it is done.
- **Commands:** say on which machine each command works: on the server, or on the person's own computer. Put the real values in place of the words in `< >`. If you can run commands, show the commands of a step together, with what each one does, ask once for the step, and run them after the yes. Ask again only before a command that you did not show. A command for the server goes over `ssh` from the person's computer. If you cannot run commands, ask the person to type them in a terminal and to tell you what came out.
- **Passwords:** never type a password and never ask for one. Where `ssh` or `sudo` asks for a password, give the person the exact command, and wait while they run it in their own terminal window. Do not change how the server signs people in to get round this.
- **What you may see:** the commands of steps 2 and 3 show nothing secret. The installer never shows a key either, but the person should look before they paste. They leave out every text that begins with `xoxb-`, `xapp-` or `sk-`, and everything between `-----BEGIN` and `-----END`. What `claude setup-token` prints is secret and is never pasted to you.
- If a page or an answer differs from these steps in a way that changes the result, say what you see and ask. Do not guess.
- **When a step fails:** say what you saw. Look for it in the part "If the installer stops before the end" of this page, or in the last part of the page for the app, and follow what stands there. If it is not there, stop and say so. Do not make up a command to repair it. The page `REPORTING.md` in the folder `docs` says how to report a problem.

**While the installer runs:**

- The person starts it and answers it in their own terminal. Give them the exact command and wait. Do not start the installer, type into it or read its window, also when you can run commands.
- The person may paste a question of the installer to you. Explain it with the table in step 5: what is wanted, and where it is found.
- **No key ever passes through you or this conversation.** Say this to the person before the first key. They copy each key from the page that shows it straight into the terminal. Nothing appears there when they paste it, and that is on purpose.
- The installer shows the steps for each key. The person does these steps without you: do not open or look at the page that shows the key. The person also installs the two apps and invites the Slack app to the channel.

**What you must not do:**

- Do not create, show, read, copy, store or type a token, a key file, a password or any other secret text. If the person gives you one, do not use or repeat it. Tell them to make it invalid at the service it came from, and to make a new one when the installer asks for it.
- Do not look at the screen, the clipboard or the person's terminal window while a key is shown or pasted there, and do not search the person's computer for keys.
- Do not open, read, copy or move a file whose name ends in `.pem`. The browser saves the key file of the GitHub app under such a name, mostly in the folder for downloads.
- Do not run `claude setup-token`. The person runs it in their own terminal window. Do not open the folder `/srv/wonk-kit/keys` on the server or any file in it, either.
- Do not sign in for the person, and do not confirm a sign-in or a code. This includes the sign-in to the server.
- Do not accept terms or conditions for the person. This includes a button whose text says that pressing it accepts terms.
- Do not buy or order anything, such as a server or a subscription. The person does that.
- Do not install anything on the person's own computer unless a step of this page says so and the person agrees. Today that is only Claude Code, in step 1.
- Do not change a setting of the server, of Slack or of GitHub that no step names.
- Do not switch on an optional service, add a branch rule, update or remove the factory unless the person asks for it.
- Do not write to the factory in Slack for the person, and never press **Approve**.

Where a step needs one of these, stop, tell the person exactly what to press or type, and wait until they say that it is done.

## 1. Get these ready

Go through this table from top to bottom. For each thing, look whether you have it already. If not, set it up as the second column says. You need all of them before you start the installer. You do not need any key yet. The installer shows the steps for each key at the moment it asks for the key. The keys are secret: the two tokens of the Slack app, the key file of the GitHub app and the token of Claude Code. A token is a long text that a program uses to sign in, as a person uses a password. Copy each one straight into the installer when it asks. If you have to keep one in between, keep it in your password manager.

| What | How you get it | What the installer asks for |
|---|---|---|
| **A server** that is used for nothing else | See the list "The server" below | Nothing |
| **A test project** at GitHub, the website where your code is kept | Make a small repository in your GitHub account. The free plan is enough. A repository is the place that holds the code of one project. It must hold at least one file, for example a README (a file that describes the project), and should have **no open pull requests**. A pull request is a proposed change that waits for approval | Nothing. The installer finds the repository by itself |
| **A Slack workspace** in which you may add an app. A workspace is the place in Slack that a group of people shares | Use one that you have, or make one at `https://slack.com`. The free plan is enough | Nothing |
| **The chat app** in Slack, through which you and the factory write to each other | Follow the page [Make the chat app in Slack](CHAT-APP.md) | Nothing yet. The installer shows the steps for the bot token and the app-level token when it asks for them |
| **A private channel** in Slack with only you and the app in it. A channel is a shared conversation, and only invited people can see a private one | The last step of the page [Make the chat app in Slack](CHAT-APP.md). The installer asks you to invite the app when it is time | Nothing. The installer finds the channel by itself |
| **The code host app** at GitHub, with which the factory signs in to your test project | Follow the page [Make the code host app at GitHub](CODE-HOST-APP.md) | Nothing yet. The installer shows the steps for the App ID and the key file when it asks for them |
| **Claude Code**, the coding AI that does the work, by subscription and installed on your own computer | Follow the page `https://code.claude.com/docs/en/authentication` | Nothing yet. The installer shows the step that makes its token when it asks for it |

When the installer asks for the token of Claude Code, it shows the command `claude setup-token`, which you run on your own computer and not on the server. The command opens a page in your browser for you to confirm, then prints the token once. The installer takes this kind of token only, the one of a subscription. It does not take an API key, which is another kind of key for Claude Code.

**The server:**

- The server needs Ubuntu Server 26.04 or later on a 64-bit Intel or AMD processor (`x86_64`).
- A virtual server is fine.
- Recommended: 8 processors, 16 GB of memory, 60 GB of disk. With less than 4 GB of memory, or less than 20 GB of free disk, the installer refuses. With less than 16 GB of memory it warns you and continues.
- You need a user name on the server that may use `sudo`. `sudo` in front of a command runs that command with the rights of an administrator.
- The server must be able to reach the internet. Nothing has to reach the server from outside, except your own sign-in.

**Know this before you continue:**

- The set-up, every request and every review use AI tokens under your AI license. The factory shares the allowance of your subscription, the amount of use that it includes, with your own use of Claude Code. When the allowance is used up, requests fail until the vendor renews it. Then you ask again.
- Everybody in the Slack channel you choose can start work. Begin with only yourself in it.
- **Good to know: the AI works with the key of your coding AI.** Like every coding AI, the one in your factory holds the key it works with, just as it would on your own computer. Today that is your token of Claude Code. An AI can be misled by text it reads, so give the factory projects whose content you trust.
- Every pull request of your test project gets a security review: an AI reads the change and looks for security problems. No setting switches the review off, and the factory does not offer to merge a change (make it part of the project's main code) before the review has passed. Pull requests that are already open are reviewed too. That is why the test project should have none.

## 2. Check the server

These five commands only show facts about the server: its system, its processor, its memory, its free disk and whether its clock is kept right. The installer refuses when the clock is not kept right.

First sign in to the server. Open a terminal on your own computer, the window in which you type commands. Put your user name on the server and the address of the server in place of the words in `< >`. On your own computer:

```bash
ssh <user name>@<server address>
```

**You should see:** a line that ends with the name of the server and waits for your next command. What you type from now on in this window happens on the server. The first time, your computer may say that it does not know this server yet and ask whether to go on. Type `yes` if the address is the one of your server. It may also ask for your password on the server. Nothing appears while you type it.

These are the five commands. On the server:

```bash
grep PRETTY_NAME /etc/os-release
uname -m
free -h
df -h /
timedatectl show -p NTPSynchronized
```

**You should see:** Ubuntu 26.04 or later, `x86_64`, the memory in the line `Mem:` (a server shows a little less than it was given), at least 20 GB of disk available, and `NTPSynchronized=yes`.

**ONLY IF the last line says `no`:** the server does not set its clock by the internet. This command switches that on. On the server:

```bash
sudo timedatectl set-ntp true
```

> **How to undo this step:** there is nothing to undo, except the clock setting if you switched it on.

## 3. Download the factory

Each published version of the factory is one archive, a single file that holds many files. The archive holds the finished program, the installer and the command that removes the factory again.

This command downloads the newest version and unpacks it into the folder `/opt`. You need no key or password for the download. On the server:

```bash
curl -fsSL https://github.com/LucidWonk/wonk-kits-releases/releases/latest/download/wonk-kit.tar.gz | sudo tar -xz -C /opt
```

This command shows the name of the folder that was made. On the server:

```bash
ls -d /opt/wonk-kit-*
```

**You should see:** one folder, `/opt/wonk-kit-<version>`, with a version number at the end of its name. Wherever this page says `<version>`, type that number. Keep the folder, because the command that removes the factory is in it.

> **How to undo this step:** `sudo rm -rf /opt/wonk-kit-<version>` deletes the folder. Nothing else was changed yet.

## 4. Start the installer

This command starts the installer. On the server:

```bash
sudo bash /opt/wonk-kit-<version>/release/server/set-up-server.sh
```

The installer first checks the server. If something is not suitable, it shows a line that begins with `NOT RIGHT:` and says what to do. Then it ends with `Nothing was changed.`

If the server is suitable, the installer shows what it is going to do and asks:

```text
[?] Go on? yes or no:
```

**Only `yes` starts the installation.** Any other answer ends the installer, and nothing was changed. After you type `yes`, the installer works through ten steps of its own and names each one on the screen.

> **How to undo this step and all later ones:** [remove the factory](TAKE-DOWN.md). The command on that page also works when the installer stopped before the end.

## 5. Answer the installer's questions

The questions come in step 5 of the installer's ten steps. This table lists every question in the order it can appear. Many of them are asked only when the installer cannot find the answer by itself.

The installer shows the steps for each key right before it asks for the key, and only when the key is needed. A key that an earlier start kept, and that still works, is not asked for again. If you stop the installer, the keys you typed stay on the server in the folder `/srv/wonk-kit/keys`. Only root and the factory's own user can read them. The installer says so when it stops, and the command `take-down.sh` shreds them (see [the page on taking the factory down](TAKE-DOWN.md)).

When you paste a secret text, nothing appears on the screen. That is on purpose, so that nobody can read it there. Paste the text, then press Enter.

| The installer asks | What you give |
|---|---|
| `Bot token of your chat app, begins with xoxb-, nothing is shown` | The bot token, by the steps that the installer shows above the question |
| `App-level token of your chat app, begins with xapp-, nothing is shown` | The app-level token, by the steps that the installer shows above the question |
| `Press Enter when the app is in your channel` | Asked only when the Slack app is in no channel yet. Invite the app to your channel, then press Enter |
| `Which channel should ask the factory for work? Type its number from the list above, which shows the channels your app is in` | Asked only when the Slack app is in several channels. The installer remembers the name of the channel you choose |
| `Which of these is you? Type the number` | Asked only when several people are in the channel. The installer shows member IDs, the codes by which Slack knows people, and not names. To find yours, open your own profile in Slack, click the three dots and choose **Copy member ID** |
| `App ID of your code host app, a number that is shown on the settings page of the app` | The App ID, by the steps that the installer shows above the question |
| `Key file of your code host app, paste its whole text from the line -----BEGIN to the line -----END, nothing is shown, and it goes on by itself after the last line` | The installer shows the steps to make the key file above the question. After the last line no Enter is needed. Open the key file, whose name ends in `.pem`, in a text editor. Copy all of it, with its first and last line, and paste it |
| `Press Enter when the rights are given and accepted` | Asked only when the GitHub app lacks a right (a permission). The missing ones are listed above the question. Give them to the app at GitHub, then press Enter |
| `Press Enter when the app is installed on your test repository` | Asked only when the GitHub app is installed on no repository. The installer shows the steps to install it above the question |
| `Which repository is the first project? Type its number` | Asked only when the GitHub app is installed on several repositories |
| `Token of Claude Code, nothing is shown` | The token that `claude setup-token` printed on your own computer. The installer shows the steps above the question |

The installer tries the secret texts of the two apps at once. If one does not work, the installer asks for it again. The token of Claude Code is tried only at the very end, when the factory answers your first message.

You become the person who may approve every merge. You are also the person who may lift a failed security review, which means deciding that a change may be merged although its review failed. A person who asked for a change may approve the merge of that change too.

After the last question the installer works without you. It sets up the firewall, the rules that keep the factory's work away from the other machines on your network. It writes the settings, downloads the prepared image (the packed form of the closed-off box in which the AI works), and starts the factory.

## 6. Send a first message to the factory

At the end the installer checks each part of the factory. Then it says in which channel to write, for example `Now write a message to @factory in the channel #work`, and asks `Press Enter when you are ready to write`. Press Enter when your Slack is open. Then write this in that channel, with the name of your app in place of `factory`:

```text
@factory hello
```

The five minutes begin when you press Enter. The installer waits up to five minutes for your message, and then for the answer. The factory answers by a first run. A run is one piece of work by the AI, from your message to its answer. Each run uses a little of your Claude Code allowance, the amount of use that your subscription includes.

**You should see** on the server, as the last line:

```text
It works: the factory answered in your channel.
```

The line above it says what comes next: ask the factory for a change in your channel, and when its pull request is ready, write `merge it` in the thread of your request. The factory then shows an approval card, and the change is merged when you approve it.

During a long step, such as the installation of Docker or the taking in of the version, the installer prints a dot about every 10 seconds, so that you can see that it works.

One line above it says `not looked at: the walls from inside a run`. This is not a fault. The installer has checked that the firewall rules are in place, but it cannot test them from inside the closed-off box in which a run works. The file `NETWORK.md`, in the same folder as the installer, says how to test that yourself.

## 7. Ask for a first small change

This message asks the factory for a change that can do no harm: one more line in the README of your test project. Write it in your Slack channel:

```text
@factory Add one line to the README that says this repository is for testing. Then ask me to approve the merge.
```

**You should see:** an answer in the thread (the replies below your message), a pull request at GitHub with the change, and an approval card. An approval card is a message in Slack with an **Approve** button. Press the button, and the change is merged.

If the thread first says that the security review has not passed yet and that the card comes by itself, wait. You do not have to do anything.

A change to documentation alone, like this one, passes without a review by the AI. To see a review, ask for a small piece of code next:

```text
@factory Add a small script that prints today's date, with a test.
```

The security review starts by itself once nothing has changed in the pull request for ten minutes. Its result appears on the pull request at GitHub. The factory shows no approval card before the review has passed. If you ask for the merge while the review still waits or runs, the factory remembers your request and shows the card after the review has passed.

The factory is now ready for your own requests.

## If the installer stops before the end

The last line names the step, the reason and what to do. For example:

```text
Stopped at step 5 of 10: the chat did not answer. Look at the connection of this server to the internet. Then run the same command again.
```

Correct what the line names, then start the installer again with the command of step 4. The installer has kept your answers and secret texts. It asks only for what is missing and does only the work that is left.

| What you see | What to do |
|---|---|
| `NOT TRIED: this server has Ubuntu ...` | This is a warning, and the installer continues. The installer was written for Ubuntu 26.04 and has been tried on a real server with 26.10. It shows this line for every version other than 26.04, also for 26.10 |
| `NOT TRIED: several runs at once on a server with 8 GB of memory. They need 16 GB` | This is a warning, and the installer continues. The line shows the memory of your server. After the set-up the factory works on one request at a time. Do not change that on a small server |
| `NOT RIGHT: this server has 3 GB of memory, and at least 4 GB are needed` | Give the server more memory, or use a larger server |
| `NOT RIGHT: the user number ... belongs to somebody else here` | Linux gives each user a number, and another user of this server has the number that the factory needs. Use a new server, where only the first user exists |
| `NOT RIGHT: /etc/docker/daemon.json is there and this installer did not write it` | Docker, the program that runs the closed-off boxes, was set up on this server before. Use a server that is used for nothing else |
| The question `User name for fetching versions, only Enter when you were given none` | Testers do not normally see this question. The installer asks it when it could not download the image without a key, which also happens when the place that holds the image did not answer. Press Enter. If the installer then stops at step 9, start it again a little later |
| `DOES NOT WORK: the connection to the chat` | See [the last part of the page about the chat app](CHAT-APP.md#if-something-does-not-work) |
| `DOES NOT WORK: an answer in your channel. No message of yours was seen by the factory.` | Start the installer again. When it asks you to write, write in the channel the factory was set up for, and begin the message with `@` and the name of your app |
| `DOES NOT WORK: an answer in your channel. The run did not end well.` | The most likely cause is the token of Claude Code. See the next paragraph |

**ONLY IF the first run did not end well:** make a new token with `claude setup-token` on your own computer, then start the installer again with the command of step 4. It asks for the token of Claude Code once more, and for nothing else. Then it restarts the factory, so that the factory uses the new token, and asks you to write in your channel again.

### Give the factory a new key of the coding AI

**ONLY IF the token worked before and has expired, if you revoked it, or if the line says `No end of the run was seen.`:** the installer keeps the old token and does not ask for a new one by itself. Do these three things:

1. Make a new token with `claude setup-token` on your own computer.
2. Delete the old token from the file that holds the factory's secret texts. On the server:

   ```bash
   sudo sed -i '/^CLAUDE_CODE_OAUTH_TOKEN=/d' /srv/wonk-kit/keys/factory.env
   ```

3. Start the installer again with the command of step 4. It asks for the token alone and restarts the factory. Work that the factory is doing at that moment is cut off.

If the installer has seen an answer from the factory before, it does not ask you to write again. In that case, write `@factory hello` in your channel yourself, to see that the factory answers.

If that does not help, [remove the factory](TAKE-DOWN.md) and set it up again.

### Check the factory at any time

Run the installer with the word `check` at the end. This changes nothing. On the server:

```bash
sudo bash /opt/wonk-kit-<version>/release/server/set-up-server.sh check
```

**You should see:** `Everything that was looked at works.`

If you cannot solve a problem, [report it to us](../../docs/REPORTING.md). Please also report a step that was hard to follow.

## Switch the factory off for a while

This command stops the factory and keeps it from starting again when the server restarts. The factory's records, settings and keys stay on the server. Work that the factory is doing at that moment is cut off. On the server:

```bash
sudo systemctl disable --now wonk-kit-factory.service
```

> **How to undo this:** `sudo systemctl enable --now wonk-kit-factory.service` starts the factory again.

## Optional services you can enable

The factory has two more services. Both are switched off after the set-up, and the installer does not ask about them.

- **The Tester.** A second AI checks a change against your request. It never sees how the change was made.
- **The watch on your main branch.** The main branch is the main copy of your project's code. When an alert says that a build of it failed (a build turns the code into a working program and tests it), the factory looks for the cause.

Each service uses more of your Claude Code allowance. The steps to enable them are not on this page yet. Use the factory without them first, and [tell us](../../docs/REPORTING.md) if you want one.

## Update to a later version

An update takes two commands. The first downloads the newest version into a folder of its own beside the old one. On the server:

```bash
curl -fsSL https://github.com/LucidWonk/wonk-kits-releases/releases/latest/download/wonk-kit.tar.gz | sudo tar -xz -C /opt
```

The second replaces the running version with the new one. Put the number of the **new** version in place of `<version>`. On the server:

```bash
sudo bash /opt/wonk-kit-<version>/release/server/set-up-server.sh update
```

The update asks you nothing. Work that the factory is doing gets up to ten minutes to end. Work that still runs after that is cut off.

**You should see,** as the last line, with the number of the new version:

```text
Version 0.3.0 runs now. Your settings, keys, records and own modules are as they were.
```

From then on, use the folder of the new version for the `check` command and for removing the factory. You may delete the folder of the old version.

**What an update keeps:** your settings, your records, your keys, your logs and your own modules (parts of the factory that you wrote yourself). An update replaces the factory's own program files, which are in `/srv/wonk-kit/app`, so keep no files of yours there.

**An update first checks whether the new version works with your factory.** If it does not, nothing is changed, and the last line says why. For example:

```text
Nothing was changed. Your module discord does not fit version 0.3.0: it lacks channels.update. Your factory goes on with 0.2.0.
```

**ONLY IF the last line says that the version did not start well:** the installer has put the old program files back. The same line says whether your factory continues with the old version. The records are not put back to their earlier state, and we have not tested for every version whether an older version can read what a newer one wrote. [Tell us](../../docs/REPORTING.md) when you see this line.

> **How to undo an update:** there is no command that returns to an older version after a successful update.

## Your own modules

A module is a separate part of the factory, for example the part that talks to Slack. You can write a module of your own. You do not need one to use the factory. These are the facts a person needs who writes one:

- **Where your module goes:** into the folder `/srv/wonk-kit/own-modules`. Your settings file, `/srv/wonk-kit/settings.json`, names that folder. No update writes there.
- **What its description file needs:** the file `module.json` says how the module is started. It needs two more fields: `standard`, the standard for messages that the module follows, and `actions`, a list of the names of its actions. An update reads both to see whether the module still works with the new version. It only reads them and does not try the module.
- **What happens when you remove the factory:** your modules are deleted with everything else.

**Not possible yet:**

- A loop with code of its own. A loop is work that the factory starts by itself when something happens. Today you can add modules and routines. A routine is a task on a schedule that you describe in your channel and approve once.
- Two chat services at once. The factory uses one.
