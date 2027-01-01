# Find a hosting solution

This page is for a person who is thinking about setting up a Wonk Kits factory. It lists what you need, helps you to choose a server, and says what uses your AI tokens. A factory is a program on your own server: you ask for a change to your project in a Slack channel, a coding AI makes the change, and the factory checks it and asks for your approval.

The factory runs on your own server and with your own accounts. You choose which parts are switched on, and you can switch the factory off at any time. To install the factory, follow [the set-up page](../release/server/SETUP.md). You do not have to read this page first.

Everything the set-up makes by default uses free plans and free software, on a server of your own. The set-up and every request use AI tokens under your AI license. AI tokens are the units in which a vendor counts the work of its AI. If you rent a server, you pay its hosting service as usual.

## The short list

| What | Needed for a first answer? | What is enough |
|---|---|---|
| A Linux server | Required | A computer of your own, a virtual server, or a rented one |
| A GitHub account and an app at GitHub | Required | The free plan. You make the app in your account |
| A Slack workspace and an app in Slack | Required | The free plan |
| Claude Code, the coding AI | Required | A subscription |
| Your own copy of the factory's code, an image store, a build machine and a pipeline | Only if you change the factory itself | See the part "Optional parts" below |
| A second reviewer | Optional | A separate account with another vendor |
| An alarm address, a notes repository, a speech service | Optional | Depends on what you choose |

The rest of this page explains each of these.

## The server

**Required.** The factory's own program runs on this server. The coding AI, called the agent on this page, works there too, inside containers. A container is a closed-off box for one program. One piece of work by the agent, from your message to its answer, is called a run.

- **System:** Ubuntu Server 26.04 or later on an `x86_64` processor, which is a 64-bit Intel or AMD processor. The factory works on no other processor. A virtual server is fine.
- **Recommended size:** 8 processors, 16 GB of memory and 60 GB of disk.
- **Less memory:** with less than 4 GB the installer (the program that sets up the factory) refuses. From 4 GB to less than 16 GB it continues and warns you: `NOT TRIED: several runs at once on a server with 8 GB of memory. They need 16 GB`. These figures are an estimate, not a measurement. One run may use up to 2 processors and 3 GB of memory unless you change that. With the first settings, one run works at a time. A review can work at the same time as that run.
- **Disk:** nothing limits how much disk one run may use, so keep plenty free. With less than 20 GB free, the installer refuses.
- **Network:** the server must reach the internet. Neither Slack nor GitHub has to reach the server, because the factory opens those connections itself. You need `ssh` to the server, the usual way to sign in to a server from your own computer.

**Use a server that is used for nothing else.** The factory's user on the server may control Docker, the program that runs the containers. On Linux, a user who controls Docker can do as much as the administrator.

A hosting service charges for a rented server as long as it exists, also while the factory does nothing.

## The factory's program: nothing to build

**You build nothing.** You download one finished version from one address that the makers control. The installer in it, `set-up-server.sh`, sets it up. The installer also downloads the image, the packed form from which the agent's containers start. You need no key for either download, no build machine and no image store of your own.

You download a later version in the same way and install it with one command. The set-up page shows how to [update to a later version](../release/server/SETUP.md#update-to-a-later-version).

Only a person who wants to change the factory's own code needs more. See [Optional parts](#optional-parts).

## GitHub

**Required.** GitHub is the website where your code is kept. The factory reads your code there, uploads its changes there and opens pull requests. A pull request is a proposed change that waits for approval.

- **An account,** and a repository for your first requests. A repository is the place that holds the code of one project. Use a small test repository, not one that matters to you.
- **A GitHub App** of your own. The factory signs in to GitHub with it, and it can reach only the repositories you choose. The page [Make the code host app at GitHub](../release/server/CODE-HOST-APP.md) shows how to make one.
- **A branch rule** is optional but recommended. It is a setting at GitHub that says what must be true before a change may be merged, which means made part of the project. Without it, GitHub lets people merge a change that failed the review. On a private repository this may need a paid plan.

If your repositories use GitHub Actions, GitHub's service for building and testing code, the factory's pull requests start those builds too. That uses the minutes of your plan.

## Slack

**Required.** Slack is the chat service in which you write your requests. The factory answers there and shows its approval cards there, the messages with a button by which you approve a change.

- **A workspace** where you may add an app. A workspace is the place in Slack that a group of people shares.
- **An app** of your own, with two secret texts for signing in: a bot token and an app-level token. The page [Make the chat app in Slack](../release/server/CHAT-APP.md) shows how to make one. Do not use one app for two running factories, because each message would reach only one of them.
- **A private channel,** a conversation that only invited people can see. Start with only yourself in it. **Everyone in a channel that the factory takes requests from can start work that uses your AI tokens.** The person who asked for a change can also approve the merge of that change.

## Claude Code

**Required.** Claude Code is the coding AI that makes the changes. It also does the reviews. Its use grows with every request.

There are two kinds of license for Claude Code. The installer takes the first:

| | Subscription | API key |
|---|---|---|
| How it is charged | A fixed amount for a period | By use |
| When it runs out | Work fails until the limit of the subscription resets | Depends on the limit you set with the vendor |
| Who it is for | One person | Also for a team |
| How to set it up | The set-up page shows it: `claude setup-token` | Not possible with the installer yet. It asks for the token of a subscription only |

**A subscription is for you alone.** Other people who ask your factory for work would need an API key, which the installer does not accept yet. Check the vendor's terms. They decide this, not this page.

Your factory and your own use of Claude Code share the same subscription. If the factory does a lot of work, less is left for you, and the other way round.

The set-up has been done with the token of a subscription. The factory's code accepts an API key, but we have no record of a real run with one.

## Optional parts

Leave all of these out until the factory has answered your first request.

| Part | What you get | What it adds |
|---|---|---|
| Changing the factory yourself | Your own version of the factory. With a pipeline (a service that builds and installs a program by itself), each change you merge into your copy is installed on your server | Your own private copy of the factory's repository, a Linux machine to build on, a private image store (a place that keeps images), and for the pipeline a build service. The files are written for Azure DevOps |
| A second reviewer (Codex) | The AI of another vendor also reads each change | An account with that vendor, and more use for every review |
| The Tester | A separate agent checks whether a change does what was asked. It works after a passed review | More use for each pull request. It has a money limit for each run and for each day |
| The Assessor | An agent judges new issues, the notes about faults and tasks in your project | More use. It has the same two kinds of limit |
| Routines and on-call | The agent starts by itself, either at a set time (a routine) or when an alert says that a build on your main branch failed (on-call). The main branch is the main copy of your project's code | More use, also while you are away |
| An alarm address | A message when the factory stops answering | A webhook address in your chat, which is a web address that accepts messages from a program |
| Notes that last | The agent remembers things between requests | A private repository and a key for it |
| Voice clips | You speak a request instead of writing it | A speech service |

## What uses your allowance

Your allowance is the amount of use that your Claude Code subscription includes.

**Each request is one run of the agent.** Every reply that asks for more is another run. A run ends when the agent is done, or when it reaches a limit of time or of turns (the steps it may take). The agent can also start again by itself, for example to see whether your project's build passed and to repair it. That can be another run.

**Every change gets a security review.** An AI reads the change and looks for security problems. No setting switches the review off, and the factory does not offer to merge a change before the review has passed. Each review is at least one more turn of an agent. The factory reviews:

- every open pull request of a project that has a channel, no matter who opened it, except those that come from a fork (another person's copy of the project)
- the same pull request again after new changes were added to it, once nothing has changed in it for a while
- each new state of the main branch of your own copy of the factory's code, if you keep such a copy and name it in the settings. This is called a release review. It happens also when you have no pipeline

A change to documentation only passes without a review by the AI. When a review finds something serious, a second look checks that finding. If the agent made the pull request itself, a run follows to repair the problem, and then a new review. That can repeat for a set number of rounds. So a request with serious findings can use several times as much as a request without any.

**The first day can use more than you expect.** A new factory has no record of old reviews. It reviews every pull request that is open at that moment in each project with a channel. Close old pull requests first, or begin with a test repository that has none. If you named your own copy of the factory's code in the settings, the factory also makes one release review of that copy.

**No typical figure is known.** Nobody has yet measured what an average request or review uses. In Slack, the Home tab of the factory's app shows today's runs and a cost. That figure is an estimate by the coding AI itself. With a subscription it is not a bill.

## When the subscription reaches its limit

When your allowance is used up, the factory's work fails until the vendor resets the limit. The factory buys nothing extra by itself. This is what happens to each kind of work:

- **A request** fails. Its thread (the replies below your message) says that the allowance is used up, when it resets if that is known, and that you should ask again after the reset.
- **A failed request does not start again by itself.** The factory still accepts new requests, but each one fails in the same way until the reset.
- **A review** ends as an error, which never counts as passed. The factory does not repeat the review for the same state of the change. After the reset, write `security-review #<number>` in your channel, with the name of your app in front of it and the number of the pull request. Adding a new change to the pull request starts a review too.
- **The Tester,** if you use it, reports that it is blocked.
- **A release review** ends as an error too. If you use the pipeline, it then does not install that version, and the version that is running stays.
- **The operations channel,** the channel for messages about the factory itself, gets one message for each reset, if you have named such a channel in the settings. The message says that work "waits" until the reset. This means only that nothing will succeed until then. No work is kept to start afterwards.

Our tests cover this, but it has not yet been seen in real use. If the vendor changes the words of its message, the factory treats a used-up allowance like any other failure.

This part is about a subscription, which is what the installer takes. An API key has no such reset. Who uses one sets a spending limit with the vendor, because the factory has no limit of its own for ordinary requests and reviews.

## How to use few AI tokens in the first days

1. Use a private channel with only you in it.
2. Use a small test repository with no open pull requests.
3. Leave the optional parts out until the first requests have gone well.
4. Know these settings. Each one limits how much the factory does:

| Setting | What it limits |
|---|---|
| `runs.at-once` | How many requests are worked on at the same time |
| `max-turns`, in the settings of the coding agent's tool | How many steps the agent may take in one run |
| `time-limit-seconds`, in the settings of the container tool | How long one run may take |
| `review.fix-rounds` | How often the agent may repair its own pull request |
| `review.quiet-seconds` | How long a pull request must stay unchanged before its review starts. A longer time means fewer reviews while you still add changes |

A changed setting takes effect after a restart of the factory.

## When you stop using the factory

When you switch the factory off, it no longer uses Claude Code. A subscription, a rented server and any optional service you added go on until you end them with their vendor. Cancel the keys at the services where you made them. The page [Remove the factory from your server](../release/server/TAKE-DOWN.md) shows how to remove the factory itself.
