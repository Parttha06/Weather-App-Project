# ☁️ Glassmorphic Weather App

A modern, minimalist Weather Dashboard built with vanilla JavaScript and the OpenWeatherMap API. This project features a "Glassmorphism" UI—using frosted-glass effects and semi-transparent layers to create a sleek, airy aesthetic.

## 🖼️ Preview
![Weather App Dashboard Preview](https://github.com/user-attachments/assets/08afd4eb-e195-4d44-9d59-9554de2f98e3
)

---

## 🎯 Project Overview
This was a practice project focused on mastering **API integration** and **Asynchronous JavaScript (Fetch/Async-Await)**. The app allows users to search for any city globally and receive real-time weather data instantly.

## ✨ Key Features
* **Real-time Data:** Fetches live weather updates using the OpenWeatherMap API.
* **City Search:** Interactive search bar to look up current conditions for any city.
* **Glassmorphism UI:** A high-end visual style featuring `backdrop-filter: blur()`, subtle borders, and transparent gradients.
* **Essential Metrics:** Displays temperature, humidity, and weather descriptions.

## 🛠️ Technical Highlights

### API Integration
I used the `fetch()` API to handle asynchronous requests. Here is the core logic used to retrieve city data:

```javascript
async function getWeather(city) {
  const response = await fetch(`https://api.openweathermap.org/data/2.5/weather?q=${city}&units=metric&appid=${apiKey}`);
  const data = await response.json();
  updateUI(data);
}
