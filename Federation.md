# Federation

> **Status** Most of this page is in design/development and currently not functional entirely.

Federation lets a group run on its own private server while its members still use the public server to sign in. The aim is that people can move between public and private groups seamlessly with the same account.

## The idea
- **Public server** handles accounts and identity. It issues login tokens (JWTs).
- **Private servers** host their own groups, channels and messages. They don't keep their own accounts. So that all user data that is shared between many groups (public and private) are stored in the public server.
- **Private servers check tokens** against the public server's public key, so they can confirm who a user is without seeing their unrequired data.

# On-going
There are still design decisions. The fundamental part of a private server exists with the split of the server (core, public, private) but there are many questions and decisions we have not yet decided on.