# Make the code host app at GitHub

This page is for a person who is setting up a Wonk Kits factory and needs the GitHub app that the factory works through. The factory is a program on your own server that makes changes in your project. GitHub is the website where the code of your project is kept, which this page calls the code host. With an app of its own at GitHub, the factory can propose changes in the projects you choose, and it can reach no others. You make this app yourself, in your browser, and it belongs to you.

GitHub is the one code host that Wonk Kits supports today. Pages for other code hosts will stand beside this one later.

You need a GitHub account and a small test repository in it. A repository is the place that holds the code of one project. Yours must hold at least one file, for example a README (a file that describes the project), and should have no open pull requests. A pull request is a proposed change that waits for approval.

**You can follow this page in two ways:**

- **With an AI assistant on your own computer,** such as Claude Code, Claude Desktop or the desktop app of another AI. If it already leads you through [the set-up page](SETUP.md), it opens this page by itself. To use this page alone, give it this page and write: `Read this page and do its steps with me, one at a time. Follow its part for AI assistants exactly.` An assistant that can only chat works too: paste the whole page into it, and it tells you what to press and type.
- **By hand.** Do the same steps yourself, in the order in which they stand here. You can skip the part for AI assistants.

**Here are the steps:**

1. **Create the app.** You fill in a form at GitHub and choose what the app may do.

The factory also needs three things that you do not do on this page: the App ID (the number of your app), a key file (a secret file with which the factory signs in as your app) and the installing of the app on your test repository. The installer, the program that sets up the factory on your server, asks for them later. The installer shows the steps for each of them at the moment it asks for it. The part [The keys you will need later](#the-keys-you-will-need-later-and-where-each-one-is) says where each one is.

**Never give a key to an AI assistant.** Do not paste a token, a password or a key file into the conversation with it, and do not put one into a chat, an issue or a file of a repository. You copy each key yourself, from the page that shows it straight into the installer.

## Your choices

Decide these before you begin. Everything else on this page is fixed.

| Question | What we recommend |
|---|---|
| **Which test repository will the factory work in first?** You do not type it into the form, but it decides the next answer | A small repository made for testing, with a README and no open pull requests. There is no standard answer, so this one must come from you |
| **Which account does the app belong to?** It can be your own account or an organization, which is an account at GitHub that several people share | The account that holds the test repository. In an organization you must be an owner, or have the right to manage its apps |
| **What is the app called?** The name must be one that nobody else at GitHub uses, with at most 34 characters | `<your name>-factory`, with your own name in front |
| **Which web address goes into the form as the homepage?** GitHub asks for one, but the factory does not use it | The address of your own page at GitHub, `https://github.com/<your user name>` |

## If you are an AI assistant helping with this page

The person who gave you this page wants your help with it. This part is for you. This page is one step of the set-up page, `SETUP.md`, which stands in the same folder. If you lead the person through that page already, ask here only what they have not answered yet, and go back to it at the end.

**The end result:** one GitHub app, in the account the person named, with the settings of step 1. Nothing more. The app is created, but it has no key file yet and is not yet installed on a repository.

**How to work:**

- First ask the person the questions under "Your choices", one in each message, and give the recommendation with it. Wait for the answer before you ask the next. Do not choose an account for the person, even if only one is shown.
- Then repeat the choices in one short message, together with what you are going to make: the app with its name, the account and the seven permissions. Ask once whether you may begin.
- **One yes for each step, not for each click.** Before a step, tell the person in a few lines what you are going to do in it from beginning to end: what will be made, with which names and where, and what you will leave to them. Ask once whether you may do it. After the yes, carry the whole step out without asking again. Then say what you did and what the person should see. Stop inside a step only for something on the list "What you must not do", or when what you find would change the result the person agreed to. A button or a page that only has another name than here is no reason to stop: take the one that plainly means the same, and say so afterwards. What you cannot do, or must not do, you give to the person: say exactly what to press or type, and wait until they say that it is done.
- After the yes, fill in the form and press **Create GitHub App** without asking again.
- If a page or an answer differs from these steps in a way that changes the result, say what you see and ask. Do not guess.

**What you must not do:**

- Do not create, show, read, copy, store or type a token, a key file, a password or any other secret text. If the person gives you one, do not use or repeat it. Tell them to make it invalid at the service it came from, and to make a new one when the installer asks for it.
- Do not look at the screen, the clipboard or the person's terminal window while a key is shown or pasted there, and do not search the person's computer for keys.
- Do not open, read, copy or move a file whose name ends in `.pem`. The browser saves the key file of the GitHub app under such a name, mostly in the folder for downloads.
- On the page of the app, do not open **Credentials** or **Key pairs**, and do not press **New key** or any other button that makes a private key or a client secret. GitHub may say that the app needs a private key. Leave that: the person makes it later, when the installer asks for it.
- Do not open **Install App** and do not press **Install**. The person installs the app later, when the installer asks for it, and only on the test repository.
- Do not sign in for the person, and do not confirm a sign-in or a code. GitHub may ask for the password once more on the way.
- Do not accept terms or conditions for the person. This includes a button whose text says that pressing it accepts terms.
- Do not give the app any permission that is not in the table of step 1, and do not change or delete any other app, repository or setting. The last part of this page, about a rule for the main branch, is optional and not a part of these steps.

Where a step needs one of these, stop, tell the person exactly what to press or type, and wait until they say that it is done.

**At the end,** tell the person:

- what was made: the name of the app and the account it belongs to;
- what is left for them: to go on with the set-up page, `SETUP.md`. Its installer asks later for the App ID, the key file and the installing of the app. They copy the key file from their own computer into the installer themselves, without you.

## 1. Create the app

In your browser:

1. Open `https://github.com` and sign in yourself. Click your picture, then **Settings**. If the app is for an organization, choose **Your organizations** there, then **Settings** beside the organization. **You should see:** the settings of the account that you chose.
2. Choose **Developer settings**, **GitHub Apps**, **New GitHub App**. **You should see:** an empty form for a new app. Fill in only what the next steps name, and leave everything else in the form as it is.
3. **GitHub App name:** type the name you chose. If GitHub says that the name is taken, choose another.
4. **Homepage URL:** type the web address you chose.
5. **Webhook:** remove the tick from **Active**. A webhook is a message that GitHub sends to a server. The factory asks GitHub by itself, so GitHub does not have to reach your server. **You should see:** no tick beside **Active**.
6. **Repository permissions:** these say what the app may do in a repository. Set these seven, and nothing else:

   | Permission | Access | What the factory does with it |
   |---|---|---|
   | Contents | **Read and write** | Copies the project, and uploads its changes on a branch (a separate copy of the code in which a change is prepared) |
   | Pull requests | **Read and write** | Opens and updates pull requests |
   | Issues | **Read and write** | Reads issues (notes about faults and tasks in a project). Writes the less serious findings of a review as issues when a change is merged, which means made part of the project |
   | Commit statuses | **Read and write** | Shows the result of the security review on the change |
   | Checks | Read-only | Sees whether your project's build passed. A build turns the code into a working program and tests it |
   | Actions | Read-only | Reads why a build failed. The factory never starts or stops a build with it |
   | Metadata | Read-only | GitHub sets this one itself |

   Choose no organization permissions, no account permissions and no events. **You should see:** the access from this table beside each of the seven, and no access beside all others.
7. **Where can this GitHub App be installed?** Choose **Only on this account**.
8. Choose **Create GitHub App**.

**You should see:** the page of your new app. GitHub may say there that the app needs a private key. You do not have to make one now: the installer tells you when it is time.

> **How to undo this step:** on the app's page, choose **Advanced**, then **Delete GitHub App**. If the app has a key by then, the key stops working at once.

The GitHub part is now done. Go back to [the set-up page](SETUP.md).

## The keys you will need later, and where each one is

You do not have to copy or save anything now. Later, on your server, the installer asks for these things, one after the other, and shows the steps for each.

All of them are on the page of your app: open `https://github.com/settings/apps` and choose **Edit** next to your app. If the app belongs to an organization, open the settings of the organization instead, then **Developer settings** and **GitHub Apps**.

| What, and how the installer asks for it | What it is for | Where it is | What it looks like |
|---|---|---|---|
| **The App ID.** `App ID of your code host app` | It tells GitHub which app is signing in. It is not secret | Under **About** | A number |
| **The key file.** `Key file of your code host app` | The factory signs in as your app with it. **It is secret** | Under **Credentials**, in the part **Key pairs**. You make it there with **New key** when the installer asks, and your browser saves it on your computer | A file whose name ends in `.pem`. Its text begins with a line `-----BEGIN` and ends with a line `-----END` |
| **The installing on your test repository.** `Press Enter when the app is installed on your test repository` | The app can reach only the repositories it is installed on. This is not a key, and you copy nothing | In the left menu, **Install App**, then **Install** next to your account. Choose **Only select repositories** and pick your test repository | Nothing to paste. You press Enter in the installer |

You copy the App ID from its page into the installer. For the key file, you open the file in a text editor and copy all of its text straight into the installer. When you paste that text, nothing appears on the screen. That is on purpose, so that nobody can read it there.

## If something does not work

These lines are shown by the installer on your server.

| What you see | What to do |
|---|---|
| `The code host refused this app and key file.` | The App ID and the key file do not belong together, or the key was deleted at GitHub. Check the number, or make a new key file by the steps that the installer shows |
| `That is not a whole key file.` | Paste all of the text in the file, from the line that begins `-----BEGIN` to the line that begins `-----END` |
| `The app lacks rights:` and a list | A right is a permission. On the app's page, under **Permissions & events**, set the permissions in the list and save. Then press Enter in the installer |
| `The installation of the app lacks rights:` and a list | GitHub asks you to accept changed permissions. At GitHub, open **Settings**, then **Applications**, open the app there and accept them. Then press Enter in the installer |
| `The app is installed on no repository yet.` | Install the app on your test repository by the steps that the installer shows above its question. Then press Enter in the installer |

## Optional: add a rule that protects your main branch

The factory merges a change only after a person has approved it. GitHub does not know about that approval. A person or a program that may write to the repository could still merge a change at GitHub without it. This includes the coding AI that does the factory's work. While it works, it holds a sign-in to your repository that may write code and pull requests, and GitHub lets such a sign-in merge. The factory never tells the AI to do that, but a text that the AI reads, such as an issue, could mislead it.

You can make this gap smaller with a branch rule, a setting at GitHub that says what must be true before a change may enter a branch. Make a rule for the main branch, the main copy of your project's code. The rule must require a pull request, and it must require the check `wonk-kits/security-review`, which is the result of the factory's security review. On a private repository this may need a paid GitHub plan.

- **What the rule gives you:** nothing can be written to the main branch directly, and a change can be merged only after the security review shows as passed.
- **What the rule does not give you:** GitHub still does not ask for your approval. After the review has passed, a person or a program that may write to the repository, and also a misled AI, could merge the change without it.

The full repair is planned: a separate sign-in that is used only for merging, and a rule that only this sign-in may update the main branch. Until then, use a small test repository whose issues and files you trust.
