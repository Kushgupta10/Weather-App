# Weather App

A simple weather application built with React and Vite. Enter a city name to get the current weather, including temperature, humidity, wind speed, and a weather icon.

## Features
- Search for current weather by city name
- Displays temperature, humidity, wind speed, and weather icon
- Responsive and modern UI
- Default weather for Goa on load

## Technologies Used
- [React](https://react.dev/)
- [Vite](https://vitejs.dev/)
- [OpenWeatherMap API](https://openweathermap.org/api)

## Getting Started

### Prerequisites
- Node.js and npm installed
- OpenWeatherMap API key

### Installation
1. Clone the repository:
	```sh
	git clone <repository-url>
	cd weather-app
	```
2. Install dependencies:
	```sh
	npm install
	```
3. Create a `.env` file in the root directory and add your OpenWeatherMap API key:
	```env
	VITE_APP_ID=your_openweathermap_api_key
	```
4. Start the development server:
	```sh
	npm run dev
	```
5. Open [http://localhost:5173](http://localhost:5173) in your browser.

## Project Structure
```
weather-app/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── Weather.jsx
│   │   └── Weather.css
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## License
This project is licensed under the MIT License.
