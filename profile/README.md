# a.cloud

Your own cloud for files, mail and teamwork. a.cloud is open source and runs on your server. You install only the apps you need.

[Website](https://a-cloud-dev.github.io/a.cloud/) · [Install](https://github.com/a-cloud-dev/a.cloud/blob/main/docs/install.md) · [Build an app](https://github.com/a-cloud-dev/sdk/blob/main/guide/README.md) · [Latest version](https://github.com/a-cloud-dev/a.cloud/releases/latest)

<img src="https://raw.githubusercontent.com/a-cloud-dev/a.cloud/main/docs/images/files.webp" alt="The files of a.cloud in the browser" width="960">

## Apps

| App | What it is for |
| --- | --- |
| Files | Store, share and sync files. Part of a.cloud. |
| [Mail](https://github.com/a-cloud-dev/plugins/blob/main/plugins/mail/README.md) | Read and write mail |
| [Calendar](https://github.com/a-cloud-dev/plugins/blob/main/plugins/calendar/README.md) | Events, invitations and tasks |
| [Contacts](https://github.com/a-cloud-dev/plugins/blob/main/plugins/contacts/README.md) | Address books, shared and in sync with a phone |
| [Chat](https://github.com/a-cloud-dev/plugins/blob/main/plugins/chat/README.md) | Messages, teams and meetings |
| [Office](https://github.com/a-cloud-dev/plugins/blob/main/plugins/office/README.md) | Edit Word, Excel and PowerPoint files |
| [PDF](https://github.com/a-cloud-dev/plugins/blob/main/plugins/pdf/README.md) | Read, comment, sign and edit PDFs |
| [Projects](https://github.com/a-cloud-dev/plugins/blob/main/plugins/projects/README.md) | Boards, sprints and due dates |
| [Wiki](https://github.com/a-cloud-dev/plugins/blob/main/plugins/wiki/README.md) | Pages for your team |
| [Documents](https://github.com/a-cloud-dev/plugins/blob/main/plugins/documents/README.md) | Find scans and other documents by the words in them |
| [Photos](https://github.com/a-cloud-dev/plugins/blob/main/plugins/photos/README.md) | Your pictures by day, place and person |
| [Forms](https://github.com/a-cloud-dev/plugins/blob/main/plugins/forms/README.md) | Ask questions and collect the answers |
| [Whiteboard](https://github.com/a-cloud-dev/plugins/blob/main/plugins/whiteboard/README.md) | Draw and plan together on one board |
| [LaTeX](https://github.com/a-cloud-dev/plugins/blob/main/plugins/latex/README.md) | Write LaTeX together, with the finished page beside it |
| [Org chart](https://github.com/a-cloud-dev/plugins/blob/main/plugins/orgchart/README.md) | Who does what, and who leads whom |

An administrator installs apps from the App Store in a.cloud and sees before what each one can access. Every app runs in its own sandbox.

## Build an app

Apps are written in Rust and React. Sign-in, people, database, sharing, search and the interface parts come with the [SDK](https://github.com/a-cloud-dev/sdk). The guide leads to a first app in about 15 minutes.

## Status

a.cloud is young, before version 1.0. Try it with sample files first, and keep backups. The interfaces for apps may still change.

## Repositories

| Repository | What is in it |
| --- | --- |
| [a.cloud](https://github.com/a-cloud-dev/a.cloud) | The server and its interface |
| [plugins](https://github.com/a-cloud-dev/plugins) | The apps we maintain |
| [sdk](https://github.com/a-cloud-dev/sdk) | Library, tools and guide for your own app |
| [registry](https://github.com/a-cloud-dev/registry) | The signed list of apps the App Store reads |

Found a fault or missing something? Open an [issue](https://github.com/a-cloud-dev/a.cloud/issues). Security faults please [privately](https://github.com/a-cloud-dev/a.cloud/security/advisories/new).

The server is licensed under AGPL-3.0, the SDK under Apache-2.0.
