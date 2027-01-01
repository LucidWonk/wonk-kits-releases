# Report a problem or an idea

This page is for a person who uses or sets up a Wonk Kits factory and wants to tell its makers about a problem, an idea or a question. You are among the first people to run a factory of your own, so your report helps us find what does not work yet. It does not have to be well written. Say what you did, what you saw and what you expected.

**Here are the steps:**

1. **Know what to leave out.** Everybody can read your report, so some things must not be in it.
2. **Choose a form.** There is one form for each kind of report.
3. **Add the version.** One or two commands show which version of the factory you have.
4. **Add what you saw.** You copy the few lines from the server that show the problem.

You write the report as an issue at GitHub, the website where the factory is published. An issue is a public note about a fault, an idea or a question. You need a GitHub account to write one.

**ONLY IF you found a security weakness:** do not write a report. Go to [If you find a security weakness](#if-you-find-a-security-weakness).

## 1. Know what to leave out

**Anyone can read an issue,** also people you do not know and people without an account. If you edit an issue later, its older text can still be read. Never put these into one:

- A key, a token (a secret text with which a program signs in) or a password, also not a part of one.
- Any file from `/srv/wonk-kit/keys`, and your `.pem` file, the key file of your GitHub app.
- Your whole settings file. It holds no key, but it names your Slack channel, your project and you. The same is true for the file with your answers to the installer, `/root/wonk-kit-set-up/answers`. Copy only the setting that the problem is about.
- A whole log. A log is a file in which a program writes what it does. Copy only the few lines around the fault, and read each one first. The logs in `/srv/wonk-kit/data/logs` are private, because they can contain your code and your messages.
- Your server's name and address.
- Private code, and names or messages of other people.
- A picture of your screen that shows any of these.

Put a made-up name in place of a real one, for example `my-server`, `my-project` or `person A`. Use the same made-up name each time.

**ONLY IF you have pasted a key by mistake:** cancel the key at once at the service where you made it, and make a new one. Then remove it from the issue. Removing it from the issue is not enough, because others may have read it already.

## 2. Choose a form

In your browser, open `https://github.com/LucidWonk/wonk-kits-releases/releases`, the address from which you downloaded the factory. Choose **Issues**, then **New issue**, and then one form.

| You want to say | Form |
|---|---|
| The factory runs, and it did something wrong or did nothing | Bug |
| The factory should do something it does not do yet | Feature idea |
| A step of setting up, updating or removing the factory failed or was not clear | Set-up problem |
| You want to know something | Question |

Write one issue for each matter. If you are not sure which form fits, use "Question". If you solved a problem by yourself, please report it too. The page you followed may need a correction for the next reader.

## 3. Add the version

The version tells us exactly which program you have. The commands below show it. `sudo` in front of a command runs it with the rights of an administrator.

**If the factory runs,** these two commands show the version and the commit (the code that names one exact state of the program). On the server:

```bash
sudo grep '^version=' /root/wonk-kit-set-up/answers | tail -n 1
sudo cat /srv/wonk-kit/deployed-commit
```

**If the set-up did not reach its end,** this command shows both. Put the number of the version you downloaded in place of `<version>`. On the server:

```bash
grep -E '^(version|commit)=' /opt/wonk-kit-<version>/published-version.conf
```

Copy the two lines into the form. They are not secret.

## 4. Add what you saw

**If the problem came up while setting up:** copy the last lines that the installer (the program that sets up the factory) showed on your screen. The most useful ones begin with `Stopped at step`, `NOT RIGHT:` or `DOES NOT WORK:`. If an update was refused, copy its last line.

The installer also starts other programs, and it writes their messages into its log, `/root/wonk-kit-set-up/log`. This command shows the end of that log. On the server:

```bash
sudo tail -n 40 /root/wonk-kit-set-up/log
```

The installer writes no key into this log. The log can still contain the names of your server and your project, so read the lines before you copy them.

**If the problem came up while the factory was running:** let the installer check every part of the factory. This command changes nothing. On the server:

```bash
sudo bash /opt/wonk-kit-<version>/release/server/set-up-server.sh check
```

Copy the lines that begin with `DOES NOT WORK:`. If you can, add the last lines of the factory's own log. This command shows them:

```bash
sudo journalctl -u wonk-kit-factory.service --no-pager -n 40
```

Say also when the problem happened, with your time zone, so that we can find the right lines.

## What happens to your report

1. A person reads your report. Nothing is done with it before that.
2. The person accepts it, asks you something, or says why it is not accepted. You find the answer on the issue.
3. An accepted report may be given to a factory as work, with a link to your issue. That change goes through checks, a review and a person's approval, like every other change.
4. When a published version contains the change, the issue says so and is closed. The set-up page shows how to [update to a later version](../release/server/SETUP.md#update-to-a-later-version).

We do not promise a time for an answer.

**ONLY IF you want the factory to do nothing while you wait:** [switch the factory off for a while](../release/server/SETUP.md#switch-the-factory-off-for-a-while). Your records and keys stay on the server.

## If you find a security weakness

A security weakness is a fault that somebody could misuse, for example to read private code. Do not describe it in an issue, because anyone could read it before it is repaired. Tell the person who invited you, in private, in the same way they invited you.

**ONLY IF you cannot reach that person:** open a "Question" that says only that you have a security matter and want to be contacted. Do not write what the weakness is or where it is.
