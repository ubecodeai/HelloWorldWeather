# Hello World Weather

A simple React.js web application that provides weather information and AI-powered weather insights using the OpenWeatherMap API.

## Description

Hello World Weather is an interactive weather application that allows users to explore weather conditions across different cities worldwide. The app features AI-powered weather assistance, enabling users to ask natural language questions about weather conditions and receive intelligent responses powered by OpenWeatherMap's AI capabilities.

## Features

- **Default Weather Display** - Shows weather for Los Angeles, CA by default
- **City Selection** - Choose from popular cities via dropdown or manually enter custom locations
- **AI Weather Assistant** - Ask natural language questions about weather conditions
- **Interactive Navigation** - Easy-to-use interface for accessing different app features
- **Real-time Weather Data** - Current weather information powered by OpenWeatherMap API
- **Location Validation** - Automatic validation of entered city names
- **Responsive Design** - Web browser-optimized interface

## Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn package manager
- OpenWeatherMap API key

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/hello-world-weather.git
cd hello-world-weather
```

2. Install dependencies:
```bash
npm install
```

3. Create a configuration file for your API key:
```bash
cp src/config/default.json.example src/config/default.json
```

4. Add your OpenWeatherMap API key to the configuration file:
```json
{
  "defaultLocation": {
    "city": "Los Angeles",
    "state": "California",
    "country": "USA"
  },
  "apiKey": "your_openweathermap_api_key_here"
}
```

### Setup

1. Sign up for a free API key at [OpenWeatherMap](https://openweathermap.org/api)
2. Enable the One Call API 3.0 and AI Weather Assistant features
3. Update your configuration file with the API key

## Usage

### Running the Application

Start the development server:
```bash
npm start
```

The application will open in your web browser at `http://localhost:3000`.

### Using the Weather App

1. **View Default Weather** - The app starts by showing weather for Los Angeles, CA
2. **Select a City** - Use the dropdown menu to choose from popular cities or manually enter a city name
3. **Ask Weather Questions** - Use the AI prompt field to ask questions like:
   - "Will it rain tomorrow?"
   - "What should I wear today?"
   - "Is it a good day for outdoor activities?"
4. **Navigate Features** - Use the navigation menu to access different sections of the app

## Configuration

### Environment Variables

Create a `.env` file in the root directory:

```env
REACT_APP_OPENWEATHER_API_KEY=your_api_key_here
REACT_APP_DEFAULT_CITY=Los Angeles
```

### Default Configuration

The app uses a `default.json` configuration file located in the `src/config/` directory:

```json
{
  "defaultLocation": {
    "city": "Los Angeles",
    "state": "California",
    "country": "USA"
  }
}
```

## API Integration

This application integrates with:

- **OpenWeatherMap Current Weather API** - For real-time weather data
- **OpenWeatherMap One Call API 3.0** - For detailed weather information
- **OpenWeatherMap AI Weather Assistant** - For intelligent weather queries

For more information about the AI capabilities, visit: https://openweathermap.org/api/one-call-3#ai_weather_assistant

## Project Structure

```
hello-world-weather/
├── src/
│   ├── components/
│   │   ├── Weather/
│   │   ├── Navigation/
│   │   └── PromptField/
│   ├── config/
│   │   └── default.json
│   ├── services/
│   │   └── weatherAPI.js
│   └── App.js
├── public/
└── package.json
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [OpenWeatherMap](https://openweathermap.org/) for providing weather data and AI capabilities
- React.js community for the excellent framework and documentation