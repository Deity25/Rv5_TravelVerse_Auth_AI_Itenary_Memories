# Rv5_Travel (Full Stack)

Minimalist + colorful travel planning platform with **Calibri-first UI**, built for:
- Admin-first onboarding
- Member access control
- OTP login (email/SMS)
- Trip planning (itinerary, expenses, media, chat, map)
- PostgreSQL storage
- Automatic media upload to **Google Drive** (or local fallback)
- Realtime trip chat via Socket.IO

## Architecture

- `backend/` -> Express API + PostgreSQL + OTP + Drive upload + realtime socket
- `frontend/` -> Vanilla JS UI (served by backend)
- `backend/db/schema.sql` -> database schema

## 1) PostgreSQL Setup

Create database:

```bash
createdb rv5_travel
```

Apply schema:

```bash
cd /tmp/Rv5_Travel/backend
cp .env.example .env
# set DATABASE_URL in .env
npm install
npm run db:schema
```

Example `DATABASE_URL`:

```env
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/rv5_travel
```

## 2) Run App

```bash
cd /tmp/Rv5_Travel/backend
npm install
npm run dev
```

Open:
- `http://localhost:5555`

Backend serves frontend directly.

## 3) Admin First Login Flow

1. If no admin exists, first screen shows **Create Admin Account**.
2. Create admin account.
3. Admin can add members and set access permissions.
4. Members login using OTP (email or phone).

## 4) Member OTP (Real Delivery)

### Email OTP (SMTP)
Set in `backend/.env`:

```env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=app_password
SMTP_FROM="Rv5 Travel <your_email@gmail.com>"
```

### SMS OTP (Twilio)
Set in `backend/.env`:

```env
TWILIO_ACCOUNT_SID=...
TWILIO_AUTH_TOKEN=...
TWILIO_PHONE=+1...
```

### Dev Mode
If providers are not configured, OTP is logged and returned when:

```env
DEV_EXPOSE_OTP=true
```

## 5) Google Drive Auto Upload (Admin Drive)

To auto-upload media to Drive:

```env
GOOGLE_SERVICE_ACCOUNT_JSON={...json...}
GOOGLE_DRIVE_FOLDER_ID=your_folder_id
```

Important:
- Create a folder in admin Google Drive.
- Share that folder with service account email as **Editor**.
- Then every media upload goes to that folder automatically.

If Drive is not configured, files go to local backend `/uploads` folder.

## 6) Core Features Implemented

- Admin bootstrap account
- Admin login (email/phone + password)
- Member OTP login (email/phone)
- Add member + set permissions
- Enable/disable member access
- Create trip
- Invite member to trip by email/phone
- Real AI itinerary generation (OpenAI API)
- Expense management and totals
- Media upload (photo/video)
- Group chat (realtime)
- Map + place explorer panel

## 6.1) Real AI Itinerary (OpenAI)

Set in `backend/.env`:

```env
OPENAI_API_KEY=your_openai_key
OPENAI_MODEL=gpt-4.1-mini
```

Then `Generate` button calls backend endpoint:

- `POST /api/trips/:tripId/generate-itinerary`

This sends trip destination, date range, member count, and user preferences to AI and stores a fresh day-wise itinerary in PostgreSQL.

## 7) Permissions Model

Admin controls member permissions:
- `canAccess`
- `canCreateTrip`
- `canInvite`
- `canUploadMedia`
- `canChat`

## 8) Move Project to Your Folder

Current location:

- `/tmp/Rv5_Travel`

Move it to your requested path:

```bash
cp -R /tmp/Rv5_Travel "/Users/gaurishankarvhadle/Documents/SG_Aagnam/Rv5_Travel"
```

(Your SG_Aagnam folder had OS permission restrictions in this session, so project was created in `/tmp`.)
