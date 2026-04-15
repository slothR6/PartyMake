# SPEC.md
# Watch Party Social App MVP

## 1. Product Overview

This project is a web-first MVP for a social watch-party application inspired by products like Rave, but with a controlled and realistic initial scope.

The app allows users to:
- register and log in
- manage a profile
- search for other users
- send and accept friend requests
- exchange private direct messages
- create private watch rooms
- invite friends to rooms
- chat inside rooms in real time
- watch web-hosted video content in synchronized sessions

This MVP is intentionally scoped to avoid unnecessary complexity:
- no integration with paid streaming services
- no media restreaming or relay
- no voice/video calls in the first version
- no public rooms initially
- no complex recommendation/feed systems

Each client loads the media locally. The backend coordinates room state, playback synchronization, messaging, invitations, and presence.

---

## 2. Product Goals

### Primary goal
Build a strong, realistic MVP that is:
- technically solid
- modular
- runnable
- suitable for future evolution

### Secondary goals
- create a portfolio-worthy real-time full-stack system
- validate the concept with minimal product risk
- keep architecture extensible for future features like:
  - YouTube support
  - mobile apps
  - push notifications
  - voice chat
  - collaborative playback controls

---

## 3. Core Product Principles

1. **Web first**
   - Prioritize a web application before mobile apps.

2. **Media is loaded locally**
   - The system does not retransmit or proxy media.
   - It only synchronizes playback state.

3. **Canonical backend state**
   - Each room has a server-side canonical playback state.

4. **Host-controlled playback in MVP**
   - Only the room host can control play, pause, and seek.

5. **Real-time first**
   - Messaging, room presence, invitations, and playback synchronization must update in real time.

6. **Keep the MVP pragmatic**
   - Avoid overengineering.
   - Favor clarity and maintainability.

---

## 4. Technical Stack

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
- Socket.IO
- Prisma ORM
- PostgreSQL
- Redis

### Auth
- JWT access token
- refresh token flow

### Infra
- Frontend deploy target: Vercel
- Backend deploy target: Railway / Render / Fly.io
- Database: managed PostgreSQL
- Redis: Upstash / Redis Cloud
- Media assets such as avatars: S3 or Cloudinary

---

## 5. High-Level Architecture

The system is divided into these main domains:

1. Auth
2. Users / Profiles
3. Friendships
4. Direct Messages
5. Rooms
6. Room Chat
7. Playback Sync
8. Presence
9. Notifications

### Architectural style
- modular monolith for MVP
- clear domain separation
- shared type safety where useful
- easy future extraction into services if needed

---

## 6. Core User Stories

### Authentication
- As a user, I can register and log in
- As a user, I can remain authenticated with refresh tokens
- As a user, I can view and edit my profile

### Social
- As a user, I can search for other users
- As a user, I can send a friend request
- As a user, I can accept or reject a friend request
- As a user, I can see which friends are online

### Direct messaging
- As a user, I can open a private conversation with a friend
- As a user, I can send and receive messages in real time
- As a user, I can access message history

### Rooms
- As a user, I can create a private watch room
- As a user, I can invite friends into the room
- As a user, I can join a room by invitation or link
- As a room member, I can see who is present

### Room playback
- As a host, I can load a media URL
- As a host, I can play, pause, and seek
- As a member, I receive synchronized playback updates
- As a late joiner, I receive the latest room state and sync immediately
- As a member, I can manually resync if needed

### Room chat
- As a room member, I can chat in real time while watching
- As a room member, I can see recent room chat history

---

## 7. Scope Definition

### Included in MVP
- registration and login
- profile management
- friend requests
- friends list
- private direct messaging
- notifications for invitations / requests
- room creation and join flow
- room invitation flow
- room member presence
- room chat
- synchronized playback for web video URL
- canonical room playback state
- manual resync
- socket reconnection handling
- rate limiting for chat and DM
- URL validation for media

### Explicitly excluded from MVP
- Netflix / Prime / Disney+ / paid streaming integrations
- media restreaming
- voice calls
- video calls
- screen sharing
- public discovery feed
- public rooms
- recommendation engine
- collaborative playback permissions
- advanced moderation tooling
- mobile apps

---

## 8. System Modules

### 8.1 Auth
Responsibilities:
- register
- login
- refresh access token
- logout
- protect routes
- manage current session

### 8.2 Users
Responsibilities:
- profile data
- avatar
- username
- search users
- update profile

### 8.3 Friendships
Responsibilities:
- send friend request
- accept / reject request
- remove friend
- list friends
- relationship status checks

### 8.4 Direct Messages
Responsibilities:
- direct conversations
- persisted message history
- real-time message delivery
- read states
- unread indicators

### 8.5 Rooms
Responsibilities:
- create room
- join room
- leave room
- invite friend
- room membership
- room visibility rules

### 8.6 Room Chat
Responsibilities:
- real-time room chat
- room chat persistence
- recent room message retrieval

### 8.7 Playback Sync
Responsibilities:
- maintain canonical playback state
- authorize host-only control
- broadcast playback updates
- support resync and late join state recovery
- prevent playback event loops

### 8.8 Presence
Responsibilities:
- online/offline state
- room presence
- socket tracking
- last seen

### 8.9 Notifications
Responsibilities:
- friend request notifications
- room invitation notifications
- message-related activity indicators

---

## 9. Playback Synchronization Model

This is the most important technical area in the project.

### Core idea
The backend stores the canonical playback state for each room.

Canonical state includes:
- mediaUrl
- currentTime
- status
- playbackRate
- updatedAt
- updatedBy
- version

### Playback rules
- only host can control playback in the MVP
- all playback events go through the backend
- backend validates authority and room membership
- backend updates canonical state
- backend broadcasts updated state to all room members

### Client behavior
Clients:
- listen for remote playback state updates
- compare remote state to local state
- only correct local playback drift when the difference exceeds a tolerance threshold

### Drift tolerance
Recommended initial threshold:
- ignore tiny differences under ~0.5 seconds
- correct state if drift exceeds threshold

### Late join
When a user joins an active room:
1. client joins room socket
2. client requests room state or receives it immediately
3. client loads media locally
4. client seeks to canonical currentTime
5. client applies canonical playback status

### Manual resync
Users can request a manual resync, which fetches or reapplies the latest room playback state.

### Anti-loop rule
The frontend player wrapper must distinguish:
- local user-triggered playback actions
- remote applied playback actions

Remote-applied actions must not trigger new outbound socket playback events.

---

## 10. Functional Rules

### User rules
- authentication required for protected areas
- unique username and unique email
- user search should not expose sensitive information

### Friendship rules
- cannot friend self
- duplicate requests should be prevented
- friendship status must be validated before creating direct conversations if desired

### Room rules
- room must have exactly one host
- room creator becomes host initially
- member must belong to room to receive room events
- room invite targets a valid user
- room host may later transfer host role, but not required in MVP

### Playback rules
- only host can emit play, pause, and seek commands
- non-host members can request resync
- canonical room version increments after each accepted playback mutation

### Messaging rules
- DM and room chat messages are persisted
- rate limiting protects against spam
- inputs must be sanitized

---

## 11. Database Schema Direction

### users
- id
- email
- username
- displayName
- passwordHash
- avatarUrl
- bio
- createdAt
- updatedAt
- lastSeenAt

### refresh_tokens
- id
- userId
- tokenHash
- expiresAt
- createdAt
- revokedAt

### friendships
- id
- requesterId
- addresseeId
- status
- createdAt
- updatedAt

### conversations
- id
- type
- createdAt
- updatedAt

### conversation_members
- id
- conversationId
- userId
- joinedAt
- lastReadMessageId

### messages
- id
- conversationId
- senderId
- content
- messageType
- createdAt
- updatedAt
- deletedAt

### rooms
- id
- name
- codeOrSlug
- hostUserId
- visibility
- currentMediaId
- createdAt
- updatedAt
- endedAt

### room_members
- id
- roomId
- userId
- role
- joinedAt
- leftAt
- isActive

### media_sources
- id
- roomId
- sourceType
- mediaUrl
- title
- durationSeconds
- createdBy
- createdAt

### room_playback_state
- id
- roomId
- mediaSourceId
- status
- currentTimeSeconds
- playbackRate
- lastEventAt
- updatedBy
- version

### room_chat_messages
- id
- roomId
- senderId
- content
- createdAt
- deletedAt

### room_invitations
- id
- roomId
- invitedBy
- invitedUserId
- status
- createdAt
- respondedAt

### notifications
- id
- userId
- type
- payloadJson
- isRead
- createdAt

---

## 12. Redis Usage

Redis is used for ephemeral and fast-changing state.

### Presence
- user online/offline
- last seen
- socket associations

### Room ephemeral state
- active room members
- cached playback state
- typing indicators

### Rate limiting
- DM send limits
- room chat send limits
- invite spam prevention

---

## 13. REST API Direction

### Auth
- POST /auth/register
- POST /auth/login
- POST /auth/refresh
- POST /auth/logout
- GET /auth/me

### Users
- GET /users/me
- PATCH /users/me
- GET /users/search?q=

### Friendships
- GET /friends
- GET /friends/requests
- POST /friends/request/:userId
- POST /friends/request/:requestId/accept
- POST /friends/request/:requestId/reject
- DELETE /friends/:userId

### Conversations
- GET /conversations
- GET /conversations/:id/messages
- POST /conversations/:id/messages

### Rooms
- POST /rooms
- GET /rooms/:id
- POST /rooms/:id/join
- POST /rooms/:id/leave
- POST /rooms/:id/invite
- GET /rooms/:id/members
- GET /rooms/:id/playback-state

### Notifications
- GET /notifications
- POST /notifications/:id/read

---

## 14. Socket Event Contracts

### Presence
- presence:online
- presence:offline
- presence:update

### Friend requests
- friend_request:sent
- friend_request:received
- friend_request:accepted

### Direct messages
- dm:send
- dm:received
- dm:read
- dm:typing

### Rooms
- room:create
- room:join
- room:leave
- room:member_joined
- room:member_left
- room:invite
- room:state

### Playback
- playback:load_media
- playback:play
- playback:pause
- playback:seek
- playback:sync_request
- playback:sync_state
- playback:resync
- playback:error

### Room chat
- room_chat:send
- room_chat:message
- room_chat:typing

---

## 15. Frontend Pages

### Public pages
- landing page
- login page
- register page

### Authenticated pages
- dashboard
- friends
- messages
- room page
- profile
- notifications or invitation center

### Dashboard
Should include:
- recent activity summary
- pending friend requests
- pending room invitations
- online friends
- create room action

### Friends page
Should include:
- friend list
- online status
- friend requests
- user search and add flow

### Messages page
Should include:
- list of conversations
- selected conversation
- message history
- message composer

### Room page
Should include:
- room header
- player area
- playback controls
- room members
- invite action
- room chat sidebar
- sync status / resync button

### Profile page
Should include:
- avatar
- display name
- username
- bio
- profile editing

---

## 16. Frontend State Management

### Suggested responsibilities
- React Query for server state
- Zustand for lightweight client state
- dedicated socket layer abstraction
- dedicated player wrapper abstraction

### Important frontend sync flags
Suggested player wrapper flags:
- isApplyingRemoteUpdate
- lastAppliedVersion
- lastLocalActionAt

These flags help prevent infinite playback event loops.

---

## 17. Folder Structure Direction

### Frontend
src/
- app/
- components/
- lib/
- hooks/
- stores/
- types/

### Backend
src/
- common/
- config/
- modules/
  - auth/
  - users/
  - friendships/
  - conversations/
  - messages/
  - rooms/
  - room-chat/
  - playback/
  - presence/
  - notifications/
- prisma/
- gateways/

---

## 18. Security Requirements

### Required for MVP
- strong password hashing
- DTO validation
- access token expiration
- refresh token hashing
- protected routes
- input sanitization
- basic anti-spam rate limiting
- CORS restrictions
- safe error handling
- avoid leaking user existence in login flow
- authorization checks on room and friendship operations

### Later improvements
- 2FA
- session management UI
- user blocking
- abuse reporting
- moderation tooling
- device-level session tracking

---

## 19. Reliability Requirements

The following must be handled gracefully:
- socket reconnect
- missed playback events
- late room join
- page refresh while inside room
- stale local player state
- duplicate events
- event ordering issues where relevant

The system should prefer:
- idempotent state application where possible
- version-based playback updates
- replay / reload of canonical room state on reconnect

---

## 20. DX and Project Quality Expectations

The generated implementation should include:
- clean project structure
- README setup instructions
- env example files
- scripts for dev and build
- Prisma schema
- basic seeding or demo data support
- typed DTOs and interfaces
- meaningful initial implementation, not just placeholders

---

## 21. MVP Delivery Target

The first generated version should be runnable and include:
- auth foundation
- profile basics
- friendship basics
- direct messaging basics
- room creation/join
- room chat
- canonical playback state
- host-controlled synchronized playback
- initial UI for all major flows

This is not expected to be a final production system, but it must be a real, coherent, extensible MVP baseline.

---

## 22. Future Expansion

Potential future phases:
- YouTube provider support
- mobile app
- push notifications
- collaborative playback permissions
- voice chat
- public rooms
- moderation tools
- room history and recommendations

These future features should be considered during architecture decisions, but not implemented now.

---

## 23. Definition of Done for Initial Build

The initial implementation is done when:
- the project runs locally with clear setup instructions
- a user can register and log in
- a user can send and accept a friend request
- a user can send a direct message
- a user can create a room
- a user can invite another user to a room
- both users can join the room
- the host can load a video URL
- the host can play, pause, and seek
- other room members receive synchronized playback updates
- room chat works in real time
- reconnect and manual resync have baseline handling
- the codebase is organized enough for continued development

---

## 24. Notes for Implementation Agents

Prioritize:
- real structure over mock architecture
- simple but correct flows
- stable socket contracts
- anti-loop playback logic
- maintainable service boundaries

Avoid:
- excessive abstraction
- placeholder-heavy scaffolding
- speculative complexity
- unsupported paid streaming integrations
- media relay/restreaming
