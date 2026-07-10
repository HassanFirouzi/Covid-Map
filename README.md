# 🦠 Covid Map

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/Redux%20Toolkit-8A2BE2?logo=redux&logoColor=white)
![React Redux](https://img.shields.io/badge/React%20Redux-764ABC?logo=redux&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/TailwindCSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?logo=axios&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router-CA4245?logo=reactrouter&logoColor=white)
![React Icons](https://img.shields.io/badge/React%20Icons-E91E63?logo=react&logoColor=white)
![React Simple Maps](https://img.shields.io/badge/React%20Simple%20Maps-0F9D58?logo=googlemaps&logoColor=white)
![Millify](https://img.shields.io/badge/Millify-FF9800)
![Jest](https://img.shields.io/badge/Jest-C21325?logo=jest&logoColor=white)
![Testing Library](https://img.shields.io/badge/Testing%20Library-E33332?logo=testinglibrary&logoColor=white)

A modern and responsive **Covid-19 Tracking Dashboard** built with **React.js**. The application provides worldwide Covid-19 statistics, interactive country visualization, and detailed country-specific information using two different REST APIs.

Users can explore global statistics, visualize countries on an interactive world map, and access detailed Covid information for each selected country.

---

## 🚀 Live Features

- 🌍 Worldwide Covid-19 statistics
- 📊 Global summary cards
- 🗺️ Interactive world map
- 🌐 Country selection
- 📍 Country-specific Covid statistics
- 🏳️ Country information (flag, capital, population, currency, continent)
- ⚡ Fast API requests with Axios
- 📱 Fully Responsive Design
- 🔄 Redux Toolkit State Management
- 🧪 Unit & Component Testing (Jest + React Testing Library)
- ⚠️ Error handling
- ⏳ Loading states

---

## Interactive World Map

Users can select any country directly from the map.

---

## Country Detail Page

Detailed Covid information together with country information.

---

# 🛠️ Technologies

| Technology            | Description             |
| --------------------- | ----------------------- |
| React.js              | UI Development          |
| Redux Toolkit         | Global State Management |
| React Redux           | Redux Integration       |
| React Router DOM      | Routing                 |
| Axios                 | HTTP Requests           |
| Tailwind CSS          | Styling                 |
| React Icons           | Icons                   |
| React Simple Maps     | Interactive World Map   |
| Millify               | Number Formatting       |
| Jest                  | Unit Testing            |
| React Testing Library | Component Testing       |

---

# 📂 Project Structure

```
src
│
├── __tests__
│   ├── content.test.jsx
│   ├── header.test.jsx
│   ├── item.test.jsx
│   └── statistics.test.jsx
│
├── assets
│
├── components
│   ├── error
│   ├── header
│   └── loader
│
├── pages
│   ├── home
│   └── detail
│
├── redux
│   ├── actions.js
│   ├── detail-slice.js
│   └── store.js
│
├── utils
│   ├── api.js
│   └── constants.js
│
├── App.jsx
├── main.jsx
└── index.css
```

---

# 📡 APIs

## Global Covid Statistics

```
https://rapidapi.com/axisbits-axisbits-default/api/covid-19-statistics
```

Provides worldwide Covid statistics.

---

## Country Covid API

```
https://covid-api.com/api/
```

Used for country-specific Covid information.

---

# 🧪 Testing

The project includes automated tests to ensure component reliability and application stability.

### Tested Components

- ✅ Header
- ✅ Statistics
- ✅ Content
- ✅ Item Components

Testing stack:

- Jest
- React Testing Library

---

# 📦 Dependencies

```json
{
  "axios": "",
  "react-router-dom": "",
  "react-icons": "",
  "tailwindcss": "",
  "millify": "",
  "react-simple-maps": "",
  "@reduxjs/toolkit": "",
  "react-redux": "",
  "@testing-library/react": "",
  "jest": ""
}
```

---

# ✨ Features

- Interactive World Map
- Global Covid Dashboard
- Country Detail Page
- Responsive Design
- API Integration
- Redux Toolkit Architecture
- Component Based Structure
- Error Handling
- Loading Management
- Unit Testing
- Clean Folder Structure

---

## 🎥 Preview

![Screen Gif](Covid.gif)
