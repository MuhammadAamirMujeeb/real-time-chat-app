# Real Time Chat App

A full-stack real-time chat application built with Django, Django REST Framework, Django Channels, WebSockets, WebRTC, and Firebase Cloud Messaging.

The app supports authenticated private and group chat, live presence, typing indicators, message reactions, read receipts, file and voice uploads, profile management, room pinning, chat export, browser notifications, optional push notifications, and one-to-one audio/video call signaling.

## Features

- JWT authentication with login and registration screens.
- Private and group rooms with member selection.
- WebSocket-based messaging through Django Channels and Redis.
- Online/offline presence updates.
- Typing indicators.
- Message read receipts.
- Replies, reactions, editing, soft deletion, and pinning.
- File uploads for images, videos, documents, and voice notes.
- Profile avatar, bio, and custom status support.
- Room pinning, clearing, deletion, message search, and chat export.
- WebRTC signaling for one-to-one audio and video calls.
- Browser notifications and optional Firebase Cloud Messaging push notifications.
- Responsive HTML/Tailwind/vanilla JavaScript interface with light and dark modes.
- PWA manifest and service worker support.

## Tech Stack

| Area | Technology |
| --- | --- |
| Backend | Django, Django REST Framework |
| Real time | Django Channels, Redis, WebSockets |
| Auth | Simple JWT |
| Calls | WebRTC |
| Notifications | Browser Notifications API, Firebase Cloud Messaging |
| Frontend | Django templates, Tailwind CSS, vanilla JavaScript |
| Database | SQLite by default |
| Media | Django media file storage |

## Project Structure

```text
.
├── manage.py
├── real_time_chat_app/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   ├── routing.py
│   └── wsgi.py
├── chat/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   ├── consumers.py
│   ├── middleware.py
│   ├── routing.py
│   ├── urls.py
│   ├── migrations/
│   └── templates/chat/
│       ├── login.html
│       ├── signup.html
│       ├── home.html
│       └── room.html
└── static/
    ├── manifest.json
    └── firebase-messaging-sw.js
```

## Requirements

- Python 3.10+
- Redis server
- A Firebase project, only if you want FCM push notifications

Install Python packages from `requirements.txt`:

```bash
pip install -r requirements.txt
```

## Environment Variables

Create a `.env` file in the project root:

```env
SECRET_KEY=replace-me-with-a-secure-secret
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
CORS_ALLOW_ALL_ORIGINS=True
CORS_ALLOWED_ORIGINS=

FIREBASE_API_KEY=
FIREBASE_AUTH_DOMAIN=
FIREBASE_PROJECT_ID=
FIREBASE_STORAGE_BUCKET=
FIREBASE_MESSAGING_SENDER_ID=
FIREBASE_APP_ID=
FIREBASE_VAPID_KEY=
```

For Firebase Admin SDK push delivery, place your service account file at:

```text
firebase-credentials.json
```

Firebase is optional for local chat development. Without valid Firebase settings, the core chat, REST API, WebSockets, uploads, and WebRTC signaling can still run.

## Local Setup

1. Create and activate a virtual environment:

```bash
python -m venv venv
source venv/bin/activate
```

On Windows:

```bash
venv\Scripts\activate
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Start Redis:

```bash
redis-server
```

Or start Redis with the included Docker Compose config:

```bash
docker compose up -d redis
```

You can also run Redis directly from Docker without any project Docker config:

```bash
docker run --rm -p 6379:6379 redis:7
```

4. Apply database migrations:

```bash
python manage.py migrate
```

5. Run the development server:

```bash
python manage.py runserver
```

6. Open the app:

```text
http://127.0.0.1:8000/chat/
```

## ASGI Production Run

Use Daphne for the ASGI application:

```bash
daphne -b 0.0.0.0 -p 8000 real_time_chat_app.asgi:application
```

For production, also set `DEBUG=False`, configure a real `SECRET_KEY`, restrict `ALLOWED_HOSTS`, serve static/media files correctly, and use a production database.

## Main Pages

| Path | Purpose |
| --- | --- |
| `/chat/` | Login and inline registration page |
| `/chat/home/` | Main chat interface |
| `/chat/room/<room_id>/` | Legacy room page |
| `/admin/` | Django admin |

## REST API

All API endpoints except registration and login require:

```text
Authorization: Bearer <access_token>
```

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/chat/api/register/` | Register a user and return JWT tokens |
| `POST` | `/chat/api/login/` | Login and return JWT tokens |
| `POST` | `/chat/api/token/refresh/` | Refresh an access token |
| `GET` | `/chat/api/users/` | List users |
| `GET` / `POST` | `/chat/api/rooms/` | List or create rooms |
| `GET` | `/chat/api/rooms/<id>/` | Get room details |
| `GET` | `/chat/api/rooms/<room_id>/messages/` | List room messages |
| `POST` | `/chat/api/rooms/<room_id>/upload/` | Upload a file or voice note |
| `GET` | `/chat/api/rooms/<room_id>/search/?q=term` | Search room messages |
| `POST` | `/chat/api/rooms/<room_id>/pin/` | Pin or unpin a room for the current user |
| `POST` | `/chat/api/rooms/<room_id>/clear/` | Delete all messages in a room |
| `DELETE` | `/chat/api/rooms/<room_id>/delete/` | Delete a room |
| `POST` | `/chat/api/fcm-token/` | Save the current user's FCM token |
| `GET` / `POST` | `/chat/api/profile/avatar/` | Get or update avatar |
| `GET` / `POST` | `/chat/api/profile/` | Get or update profile details |
| `GET` | `/chat/api/rooms/<room_id>/export/?format=txt` | Export chat as text |
| `GET` | `/chat/api/rooms/<room_id>/export/?format=json` | Export chat as JSON |

## WebSocket API

Connect with a JWT access token:

```text
ws://<host>/ws/chat/<room_id>/?token=<access_token>
```

Use `wss://` in production over HTTPS.

### Client Events

| Type | Purpose |
| --- | --- |
| `message` | Send a text message |
| `read` | Mark a message as read |
| `typing` | Broadcast typing state |
| `reaction` | Toggle a message reaction |
| `edit_message` | Edit a message sent by the current user |
| `delete_message` | Soft delete a message sent by the current user |
| `pin_message` | Pin or unpin a message |
| `call_request` | Start audio/video call signaling |
| `call_accept` | Accept a call |
| `call_reject` | Reject a call |
| `offer` | Send WebRTC SDP offer |
| `answer` | Send WebRTC SDP answer |
| `ice_candidate` | Exchange ICE candidates |
| `call_end` | End a call and save call history |

### Server Events

| Type | Purpose |
| --- | --- |
| `message` | New message broadcast |
| `presence` | User online/offline update |
| `read_receipt` | Read receipt update |
| `typing` | Typing state update |
| `reaction_update` | Updated reaction summary |
| `message_deleted` | Message deletion broadcast |
| `message_edited` | Message edit broadcast |
| `message_pinned` | Message pin update |
| `call_request`, `call_accept`, `call_reject`, `offer`, `answer`, `ice_candidate`, `call_end` | Forwarded call signaling events |

## WebRTC Notes

The WebSocket layer only signals call events. Media streams are negotiated peer-to-peer in the browser with `RTCPeerConnection`.

Configured STUN servers:

```text
stun:stun.l.google.com:19302
stun:stun1.l.google.com:19302
```

For production across restrictive networks, add a TURN server.

## Firebase Push Notifications

1. Create a Firebase project.
2. Add a web app and copy the web config values into `.env`.
3. Generate a VAPID key for web push and set `FIREBASE_VAPID_KEY`.
4. Download a Firebase Admin SDK service account JSON file.
5. Save it as `firebase-credentials.json` in the project root.

The service worker is served from:

```text
/firebase-messaging-sw.js
```

## Data Models

| Model | Purpose |
| --- | --- |
| `UserProfile` | Stores avatar, bio, custom status, presence, FCM token, and last seen time |
| `Room` | Stores private/group rooms, members, creator, and room pins |
| `Message` | Stores message content, uploads, replies, read state, edit/delete state, and pins |
| `MessageReaction` | Stores per-user emoji reactions |

## Development Notes

- Redis must be running for WebSocket channel groups to work.
- Uploaded media is saved under `media/`.
- The default database is SQLite at `db.sqlite3`.
- The code currently allows all hosts and CORS origins for development convenience.
- Registration creates a matching `UserProfile` automatically.

## License

MIT License.
