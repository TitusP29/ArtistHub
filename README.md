# ArtistHub
# 🎵 ArtistHub

**Your Music Career. One Platform.**

ArtistHub is a web-based music management platform designed for independent artists, singers and musicians. It provides a centralised workspace where artists can manage their music, organise lyrics, track performances and bookings, monitor music statistics and access AI-powered songwriting assistance.

The goal is to simplify music career management by bringing essential tools into one platform.

---

## 🚀 Features

### 🎼 Music Management
- Create and manage music projects.
- Organise songs and music releases.
- Store song information and metadata.
- Manage music production progress.

### 📝 Lyrics Management
- Write, edit and save song lyrics.
- Organise lyrics by music project.
- Keep all songwriting content in one place.

### 📅 Performance & Booking Management
- Schedule upcoming performances.
- Manage event and booking information.
- Track performance dates and locations.
- Monitor booking status.

### 📊 Music Statistics
- Monitor music performance statistics.
- View music-related analytics.
- Track audience engagement and growth.

### 🤖 AI Songwriting Assistant
- Generate songwriting ideas.
- Explore lyrics and creative concepts.
- Get assistance with rhymes and song structures.
- Overcome creative blocks.

### 🔐 Authentication & Security
- User registration and login.
- Password hashing using bcrypt.
- JWT-based authentication.
- Protected application routes.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| JavaScript / TypeScript | Application logic |
| Tailwind CSS | User interface styling |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Database |
| Mongoose | Database modelling |
| JWT | Authentication |
| bcryptjs | Password hashing |
| Axios | API communication |
| Gemini API | AI integration |

---

## 📁 Project Structure

```text
ArtistHub/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── contexts/
│   │   ├── services/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── lib/
│   │   └── server.js
│   ├── .env
│   └── package.json
│
└── README.md
```

*Note: The structure above is a suggested layout and can be adjusted to match the actual project.*

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

```bash
cd ArtistHub
```

### 2. Install frontend dependencies

```bash
cd frontend
npm install
```

### 3. Install backend dependencies

Open another terminal:

```bash
cd backend
npm install
```

### 4. Configure environment variables

Create a `.env` file inside the backend directory.

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
GEMINI_API_KEY=your_gemini_api_key
NODE_ENV=development
```

Never commit your `.env` file to GitHub.

### 5. Run the backend

```bash
cd backend
npm run dev
```

Backend runs at:

`http://localhost:3000`

### 6. Run the frontend

```bash
cd frontend
npm run dev
```

Frontend runs at:

`http://localhost:5173`

---

## 🔑 Environment Variables

| Variable | Description |
|---|---|
| PORT | Backend server port |
| MONGO_URI | MongoDB Atlas connection string |
| JWT_SECRET | Secret used for JWT authentication |
| GEMINI_API_KEY | Google Gemini API key |
| NODE_ENV | Application environment |

---

## 🌐 Application Architecture

ArtistHub follows a client-server architecture.

1. **Frontend:** React provides the user interface and communicates with the backend through API requests.
2. **Backend:** Node.js and Express handle business logic, authentication and API endpoints.
3. **Database:** MongoDB stores user accounts, songs, lyrics, bookings and other application data.
4. **AI Integration:** Gemini API provides AI-powered songwriting assistance.

---

## 🔮 Future Improvements

- Music streaming platform integration.
- Spotify and YouTube analytics integration.
- Audio file uploads and storage.
- Collaboration between artists and producers.
- Advanced AI songwriting features.
- Music release planning and distribution tracking.
- Mobile application support.

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push your branch.
5. Submit a pull request.

---

## 📄 License

This project is currently under development. Licensing information will be added when the project license is finalised.

---

**ArtistHub – Everything an independent artist needs to manage their music career in one place.** 🎶
