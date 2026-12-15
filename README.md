Live link : https://react-youtube-vqs2.onrender.com

# YouTube Clone 🎬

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


## 🔑 API Configuration

This project uses the YouTube Data API v3 to retrieve video information.

The API key is accessed through environment variables:

```javascript
export const API_KEY = import.meta.env.VITE_YOUTUBE_API_KEY;
```

Make sure the `.env` file is included in `.gitignore` and never commit your actual API key to GitHub.


## 🎯 Learning Outcomes

- Understanding React components and props.
- Managing state using React Hooks.
- Implementing navigation using React Router.
- Integrating external APIs using Axios.
- Designing responsive interfaces with Material UI and CSS.
- Handling dynamic data and video playback.



---

⭐ If you like this project, consider giving it a star!**
