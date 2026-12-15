Live link : https://react-youtube-vqs2.onrender.com

**# YouTube Clone 🎬

A responsive YouTube Clone built using **React.js and Material UI**, inspired by the original YouTube interface. This project allows users to explore videos, search for content, browse different categories, and watch selected videos through an embedded YouTube player.

## 🚀 Features

- **YouTube-like UI:** Modern and attractive interface inspired by YouTube.
- **Video Feed:** Display videos dynamically using the YouTube Data API v3.
- **Category Navigation:** Browse videos by categories such as Music, Gaming, React, Sports, Technology, and more.
- **Search Functionality:** Search for videos based on keywords.
- **Video Playback:** Click on any video thumbnail to open and play the selected video.
- **Video Details:** Display video title, channel name, and view count.
- **Responsive Design:** Supports desktop and mobile screen sizes.
- **Loading Indicator:** Displays a loading animation while fetching videos.

## 🛠️ Technologies Used

- React.js
- JavaScript
- Material UI (MUI)
- CSS3
- React Router DOM
- Axios
- YouTube Data API v3
- Vite

## 📂 Project Structure

```text
react_youtube/
│
├── public/
│
├── src/
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── Sidebar.jsx
│   │   ├── SearchBar.jsx
│   │   ├── Videos.jsx
│   │   └── VideoCard.jsx
│   │
│   ├── pages/
│   │   ├── Feed.jsx
│   │   ├── SearchFeed.jsx
│   │   └── VideoDetail.jsx
│   │
│   ├── utils/
│   │   ├── constants.js
│   │   └── fetchFromAPI.js
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── .env
├── .gitignore
├── package.json
└── README.md
```

## ⚙️ Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/krishnapriya609/react_youtube.git
```

**2. Navigate to the project folder**

```bash
cd react_youtube
```

**3. Install dependencies**

```bash
npm install
```

**4. Configure the YouTube API key**

Create a `.env` file in the root directory and add:

```env
VITE_YOUTUBE_API_KEY=YOUR_API_KEY
```

Replace `YOUR_API_KEY` with your YouTube Data API v3 key.

**5. Run the development server**

```bash
npm run dev
```

Open the local URL provided by Vite in your browser.

## 🔑 API Configuration

This project uses the YouTube Data API v3 to retrieve video information.

The API key is accessed through environment variables:

```javascript
export const API_KEY = import.meta.env.VITE_YOUTUBE_API_KEY;
```

Make sure the `.env` file is included in `.gitignore` and never commit your actual API key to GitHub.

## 🌐 Live Demo

Add your deployed website URL here.

## 📸 Screenshots

Add screenshots of your homepage, search results, and video playback page here.

## 🎯 Learning Outcomes

- Understanding React components and props.
- Managing state using React Hooks.
- Implementing navigation using React Router.
- Integrating external APIs using Axios.
- Designing responsive interfaces with Material UI and CSS.
- Handling dynamic data and video playback.



---

⭐ If you like this project, consider giving it a star!**
