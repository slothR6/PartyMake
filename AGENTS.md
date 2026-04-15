# AGENTS.md

## Project intent

This repository contains a web-first MVP for a social watch-party application.

The product allows users to:
- register and log in
- manage profile
- add friends
- exchange direct messages
- create private watch rooms
- invite friends
- chat inside watch rooms
- synchronize playback of web-hosted media URLs

Use `SPEC.md` as the product and architecture source of truth.

---

## How to work in this repository

When making changes:
1. Read `SPEC.md` first.
2. Keep the MVP scope controlled.
3. Prefer practical, runnable implementation over overengineering.
4. Preserve clean modular boundaries.
5. Do not add speculative features outside the defined scope.
6. Keep code production-lean but MVP-realistic.

---

## MVP constraints

Do not implement:
- paid streaming integrations
- media restreaming / relaying
- voice calls
- video calls
- public discovery systems
- unnecessary microservice complexity

The media must always be loaded client-side.
The backend only coordinates state, presence, messaging, and synchronization.

---

## Key technical rules

### Playback sync
- backend maintains canonical room playback state
- only room host controls play/pause/seek in MVP
- playback state updates must use a versioned canonical model
- clients must avoid infinite event loops
- joining clients must receive current room state and sync properly
- reconnect flows should recover room state cleanly

### Messaging
- direct messages and room chat must persist
- real-time events should update UI immediately
- add basic rate limiting and validation

### Authorization
- protect all authenticated routes
- enforce room membership checks
- enforce host-only playback control
- validate friendship/invitation operations

---

## Preferred architecture

### Frontend
- Next.js
- TypeScript
- Tailwind CSS
- React Query
- Zustand
- Socket.IO client

### Backend
- NestJS
- TypeScript
- Prisma
- PostgreSQL
- Redis
- Socket.IO

Use modular organization by domain:
- auth
- users
- friendships
- conversations/messages
- rooms
- room-chat
- playback
- presence
- notifications

---

## Implementation priorities

Prioritize this order:
1. project structure and setup
2. auth foundation
3. profile and users
4. friendships
5. direct messaging
6. rooms
7. room chat
8. playback synchronization
9. presence and notifications
10. UX polish

---

## Coding conventions

- Prefer clear, descriptive naming.
- Keep files focused by responsibility.
- Validate DTOs and request payloads.
- Keep services thin and business logic explicit.
- Avoid premature abstractions.
- Use shared types where useful, but do not force unnecessary coupling.
- Prefer maintainable code over clever code.

---

## Done when

A task is done only when:
- code is coherent and runnable
- setup instructions are updated if needed
- changes fit `SPEC.md`
- no unsupported scope was added
- major flows are not left as fake placeholders
- playback sync logic does not obviously loop or break host/member rules

---

## If uncertain

If requirements are ambiguous:
- follow `SPEC.md`
- choose the simpler MVP-safe option
- do not expand scope on your own
