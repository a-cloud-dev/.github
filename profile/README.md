# Your own cloud, and a runtime for any app

a.cloud is an open-source server for your files and your team. Inside it is a **runtime for apps**. A calendar, a mail server, a wiki, an Office suite: each of them is an app on this runtime, built with the same tools you get.

[**See a.cloud**](https://a-cloud-dev.github.io/a.cloud/) · [**Install it**](https://github.com/a-cloud-dev/a.cloud/blob/main/docs/install.md) · [**Build an app**](https://github.com/a-cloud-dev/sdk/blob/main/guide/README.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/a-cloud-dev/.github/35c46d340f2e2641f447ffc45d700adb2ee89e8f/profile/runtime-dark.svg">
  <img src="https://raw.githubusercontent.com/a-cloud-dev/.github/35c46d340f2e2641f447ffc45d700adb2ee89e8f/profile/runtime-light.svg" alt="Your app plans a meeting in Calendar, Calendar and Mail find people in Contacts. All of them stand on the a.cloud runtime, which connects them with browsers, phones, other servers, devices and AI assistants.">
</picture>

## Apps connect with each other

An app offers functions. Another app calls them as if they were its own. One command connects the two:

```sh
acloud-plugin add contacts
```

```rust
#[post("/remind")]
fn remind() -> Result<()> {
    let open = Note::query().filter(Note::DONE.eq(false)).all()?;
    contacts::notify(open.iter().map(|note| note.id), &me()?.id)
}
```

Or an app says that something happened, and every app that cares listens:

```rust
#[on(contacts::NOTE_ADDED)]
fn note_added(about: Id) -> Result<()> {
    acloud::log::info!("contacts added note {about}");
    Ok(())
}
```

The core knows nothing about calendars or mail. So a new kind of app needs no change to the core, and any app can become a building block for the next one.

## What you can build

| You want | The runtime gives you |
| --- | --- |
| A tool for your team | Tables, pages, search, sharing and changes that appear live for everybody |
| An editor for a kind of file | A double click in Files opens the file in your app |
| A bridge to another service | Web requests, webhooks and keys your app can use but never read |
| A server for devices or programs | A part that keeps running, with network ports of its own |
| Sync with phones and computers | WebDAV, CalDAV and CardDAV |
| Something an AI assistant can use | Mark a function as a tool. It acts for one person and can do no more than they can |

Sign-in, people, groups, permissions and backups are there already. You write what is special about your app.

## An app may only do what you allow

- Every app is WebAssembly in its own sandbox and starts without any rights.
- It names the servers it wants to reach. An administrator approves them.
- It gets a file when a person hands it over, not the whole drive.
- Switch it off and it stops within seconds. Its data stays until you delete it.

Our own apps follow the same rules. There is no back door for them.

## Where it stands

a.cloud is young, before version 1.0.

- **Works today:** the server, the runtime, the store and the SDK for Rust, in [version 0.7.1](https://github.com/a-cloud-dev/a.cloud/releases/latest).
- **Being finished:** our own new apps. Their code is open, and they come to the store one after the other.
- **May still change:** the interfaces for apps, until version 1.0.
- **On trial:** running several servers together.

## The repositories

| Repository | What is in it |
| --- | --- |
| [**a.cloud**](https://github.com/a-cloud-dev/a.cloud) | The server with files, sharing, search, accounts and the runtime |
| [**sdk**](https://github.com/a-cloud-dev/sdk) | Everything to build an app: guide, Rust library, command line tool and interface parts |
| [**plugins**](https://github.com/a-cloud-dev/plugins) | Our apps: Calendar, Chat, Contacts, Mail, Office, PDF, Projects, Wiki and more |
| [**registry**](https://github.com/a-cloud-dev/registry) | The signed list of apps that the store reads |
| [**workspaces**](https://github.com/a-cloud-dev/workspaces) | Ready-made setups for different kinds of teams |

a.cloud is under AGPL-3.0. The SDK is under Apache-2.0, so your app can have any licence you like.
