# Make the code host app

This page is for a person who is setting up a Wonk Kits factory and needs the GitHub app that the factory works through. The factory is a program on your own server that makes changes in your project. GitHub is the website where the code of your project is kept, which this page calls the code host. With an app of its own at GitHub, the factory can propose changes in the projects you choose, and it can reach no others. You make this app yourself, in your browser, and it belongs to you.

You need a GitHub account and a small test repository in it. A repository is the place that holds the code of one project. Yours needs a README (a file that describes the project) and no open pull requests. A pull request is a proposed change that waits for approval.

**Here are the steps:**

1. **Create the app.** You fill in a form at GitHub and choose what the app may do.
2. **Write down the App ID.** This is the number of your app. It is not secret.
3. **Create the key file.** This is a secret file with which the factory signs in as your app.
4. **Install the app on your test repository.** This gives the app access to that one project.

The installer, the program that sets up the factory on your server, asks for the App ID and for the text of the key file.

## 1. Create the app

In your browser, on GitHub:

1. Click your picture, then **Settings**, **Developer settings**, **GitHub Apps**, **New GitHub App**. If the repository belongs to an organisation, begin at the settings of the organisation.
2. **GitHub App name:** type any name that nobody else uses, for example `<your name>-factory`.
3. **Homepage URL:** type any web address of yours. GitHub asks for one, but the factory does not use it.
4. **Webhook:** remove the tick from **Active**. A webhook is a message that GitHub sends to a server. The factory asks GitHub by itself, so GitHub does not have to reach your server.
5. **Repository permissions:** these say what the app may do in a repository. Set these seven, and nothing else:

   | Permission | Access | What the factory does with it |
   |---|---|---|
   | Contents | **Read and write** | Copies the project, and uploads its changes on a branch (a separate copy of the code in which a change is prepared) |
   | Pull requests | **Read and write** | Opens and updates pull requests |
   | Issues | **Read and write** | Reads issues (notes about faults and tasks in a project). Writes the less serious findings of a review as issues when a change is merged, which means made part of the project |
   | Commit statuses | **Read and write** | Shows the result of the security review on the change |
   | Checks | Read-only | Sees whether your project's build passed. A build turns the code into a working program and tests it |
   | Actions | Read-only | Reads why a build failed. The factory never starts or stops a build with it |
   | Metadata | Read-only | GitHub sets this one itself |

   Choose no organisation permissions, no account permissions and no events.
6. **Where can this GitHub App be installed?** Choose **Only on this account**.
7. Choose **Create GitHub App**.

**You should see:** the page of your new app. Steps 2, 3 and 4 begin on this page.

> **How to undo this step:** on the app's page, choose **Advanced**, then **Delete GitHub App**. The app's key stops working at once.

## 2. Write down the App ID

The App ID tells GitHub which app is signing in. On the app's page, under **About**, find the **App ID** and write the number down.

## 3. Create the key file

The key file proves to GitHub that the factory may act as your app. Anyone who has this file can act as your app, so protect it like a password.

1. On the app's page, under **Private keys**, choose **Generate a private key**.
2. Your browser downloads one file whose name ends in `.pem`.
3. Leave the file on your own computer. You do not copy it to the server. The installer asks for the text in the file, and you paste that text.

When the factory works, delete the file from your downloads folder, or keep it in your password manager.

## 4. Install the app on your test repository

The app can reach a repository only after you install it there.

1. On the app's page, choose **Install App**, then **Install** beside your account.
2. Choose **Only select repositories** and pick only your test repository.
3. Choose **Install**.

**You should see:** your test repository in the list of repositories that the app may use.

> **How to undo this step:** on the same page, choose **Uninstall**.

The GitHub part is now done. Go back to [the set-up page](SETUP.md).

## If something does not work

These lines are shown by the installer on your server.

| What you see | What to do |
|---|---|
| `The code host refused this app and key file.` | The App ID and the key file do not belong together, or the key was deleted at GitHub. Check the number, or create a new key file |
| `That is not a whole key file.` | Paste all of the text in the file, from the line that begins `-----BEGIN` to the line that begins `-----END` |
| `The app lacks rights:` and a list | A right is a permission. On the app's page, under **Permissions & events**, set the permissions in the list and save. Then press Enter in the installer |
| `The installation of the app lacks rights:` and a list | GitHub asks you to accept changed permissions. At GitHub, open **Settings**, then **Applications**, open the app there and accept them. Then press Enter in the installer |
| `The app is installed on no repository yet.` | Install the app, as step 4 of this page shows. Then press Enter in the installer |

## Optional: add a rule that protects your main branch

The factory merges a change only after a person has approved it. GitHub does not know about that approval. A person or a program that may write to the repository could still merge a change at GitHub without it. This includes the coding AI that does the factory's work. While it works, it holds a sign-in to your repository that may write code and pull requests, and GitHub lets such a sign-in merge. The factory never tells the AI to do that, but a text that the AI reads, such as an issue, could mislead it.

You can make this gap smaller with a branch rule, a setting at GitHub that says what must be true before a change may enter a branch. Make a rule for the main branch, the main copy of your project's code. The rule must require a pull request, and it must require the check `wonk-kits/security-review`, which is the result of the factory's security review. On a private repository this may need a paid GitHub plan.

- **What the rule gives you:** nothing can be written to the main branch directly, and a change can be merged only after the security review shows as passed.
- **What the rule does not give you:** GitHub still does not ask for your approval. After the review has passed, a person or a program that may write to the repository, and also a misled AI, could merge the change without it.

The full repair is planned: a separate sign-in that is used only for merging, and a rule that only this sign-in may update the main branch. Until then, use a small test repository whose issues and files you trust.
