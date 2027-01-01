# ADR 0063: Google Photos, through a second and optional sign-in on the Google account

## Status
Accepted on 2027-01-01. Tested against stand-ins only: no sign-in with the new client has been completed yet.

## Context
Photos should work with Google Photos using the account already in Online Accounts, and an app should be able to see what
an account allows and ask for more instead of failing.

- Online Accounts signs in with GNOME's OAuth client. Tried on 2027-01-01, Google blocks that client from asking for any
  Photos permission, the import (picker) one included.
- Since March 2025, Google lets an app upload, read back only what it uploaded, and import what the person picks in
  Google's own picker. Two-way sync of a library is not possible.

## Decision
- **A second sign-in, with an OAuth client of ours** (desktop app, PKCE, loopback redirect), for Photos only. Mail,
  calendars and files stay on GNOME's client.
- **Off until used.** It is asked for when someone chooses a Photos feature, after a window saying which app asks and why.
  The Google page opens in the default browser, since Google refuses embedded web views.
- **Its refresh token has its own keyring entry**, apart from the account's credentials. Removing the account revokes it.
- **A different Google account than the entry's is refused.**
- **A D-Bus interface, `org.orbylis.OnlineAccounts.Scopes`**, on each Google account: `GetScopes` (granted and missing),
  `GetAccessToken(scopes)`, `RequestScopes(scopes)` (answers once the person has), `Revoke`, and `Changed`. It uses
  methods, not properties.
- **The system says who the caller is**, as in [ADR 0049](0049-orbylis-accounts.md). Each app is shown the window once
  for each set of permissions.
- **The same interface covers permissions left unticked at the first sign-in.** What was granted is read from Google's
  tokeninfo endpoint, so no C file of GNOME's had to be ported.
- **Apps:** Photos imports, sends, and can back up (off by default, only while it is open). System Settings shows what the
  account allows, turns Google Photos off, and asks again for what is missing. Mail offers to ask when it was left out.

## Consequences
- Until Google verifies our client: test users only, an "unverified app" warning, and sign-ins that end after 7 days.
  Verification needs a privacy policy and a demo video.
- The client's secret ships in the package, as a desktop client's does. Anyone can present themselves as this client.
- The Photos Library API's default quota, 10,000 requests a day, is for all users together.
- An app that can read the login keyring can still take the tokens, and a Flatpak allowed to talk to Online Accounts can
  still ask it for the first sign-in's token through GNOME's own interface.
- The Photos Flatpak now has network access and may talk to Online Accounts.
