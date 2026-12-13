# Security policy

How to report a vulnerability in elek.io privately, and which releases get a fix. It holds for elek.io Core and elek.io Desktop.

## Report a vulnerability

Report it through GitHub, so it is fixed before anybody else learns of it:

1. Open the repository the vulnerability is in, such as [elek-io/core](https://github.com/elek-io/core) or [elek-io/desktop](https://github.com/elek-io/desktop).
2. Open its Security tab and choose "Report a vulnerability". Only you and we can read what you write there.
3. Say what you found, which version you found it in, and how to reproduce it.

Please do not write about it in an issue, a discussion or a pull request. Those are public from the first second.

## Which releases get a fix

| Product | Gets a fix |
| --- | --- |
| elek.io Core | Its newest release on npm |
| elek.io Desktop | Its newest release, once it has one |
| elek.io Cloud | Nothing yet, it is not released |

elek.io Core is in Alpha, so a fix goes out as its next release and no older release gets one. The same holds for elek.io Desktop once it is released. Before you report something, read it against the newest release there is.

## What happens then

- We read every report that reaches us this way.
- We answer in the same private thread and tell you when the fix is out.
- We publish an advisory for that repository once the fix is out, and we name you in it if you want to be named.
