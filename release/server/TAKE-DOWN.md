# Remove the factory from your server

This page is for a person who has set up a Wonk Kits factory on their server and wants to remove it. Your code is not affected: your repositories (the places at GitHub that hold your projects), and every change that was merged into them, stay at GitHub.

**You can follow this page in two ways:**

- **With an AI assistant on your own computer,** such as Claude Code, Claude Desktop or the desktop app of another AI. It leads you, and you type the commands that delete something yourself. Give it this page and write: `Read this page and do its steps with me, one at a time. Follow its part for AI assistants exactly.` An assistant that can only chat works too: paste the whole page into it, and it tells you what to press and type.
- **By hand.** Do the same steps yourself, in the order in which they stand here. You can skip the part for AI assistants.

**Never give a key to an AI assistant.** Do not paste a token, a password or a key file into the conversation with it. You cancel the keys yourself in step 3, and you do not have to copy any of them.

**ONLY IF you want to stop the factory for some time and use it again later:** do not follow this page. [Switch the factory off for a while](SETUP.md#switch-the-factory-off-for-a-while) instead.

**Here are the steps:**

1. **Let work in progress end, and copy what you want to keep.** Unfinished work is lost when you remove the factory.
2. **Remove the factory.** One command removes it from the server and keeps its records.
3. **Cancel the keys.** You make the factory's sign-in keys invalid at Slack, GitHub and Claude Code.
4. **Delete what is left.** You can also delete the downloaded files, the records and the server. This step is optional.

## Your choices

| Question | What we recommend |
|---|---|
| **Do you want to remove the factory, or only switch it off for a while?** | Switch it off if you may use it again |
| **Is the factory still working on something?** You can wait for it or stop it | Wait until it is done |
| **Do you want to keep something?** This can be lines from the log for a report, or modules of your own | Copy it before step 2. After that it is gone |
| **Which version do you use?** Its number is in the name of the folder `/opt/wonk-kit-<version>` | The newest one, if there are several |
| **Do you want to delete the two apps, or keep them?** | Delete both. That cancels their keys at once |
| **Do you want to delete the downloaded folder, the records, and the server?** | Keep the records until you are sure that you do not need them. Delete the server only if it was rented for the factory alone |

## If you are an AI assistant helping with this page

The person who gave you this page wants your help with it. This part is for you. The set-up page, `SETUP.md`, stands in the same folder. It holds the part "Switch the factory off for a while".

**The end result:** the factory is gone from the server, its keys no longer work, and everything the person wanted to keep is kept.

**How to work:**

- First ask the first question under "Your choices". If the person only wants to switch the factory off, do not go on with this page.
- Ask each of the other questions when its step comes, and give the recommendation with it.
- Do one numbered step at a time. Go on only when the person has confirmed what they see.
- **Commands:** take one command at a time. Say what it does and on which machine it works: on the server, or on the person's own computer. Put the real values in place of the words in `< >`. If you can run commands, ask before each one, and run it only after a yes. A command for the server goes over `ssh` from the person's computer. If you cannot run commands, ask the person to type it in a terminal and to tell you what came out.
- **Passwords:** never type a password and never ask for one. Where `ssh` or `sudo` asks for a password, give the person the exact command, and wait while they run it in their own terminal window. Do not change how the server signs people in to get round this.
- **What may be pasted to you:** the removal command shows no key. Lines from the log or the records can hold private text of the person, so they need not paste those.
- If a page or an answer differs from these steps in a way that changes the result, say what you see and ask. Do not guess.
- **When a step fails:** say what you saw. Look for it in the step itself and follow what stands there. If it is not there, stop and say so. Do not make up a command to repair it. The page `REPORTING.md` in the folder `docs` says how to report a problem.

**What you must not do:**

- Do not run a command of step 2 or step 4, also when you can run commands. They delete things that cannot be brought back. The person types them in their own terminal, and the person types the name of the server.
- Do not create, show, read, copy, store or type a token, a key file, a password or any other secret text.
- Do not look at the screen, the clipboard or the person's terminal window while a key is shown or pasted there, and do not search the person's computer for keys.
- Do not open, read, copy or move a file whose name ends in `.pem`. The browser saves the key file of the GitHub app under such a name, mostly in the folder for downloads. The person deletes it in step 3.
- Do not delete an app, a key, a branch, a pull request or a server, and do not revoke a token. Tell the person where to press.
- Do not sign in for the person, and do not confirm a sign-in or a code.
- Do not delete or change anything that no step names.

Where a step needs one of these, stop, tell the person exactly what to press or type, and wait until they say that it is done.

**At the end,** tell the person what was removed, where the records are, and which keys are cancelled. If the server was rented for the factory alone, say that it is still there until they delete it.

## What is removed and what stays

| Removed from the server | Stays |
|---|---|
| The factory's program, its service (the entry that starts the program with the server), its settings and **your own modules**, the parts of the factory that you wrote yourself | **The records** of the factory's work. They are moved to a folder that only the administrator can open |
| The containers (the closed-off boxes in which the AI worked), their networks and their images (the packed forms that containers start from) | **Docker and Node**, two programs that the factory needed |
| The firewall rules made for the containers | Everything else on the server |
| The files with the keys, which are overwritten and then deleted | Every folder you unpacked, `/opt/wonk-kit-<version>` |
| The two users the installer made, and their folders | At GitHub: your code, and the factory's branches and pull requests (its proposed changes) |
| The installer's answers and its log, the file in which it wrote what it did | In Slack: what was written in the channel |

## 1. Let work in progress end, and copy what you want to keep

Work that the factory is doing when you remove it is cut off. Whatever it had not yet uploaded to GitHub is lost. Look in your Slack channel whether the factory is still working. If you do not want to wait, write `@factory stop` in the thread of the request, with the name of your app in place of `factory`. That ends the work on that request.

**ONLY IF you want to report a problem:** first copy the lines you need from the installer's log, because the log is deleted. The page [Report a problem or an idea](../../docs/REPORTING.md) says where the log is.

**ONLY IF you wrote a module of your own:** copy it first, because your modules are deleted. This command copies them to the administrator's folder. On the server:

```bash
sudo cp -a /srv/wonk-kit/own-modules /root/
```

## 2. Remove the factory

**DESTRUCTIVE. The factory, its settings, its keys and your own modules cannot be brought back.** To have a factory again, you would set it up again.

This command starts the removal. `sudo` runs it with the rights of an administrator. Put the number of the version you use in place of `<version>`. On the server:

```bash
sudo bash /opt/wonk-kit-<version>/release/server/take-down.sh
```

The command first shows the name of the server, what will be removed and what will stay. Then it asks:

```text
[?] Type server-1 to take the factory down:
```

The question itself names the server (here `server-1`, as an example). Type that name exactly. If you type anything else, the command ends with `That is not the name of this server.` and `Nothing was changed.`

**You should see,** as the last line, with the day and time in the name:

```text
The factory is gone from this server. Its records are in /root/wonk-kit-records-<day>-<time>.
```

**ONLY IF the command stops before that line:** the line that begins with `Stopped:` says why, and what to do. Do that, then run the same command again. It continues with what is left.

> **How to undo this step:** until you have typed the name of the server, nothing is changed. After that, the removal cannot be undone.

## 3. Cancel the keys

The factory signed in to other services with keys. The files with these keys are gone from the server, but the keys themselves still work until you cancel them at each service. In your browser:

1. **The two tokens of the Slack app** (the secret texts with which the factory signed in to Slack). Open `https://api.slack.com/apps`, open the app, choose **Basic Information**, and choose **Delete App**. That cancels both.
2. **The key file of the GitHub app** (the secret file with which the factory signed in to GitHub). At GitHub, open the app's page, choose **Advanced**, and choose **Delete GitHub App**. If you want to keep the app, delete only the key, under **Credentials**, in the part **Key pairs**. Then delete the `.pem` file on your own computer.
3. **The token of Claude Code**, the coding AI. Revoke it in your Claude account.

The removal command also names a key for fetching versions. Testers download the factory without a key, so you have nothing to cancel there.

## 4. Delete what is left

Each of these is optional.

**The folder you unpacked.** The removal command leaves it on the server. This command deletes it. Run it once for each version you downloaded. On the server:

```bash
sudo rm -rf /opt/wonk-kit-<version>
```

**The records.** **DESTRUCTIVE, they cannot be brought back.** The records are private, because they can contain your code and your messages. This command deletes them. Use the name of the folder that the removal command showed in its last line. On the server:

```bash
sudo rm -rf /root/wonk-kit-records-<day>-<time>
```

**At GitHub.** Close the factory's open pull requests and delete its branches (the separate copies of the code in which it prepared changes). If you made a branch rule that requires the factory's security review, delete that rule too, because the factory no longer gives that result.

**ONLY IF you rented the server for the factory alone:** delete the server at your hosting service, with its disks and copies. Switching it off is not enough, because the hosting service usually charges for a server until it is deleted.

Thank you for trying Wonk Kits. If a problem made you stop, please [tell us about it](../../docs/REPORTING.md).
