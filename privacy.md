---
title: Privacy Policy — Platform Data Explorer
---

# Privacy Policy

**Platform Data Explorer** (Chrome extension)
Effective 2 December 2026 · Policy version 1

## Summary

Platform Data Explorer runs entirely in your browser. It does not have a server,
does not have an account system, and sends nothing to the developer. The only
service it talks to is the Conga platform host you are already signed in to.

## What the extension is

Platform Data Explorer is an independent tool for querying and inspecting
records in a Conga platform organisation. It is not a Conga product and is not
affiliated with, endorsed by, or supported by Conga.

## What data the extension accesses

To do its job the extension reads the following on your device:

- **Your existing Conga session token.** When you invoke the extension on a
  Conga platform tab, it reads the access token your browser already stores for
  that site and uses it to call the platform's own APIs as you. It does not ask
  for your password and never sees it. It reads only the access token; the
  refresh token and identity token stored alongside it are never read.
- **Your user and organisation details.** Your first and last name, username,
  email address, and time zone, and your organisation's name, identifier, and
  time zone, retrieved from the platform's own user and organisation endpoints.
  These are displayed in the extension's panel so you can confirm which account
  and organisation you are connected to. They are shown to you and nothing more
  is done with them.
- **Record data you query.** The fields and records returned by the queries you
  run, and any data you paste in to import.
- **The queries you write.** Query text, so the extension can offer history and
  saved queries.

## Where that data goes

**Nothing is sent to the developer.** There is no developer-operated server, no
analytics, no telemetry, no crash reporting, and no advertising.

API requests are sent only to the Conga platform host you are signed in to, over
HTTPS. The extension is restricted by its manifest to the Conga platform domains
(`congacloud.com`, `congacloud.eu`, `congacloud.au`, `congacloud.io`) and its
content security policy prevents it from connecting anywhere else.

There are **no third-party requests of any kind**. The interface fonts and icons
are bundled inside the extension rather than loaded from a content delivery
network, so no outside provider — including no font or analytics host — ever
sees your IP address or learns that you are using the extension.

## Exactly what the extension does with your data

Data does leave your machine, in one direction only: to your own Conga platform
host, the same server your browser is already talking to. There is no other
destination. In full, these are the requests the extension makes and what each
one carries.

**Reading your session.** When you invoke the extension, it reads the entry your
Conga web application has already stored in the browser's `sessionStorage` for
that site, parses it, and takes the `access_token` value. This happens entirely
on your device; nothing is sent anywhere to do it. The `refresh_token` and
`id_token` in that same entry are not read.

**Every request below** is sent to `https://<your-conga-host>` and carries an
`Authorization: Bearer <your access token>` header, which is how the platform
recognises the request as yours. None carries any other identifying information.

| What you do | Request the extension sends | What it carries | What comes back |
|---|---|---|---|
| Run a query | `POST /api/data/v1/query/{Object}` | The object, fields, filter, sort, and row limit from the query you typed | The matching records |
| Open an object in the editor | `GET /api/schema/v1/objects` and `/objects/{Object}` | Nothing beyond the object name | Field names and types, used for autocomplete |
| Open the panel | `GET /api/user-management/v1/user/info` | Nothing | Your first and last name, username, email address, time zone |
| Open the panel or console | `GET /api/user-management/v1/organization/info` | Nothing | Your organisation's name, identifier, time zone |
| Query users, roles, or permissions | `GET /api/user-management/v1/...` | Any filter and sort you specified | The matching records |
| Inspect a single record | `GET /api/data/v1/objects/{Object}/{id}` | The record id | That record's fields |
| Edit a field in the inspector | `PUT /api/data/v1/objects/{Object}/{id}` | The field name and the new value you typed | The platform's success or error response |
| Import pasted rows | `POST`, `PUT`, or `DELETE` to `/api/data/v1/objects/{Object}/bulk` | The rows you pasted, in batches of 100 | The platform's success or error response per row |

That is the complete list. The extension has no other network behaviour: no
background polling, no requests when you are not using it, and no request that
is not a direct result of something you clicked.

### The extension can change and delete your data

Most of what the extension does is read-only, but two features write to the
platform: editing a field in the record inspector, and the import tool, which
can **create, update, or delete** records in bulk depending on which action you
choose. These requests are made with your own credentials, so the platform
applies exactly the permissions your account already has — the extension cannot
reach data or perform actions you could not perform yourself through the Conga
web application. It only ever writes in response to you choosing an action and
confirming it; it never modifies anything on its own.

**What never leaves your device:** your query history and saved queries, your
acceptance of the terms, and anything you copy to your clipboard.

## What is stored on your device, and for how long

| What | Where | Removed when |
|---|---|---|
| Query history and saved queries | `chrome.storage.local` | You uninstall the extension |
| Your acceptance of the terms | `chrome.storage.local` | You uninstall the extension |
| Session token, for the open tab | Browser `sessionStorage` | You close the tab |

Query history is not recorded at all in Incognito windows.

Two features write to your system clipboard, and only when you click them: a
button that copies the session token, and one that copies selected result
columns. Nothing is placed on the clipboard unless you ask for it, and the
extension never reads your clipboard except for the data you deliberately paste
into the import box.

Nothing is stored on any server. To delete everything the extension holds,
remove it from Chrome — Chrome erases its local storage on uninstall.

## Why the extension requests each permission

- **`storage`** — to keep your query history, saved queries, and terms
  acceptance on your own device.
- **`activeTab`** and **`scripting`** — to read your existing Conga session from
  the tab you invoke the extension on, so it can act as you.
- **`tabs`** — to open the query console and record inspector in a new tab in
  the correct window, and to identify the record you are currently viewing.
- **Host access to the Conga platform domains** — to call the platform's query,
  schema, and user-management APIs on your behalf.

## No remote code

All of the extension's code ships inside the package. It does not download or
execute any code from a remote source, and its content security policy enforces
this.

## Data we do not handle

The extension does not access or process your health data, financial or payment
information, personal communications, location, or browsing history, and it does
not read pages other than the Conga platform pages it is scoped to. It does not
build a profile of you, and it has no way to associate anything it reads with
you outside your own browser.

## Children

The extension is a professional administration tool and is not directed at
children.

## Changes to this policy

If this policy changes materially, the version number above will be updated.
Because the extension also shows its terms in-product on first run, a change
there will prompt you to review and accept again.

## Contact

Questions about this policy or about the extension's handling of data:
**go2irfankhan@gmail.com**
