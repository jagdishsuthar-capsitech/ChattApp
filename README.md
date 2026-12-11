# QuickChat

QuickChat is a full-stack, real-time messaging app by Jagdish. The frontend is a React single-page application, and the backend provides a REST API and Socket.IO events for live chat.

## Features

- Sign up, log in, and authenticate with JSON Web Tokens (JWT)
- Browse other users and chat one-to-one
- Send text and image messages
- See online status, typing indicators, and read receipts
- Edit or delete messages you sent
- Update your profile and profile picture
- Store users and messages in MongoDB; store uploaded images in Cloudinary

## Technologies

| Area | Technologies |
| --- | --- |
| Frontend | React 19, Vite 8, React Router 7, Tailwind CSS 4 |
| Frontend utilities | Axios, Socket.IO Client, Emoji Mart, React Hot Toast |
| Backend | Node.js (ES modules), Express 5, Socket.IO |
| Database | MongoDB with Mongoose |
| Authentication | JSON Web Token (JWT), bcryptjs |
| Image storage | Cloudinary |

## Requirements

- Node.js supported by Vite 8 (Node.js 20.19+ or 22.12+)
- npm
- A MongoDB database (local or MongoDB Atlas)
- A Cloudinary account to enable image uploads and profile pictures

## Run locally

Use two terminals opened from the `QuickChat` project folder.

### 1. Configure the backend

In PowerShell:

```powershell
cd server
Copy-Item .env.example .env
npm install
```

Edit `server/.env` and set your MongoDB connection string and a private JWT secret. Add your Cloudinary credentials to enable image uploads.

### 2. Start the backend

In the first terminal:

```powershell
cd server
npm run server
```

The API and Socket.IO server run at `http://localhost:5000` by default. Check `http://localhost:5000/api/status` to confirm it is responding.

### 3. Configure and start the frontend

In the second terminal:

```powershell
cd client
Copy-Item .env.example .env
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`). Keep the backend terminal running while using the app.

If you use a different backend port or host, update `VITE_BACKEND_URL` in `client/.env` to the backend's base URL, then restart Vite.

## Environment variables

### `server/.env`

See [`server/.env.example`](./server/.env.example).

| Variable | Required | Purpose |
| --- | --- | --- |
| `MONGODB_URI` | Yes | MongoDB connection URI |
| `JWT_SECRET` | Yes | Secret used to sign and verify auth tokens; use a long, random value |
| `CLOUDINARY_CLOUD_NAME` | For image uploads | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | For image uploads | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | For image uploads | Cloudinary API secret |
| `PORT` | No | API port; defaults to `5000` |
| `NODE_ENV` | No | Runtime mode; use `development` locally |

### `client/.env`

See [`client/.env.example`](./client/.env.example).

| Variable | Required | Purpose |
| --- | --- | --- |
| `VITE_BACKEND_URL` | Yes | Base URL used by the browser for API requests and Socket.IO |

Vite exposes variables prefixed with `VITE_` to browser code. Do not put secrets in `client/.env`.

The `.env` files are ignored by Git. Keep real credentials private and do not commit them.

## Available commands

Run commands from the relevant folder:

| Folder | Command | Description |
| --- | --- | --- |
| `client` | `npm run dev` | Start the Vite development server |
| `client` | `npm run build` | Create the production frontend build |
| `client` | `npm run preview` | Preview the production build locally |
| `client` | `npm run lint` | Run Oxlint |
| `server` | `npm run server` | Start the backend with Nodemon |
| `server` | `npm start` | Start the backend with Node.js |

## Project structure

```text
QuickChat/
├── client/                 # React + Vite frontend
│   ├── context/            # Authentication and chat state
│   └── src/                # Pages, components, styles, and assets
└── server/                 # Express + Socket.IO backend
    ├── controllers/        # API request handlers
    ├── middleware/         # JWT route protection
    ├── models/             # Mongoose models
    └── routes/              # Authentication and message API routes
```

## Troubleshooting

- **MongoDB connection fails:** verify `MONGODB_URI`, network access, and database credentials.
- **Login or authenticated requests fail:** verify `JWT_SECRET` is set and that the frontend is using the correct backend URL.
- **Image uploads fail:** verify all three Cloudinary variables are set in `server/.env`.
- **Frontend cannot connect:** make sure the backend is running and `VITE_BACKEND_URL` has no trailing path such as `/api`.

