# Wonk Kits

Wonk Kits is a software factory that you install on your own Ubuntu server. You say what you want in a chat channel. The factory makes the change in your project with a coding AI, tests it, has it reviewed for security, and makes it part of your project only after a person approves it.

This is an early version for invited friends and family. On this page you download the factory and report problems.

## Read these pages first

Read them in this order. The same pages are in the archive, the file you download.

1. [Find a hosting solution](docs/COSTS-AND-NEEDS.md): what you need, what you pay for, and what makes the costs grow.
2. [Set up your own factory](release/server/SETUP.md): the installation, step by step. In its first step you make two apps. [Make the chat app](release/server/CHAT-APP.md) shows the one in Slack, and [Make the code host app](release/server/CODE-HOST-APP.md) shows the one at GitHub.
3. [Remove the factory from your server](release/server/TAKE-DOWN.md): how to stop using it.

## The two commands that install the factory

Run these on your server after you have made the accounts and apps that the set-up page lists. The first command downloads the newest version and unpacks it into a folder. You need no key for the download. The second command starts the installer, the program that sets up the server. It first shows what it is going to do, and it changes nothing until you type `yes`.

In the second command, put the version number from the name of that folder in place of `<version>`:

```bash
curl -fsSL https://github.com/LucidWonk/wonk-kits-releases/releases/latest/download/wonk-kit.tar.gz | sudo tar -xz -C /opt
sudo bash /opt/wonk-kit-<version>/release/server/set-up-server.sh
```

If you have a factory already, do not run the second command as it stands here. Follow [Update to a later version](release/server/SETUP.md#update-to-a-later-version) instead.

## Report a problem or an idea

Choose **Issues** at the top of this page, then **New issue**, and one of the four forms. An issue is a public note about a fault, an idea or a question. **Anyone can read what you write there.** Never paste a key, a token (a secret text with which a program signs in), private code or your settings file. [Report a problem or an idea](docs/REPORTING.md) says what helps us and what to leave out.

Do not describe a security weakness in an issue. Tell it in private to the person who invited you.

The [licence](LICENSE) says on what terms you may use Wonk Kits.
