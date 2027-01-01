# ADR 0064: One D-Bus contract for the assistant's tools

## Status

Accepted, 2027-01-01.

## Context

Orby (ADR 0061) reached into apps through paths of its own: a Mail service that answered only Orby, Marble's Ask panel
export, and built-in calendar and task code. An app not built for Orbylis could offer nothing.

## Decision

- Apps offer tools over `org.orbylis.AssistantTools1` ([guide](../assistant-tools.md)), found through `Implements=` in
  their desktop files. Implementing it needs no Orbylis library and no extra Flatpak permission.
- Any program outside a sandbox may call it, as with MPRIS.
- Apps define their permissions and say whether a grant may be remembered. The assistant asks on first use.
- Tools that send, pay, run commands or delete for good are allowed, and asked about at every call. Apps' own Ask panels
  and Orby's built-in tools still never do these things.
- Mail, the Ask panels, Calendar and Tasks use the contract. Calendar and task tools move from Orby into those apps, so
  they are there only while the app is installed.

## Consequences

- The consent is the assistant's. Another unsandboxed program can call an app's tools without it; Mail's service used to
  refuse everyone but Orby.
- The old Mail and Ask panel interfaces stay for one release, as apps and Orby update separately.
