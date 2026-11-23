# Goals
Quorum is a real chat platform. It was inspired by Discord and shaped by feedback about privacy, security, and performance. Three goals guide the architecture of Quorum.

## Privacy

Collect only the bare minimum of what's needed and let users control their data. Quorum won't track users, sell or share their data, or use it to train AI models. Privacy is the foundation of the design.

## Security

Make unauthorised access and data theft as hard as practical. Secrets are encrypted at rest, anything sensitive is decrypted only for as long as it's needed for.

## Performance

keep the app fast without giving up security. Security features shouldn't make the app feel slow. It should always feel snappy on practically any machine.

> An important thing Quorum stands by is NO third party is used to handle, read or know about user data. We see this as very important, for privacy, security, and in some respect, performance too.

## Other principles
- **No third party** to handle user data or implemented into Quorum
- **Self-hostable**: anyone can run a private server for their own group. See [[Federation]].