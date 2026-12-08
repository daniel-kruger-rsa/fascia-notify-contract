# Fascia Notify: API contract

The OpenAPI 3.0 document for the Fascia Notify v1 API, the notification rail of the Digital
Community Passport (DCP). The rail lets a host reach the members of a community, including members
whose cards another host's app holds, and no Fascia service holds a roster or another host's push
tokens. The contract is published so that a host can read it, vendor a copy, generate a client,
and diff against it when it changes.

**Nothing in it is built yet.** It is published ahead of the service so that hosts can build
against a pinned version.

- **[notify.v1.yaml](notify.v1.yaml)**: the contract. Current version: **0.4.0**.
- **[CHANGELOG.md](CHANGELOG.md)**: every published version, newest first. Each entry says whether
  your client cares, and names the promise each change affects, where there is one.
- **[Browse the contract](https://daniel-kruger-rsa.github.io/fascia-notify-contract/)**: the same
  file rendered as a page (Redoc). It always shows the version on `main`.
- **Every published version is tagged** (`v0.4.0`), so a vendored copy can pin one:
  `https://raw.githubusercontent.com/daniel-kruger-rsa/fascia-notify-contract/v0.4.0/notify.v1.yaml`

**Host**, used throughout: a platform that builds the passport into its own app, and runs a backend
that holds a host key.

## What is in it

- **The router at Fascia Relay.** It takes a host's declarations of which topics it has subscribers
  on, and routes notices with no content between hosts. It also covers receipts, dead letters and
  the router's signing keys.
- **The posting limits** on Relay's sealed-envelope store.
- **The Fascia Identity operations the rail needs:**
  - topics on verify;
  - the refresh batch;
  - the withdrawals feed;
  - send grants.

  They move to the [Identity contract](https://github.com/daniel-kruger-rsa/fascia-identity-contract)
  when they are built.

## Versioning

`info.version` moves on every change to the document.

| Change | Version |
| --- | --- |
| A new field, endpoint or response | minor (`0.1` → `0.2`) |
| Editorial only: wording, examples, descriptions, no interface change | patch (`0.1.0` → `0.1.1`) |

Breaking changes do not happen inside v1. The path carries the major version.

## Licence

The contract and the changelog are MIT (see [LICENSE](LICENSE)). You may vendor them, diff them and
generate clients from them. The licence covers these files, not access to the API.

## Contact

Fascia. Issues on this repo are read.
