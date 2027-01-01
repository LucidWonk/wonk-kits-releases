# Remove the factory from your server

This page is for a person who has set up a Wonk Kits factory on their server and wants to remove it. Your code is not affected: your repositories (the places at GitHub that hold your projects), and every change that was merged into them, stay at GitHub.

**ONLY IF you want to stop the factory for some time and use it again later:** do not follow this page. [Switch the factory off for a while](SETUP.md#switch-the-factory-off-for-a-while) instead.

**Here are the steps:**

1. **Let work in progress end, and copy what you want to keep.** Unfinished work is lost when you remove the factory.
2. **Remove the factory.** One command removes it from the server and keeps its records.
3. **Cancel the keys.** You make the factory's sign-in keys invalid at Slack, GitHub and Claude Code.
4. **Delete what is left.** You can also delete the downloaded files, the records and the server. This step is optional.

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
2. **The key file of the GitHub app** (the secret file with which the factory signed in to GitHub). At GitHub, open the app's page, choose **Advanced**, and choose **Delete GitHub App**. If you want to keep the app, delete only the key, under **Private keys**. Then delete the `.pem` file on your own computer.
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

**ONLY IF you rented the server for the factory alone:** delete the server at your hosting service, with its disks and copies. A server that is switched off can still cost money.

Thank you for trying Wonk Kits. If a problem made you stop, please [tell us about it](../../docs/REPORTING.md).
