# Set up your own factory

This page is for a person who wants to install Wonk Kits on a server of their own and try it for the first time. Wonk Kits is a software factory: a program that takes your requests in a Slack channel, has a coding AI make the change in your project, checks the change, and asks for your approval before the change becomes part of your project.

**Here are the steps to get started:**

1. **Get these ready.** You need a server, a small test project at GitHub, an app in Slack, an app at GitHub, and Claude Code installed on your own computer. No key has to be ready yet. This step takes the longest. You do most of it in your browser.
2. **Check the server.** Five commands show whether the server is fit for the factory.
3. **Download the factory.** One command downloads the factory to the server and unpacks it.
4. **Start the installer.** The installer is a program that sets up the server for you. You start it with one command.
5. **Answer the installer's questions.** The installer asks for the keys. Before each key it shows what the key is for and the steps to get it.
6. **Send a first message to the factory.** You write one message in your Slack channel, and the installer checks that the factory answers.
7. **Ask for a first small change.** You ask the factory to change one line in your test project, and you approve the change.

You write no code. The factory is downloaded as a finished program, so nothing has to be built on your server.

The installer changes nothing until you agree. It first shows what it is going to do, and it starts only when you type `yes`. If the installer stops before the end, you run the same command again and it continues from the step where it stopped. If you want to remove the factory from the server later, [one command removes it](TAKE-DOWN.md).

## 1. Get these ready

Have everything in this list before you start the installer. You make the two apps yourself, and you need Claude Code on your own computer. You do not need any key yet. The installer shows the steps for each key at the moment it asks for the key. The keys are secret: the two tokens of the Slack app, the key file of the GitHub app and the token of Claude Code. A token is a long text that a program uses to sign in, as a person uses a password. Keep each secret text in your password manager until you paste it into the installer, and never put it in a chat, an issue or a file of a repository.

| What | How you get it | What the installer asks for |
|---|---|---|
| **A server** that is used for nothing else | See the list "The server" below | Nothing |
| **A test project** at GitHub, the website where your code is kept | Make a small repository in your GitHub account. A repository is the place that holds the code of one project. It needs a README (a file that describes the project) and **no open pull requests**. A pull request is a proposed change that waits for approval | Nothing. The installer finds the repository by itself |
| **The chat app** in Slack, through which you and the factory write to each other | Follow the page [Make the chat app](CHAT-APP.md) | Nothing yet. The installer shows the steps for the bot token and the app-level token when it asks for them |
| **A private channel** in Slack with only you and the app in it. A channel is a shared conversation, and only invited people can see a private one | The last step of the page [Make the chat app](CHAT-APP.md). The installer asks you to invite the app when it is time | Nothing. The installer finds the channel by itself |
| **The code host app** at GitHub, with which the factory signs in to your test project | Follow the page [Make the code host app](CODE-HOST-APP.md) | Nothing yet. The installer shows the steps for the App ID and the key file when it asks for them |
| **Claude Code**, the coding AI that does the work, installed on your own computer | Follow the page `https://code.claude.com/docs/en/authentication` | Nothing yet. The installer shows the step that makes its token when it asks for it |

When the installer asks for the token of Claude Code, it shows the command `claude setup-token`, which you run on your own computer and not on the server. The command opens a page in your browser for you to confirm, then prints the token once. The installer takes this kind of token only. It does not ask for an API key, which is the other way to pay for Claude Code.

**The server:**

- The server needs Ubuntu Server on a 64-bit Intel or AMD processor (`x86_64`). The installer was written for version 26.04 LTS, and it has been tried on a real server with version 26.10. A virtual server is fine.
- Recommended: 8 processors, 16 GB of memory, 60 GB of disk. With less than 4 GB of memory, or less than 20 GB of free disk, the installer refuses. With less than 16 GB of memory it warns you and continues.
- You need a user name on the server that may use `sudo`. `sudo` in front of a command runs that command with the rights of an administrator.
- The server must be able to reach the internet. Nothing has to reach the server from outside, except your own sign-in.

**Know this before you continue:**

- Every request and every review uses your account of Claude Code, and may cost money.
- Everybody in the Slack channel you choose can start work. Begin with only yourself in it.
- The token of Claude Code can be stolen through the AI. The AI holds the token while it works, and it can reach any public website. A message in the channel, or a text that the AI reads in your project, could mislead it into sending the token to a stranger. A repair is planned. Until then, use a small test project, and give the factory only repositories whose issues (notes about faults and tasks) and files you trust. When you stop using the factory, or when anything looks wrong, revoke the token in your Claude account, which means that it stops working.
- Every pull request of your test project gets a security review: an AI reads the change and looks for security problems. No setting switches the review off, and the factory does not offer to merge a change (make it part of the project's main code) before the review has passed. Pull requests that are already open are reviewed too. That is why the test project should have none.

## 2. Check the server

These five commands only show facts about the server: its system, its processor, its memory, its free disk and whether its clock is kept right. The installer refuses when the clock is not kept right.

On the server:

```bash
grep PRETTY_NAME /etc/os-release
uname -m
free -h
df -h /
timedatectl show -p NTPSynchronized
```

**You should see:** Ubuntu 26.04 or 26.10, `x86_64`, the memory in the line `Mem:` (a server shows a little less than it was given), at least 20 GB of disk available, and `NTPSynchronized=yes`.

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

**ONLY IF the token worked before and has expired, or the line says `No end of the run was seen.`:** the installer keeps the old token and does not ask for a new one by itself. Do these three things:

1. Make a new token with `claude setup-token` on your own computer.
2. Delete the old token from the file that holds the factory's secret texts. On the server:

   ```bash
   sudo sed -i '/^CLAUDE_CODE_OAUTH_TOKEN=/d' /srv/wonk-kit/keys/factory.env
   ```

3. Start the installer again with the command of step 4. It asks for the token alone and restarts the factory. Work that the factory is doing at that moment is cut off.

If the installer has seen an answer from the factory before, it does not ask you to write again. In that case, write `@factory hello` in your channel yourself, to see that the factory answers.

If that does not help, [remove the factory](TAKE-DOWN.md) and set it up again.

**To check the factory at any time,** run the installer with the word `check` at the end. This changes nothing. On the server:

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
