# Modular Architecture

The `/server` for quorum follows a "modular architecture" pattern. There are three separate parts. These are important to understand the difference as they do not serve the exact same purpose.

---

## Quorum-public
This module is the public server. All user's clients will connect to this fairly often. This server is only hosted once. No user should be able to host this as production.

This includes all of the following features/data/sections of Quorum (and more not mentioned here)
- All user accounts, user settings, user profiles and anything else user based.
- Groups/communities
- DMs

The public module is specifically only for code that is part of the public server.

## Quorum-private
This module is the private server. This can be hosted by many users as "self hostable". This is intentionally built for users to self host this themselves with the least effort or technical skills required.

The purpose of this module is for users to setup their own group or community that isn't hosted or connected to the public server. This can be for users that may prefer having data more private or perhaps don't trust a public server. The public server has no connected to the private server and will have no idea that it exists.

This private module consists of code ONLY related to the private server.

> Thought here are two variations of the server (public and private) on the client side, groups/communities will work seamless, without any warning or confirmation, you wouldn't know whether you are active/joining a group hosted on public or private server (please note Quorum will ALWAYS make this clear whether the group/community is public or private hosted).

## Quorum-core
This module is the core of both public and private. This includes shared code that both the public and private server uses. 
This cannot be hosted in anyway as it lacks the proper full features to do so. The purpose of this is to reduce the amount of repeated code between public and private server module.

For instance, for both modules, the start up are identically the same. Using this core module means the code can be shared between both public and private without needing a duplicate or maintain a second copy of the same code.