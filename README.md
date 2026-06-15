# KantoFlix

## Overview
KantoFlix is a premium, cinema-themed React Native mobile application designed to be your personal movie companion. It solves the problem of deciding what to watch by providing an intuitive, beautifully designed interface to browse, search, and discover movies using real-time data from the TMDB API. Built for movie enthusiasts, it offers a seamless catalog browsing experience on both iOS and Android platforms.

## Live Demo
Not yet deployed

## Screenshots
![Login Screen](./screenshots/login.png)
![Home Page](./screenshots/home.png)
![Discover Page](./screenshots/discover.png)
![Movie Details](./screenshots/details.png)

*(Add your screenshots to a /screenshots folder in the root)*

## Features

### Authentication Flow (UI only)
- **Login Screen:** Clean email/password login interface.
- **Social Login:** Placeholders for Facebook and Google sign-in.
- **Sign Up Form:** Interactive bottom sheet modal for new account creation.

### Home Dashboard (`/(tabs)/index`)
- **Dynamic Greetings:** Changes based on the time of day.
- **Smart Search:** Filter movies instantly by title, overview, or genre.
- **Category Tabs:** Quickly switch between All, Now Playing, Popular, Top Rated, and Upcoming movies.
- **Movie Grid:** 2-column layout displaying movie posters, release years, genres, and content ratings.
- **Pull-to-Refresh:** Easily reload the latest movie data.

### Discover Screen (`/(tabs)/explore`)
- **Category Cards:** Visually distinct cards to browse specific movie genres/categories.
- **Trending Section:** Horizontal scrolling list of featured movies with backdrop images.
- **Filtered List:** Vertical list of movies for the selected category with detailed metadata.

### Movie Details (`/movie/[id]`)
- **Immersive Hero Header:** Displays movie backdrop image with a sleek gradient overlay.
- **Detailed Metadata:** Shows release date, category, content rating, and genres.
- **Synopsis:** Full movie overview text.
- **Trailers:** Deep link integration to search and watch the official trailer on YouTube.
- **Apple TV Link:** Opens the movie on Apple TV if a store URL is available.

### Data & State Management
- **TMDB Integration:** Fetches real-time movie data from the TMDB API.
- **Local Fallback:** Automatically falls back to a curated local dataset (`data/movies.ts`) if the TMDB API key is missing or invalid.
- **Global State:** Uses React Context and `useReducer` to manage loading, error, and filtering states globally.

## Tech Stack

| Category       | Technology |
|----------------|------------|
| Frontend       | React Native (0.81.5), React (19.1.0) |
| Framework      | Expo (~54.0.33) |
| Navigation     | Expo Router (~6.0.23), React Navigation |
| Styling        | React Native StyleSheet (Custom dark cinema theme) |
| Animation      | React Native Animated, Reanimated |
| Build Tool     | Expo CLI / TypeScript |
| Deployment     | EAS (Expo Application Services) |

## Project Structure

```text
c:\AppAPK_Johnray/
├── app/                  # Main application routes (Expo Router)
│   ├── (tabs)/           # Bottom tab screens (Home, Discover)
│   ├── movie/            # Dynamic routes for movie details
│   ├── _layout.tsx       # Root layout and navigation config
│   ├── login.tsx         # Authentication screen
│   └── welcome.tsx       # Initial onboarding/welcome screen
├── assets/               # Static assets (images, fonts)
├── components/           # Reusable UI components
├── constants/            # App constants (Colors, API keys)
├── data/                 # Local fallback movie data
├── hooks/                # Custom React hooks
├── store/                # Global state management (MovieContext)
├── types/                # TypeScript type definitions
└── utils/                # Helper functions
```

## Database Schema
*This project does not currently use a local database. It relies on the TMDB API for data and a local TypeScript file (`data/movies.ts`) as a fallback.*

## Local Setup Instructions

### Prerequisites
- Node.js
- npm (Node Package Manager)
- Expo Go app on your physical device, or an iOS Simulator / Android Emulator installed.

### Installation Steps
1. Clone the repository to your local machine.
2. Navigate to the project directory and install dependencies:
   ```bash
   npm install
   ```
3. Open `constants/api-keys.ts` and replace the placeholder with your actual TMDB API Key. (If you skip this, the app will use the local fallback data).
4. Start the Expo development server:
   ```bash
   npm start
   ```
5. Press `a` to open the app in an Android emulator, `i` to open in an iOS simulator, or scan the QR code with the Expo Go app on your phone.

### Environment Variables
This project stores API keys in a constant file instead of an `.env` file. You will need to update `constants/api-keys.ts` (if it exists) to include your TMDB key:
```typescript
export const TMDB_API_KEY = "YOUR_TMDB_API_KEY_HERE";
```

## Deployment
The project is configured to be deployed using EAS (Expo Application Services), as indicated by the `eas.json` file. 
To build and deploy the application:
1. Install the EAS CLI: `npm install -g eas-cli`
2. Log in to your Expo account: `eas login`
3. Configure the project: `eas build:configure`
4. Build the app for your target platform (e.g., Android or iOS): `eas build --profile preview`

## Author
Dexter Balbuena
3rd Year IT Student — FSUU University
Open to freelance: Full-Stack · UI/UX · AI Projects

## License
MIT License
