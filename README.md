# HelloWorldWeather

A simple React.js weather application that combines traditional weather data with AI-powered weather insights using the OpenWeather API. Ask any weather-related question and get intelligent responses about weather conditions around the world.

## Features

- 🌤️ **Real-time Weather Data** - Current weather information for any city worldwide
- 🤖 **AI Weather Assistant** - Ask natural language questions about weather conditions
- 🏙️ **City Selection** - Choose from popular cities or manually enter any location
- 🌍 **Global Coverage** - Weather data for locations worldwide
- 📱 **Web-based Interface** - Runs in any modern web browser
- 🎯 **Default Location** - Pre-configured to show Los Angeles weather on startup
- 🔍 **City Validation** - Automatic validation of entered city names

## Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn package manager
- OpenWeather API key

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/HelloWorldWeather.git
cd HelloWorldWeather
```

2. Install dependencies:
```bash
npm install
```

3. Create a `default.json` configuration file in the project root:
```json
{
  "defaultLocation": {
    "city": "Los Angeles",
    "state": "California",
    "country": "USA"
  }
}
```

4. Set up your OpenWeather API key:
```bash
# Create a .env file in the project root
echo "REACT_APP_OPENWEATHER_API_KEY=your_api_key_here" > .env
```

### Getting an OpenWeather API Key

1. Visit [OpenWeather API](https://openweathermap.org/api)
2. Sign up for a free account
3. Generate an API key
4. Enable the "One Call API 3.0" which includes AI Weather Assistant capabilities

## Usage

### Starting the Application

```bash
npm start
```

The application will open in your browser at `http://localhost:3000`.

### Basic Usage

1. **View Default Weather**: The app starts by showing weather for Los Angeles
2. **Select a City**: Use the dropdown to choose from popular cities or manually enter a city name
3. **Ask Weather Questions**: Use the prompt field to ask AI-powered questions like:
   - "Will it rain tomorrow?"
   - "Should I wear a jacket today?"
   - "What's the best time to go for a run?"
4. **Navigate**: Use the navigation menu to switch between different sections of the app

### Example Prompts

- "What should I wear today?"
- "Is it a good day for outdoor activities?"
- "How does today's weather compare to yesterday?"
- "Will I need an umbrella this week?"

## Configuration

### Environment Variables

Create a `.env` file in the project root:

```env
REACT_APP_OPENWEATHER_API_KEY=your_openweather_api_key
REACT_APP_DEFAULT_CITY=Los Angeles
```

### Configuration Files

- `default.json` - Contains the default location settings
- `.env` - Environment variables for API keys and configuration

## Project Structure

```
HelloWorldWeather/
├── public/
├── src/
│   ├── components/
│   │   ├── WeatherDisplay/
│   │   ├── CitySelector/
│   │   ├── PromptField/
│   │   └── Navigation/
│   ├── services/
│   │   └── openWeatherService.js
│   ├── utils/
│   └── App.js
├── default.json
├── package.json
└── README.md
```

## API Integration

This application uses the OpenWeather API with the following endpoints:

- **Current Weather API**: For real-time weather data
- **One Call API 3.0**: For detailed weather information
- **AI Weather Assistant**: For intelligent weather insights

Learn more about the AI capabilities: [OpenWeather AI Weather Assistant](https://openweathermap.org/api/one-call-3#ai_weather_assistant)

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines

- Follow React.js best practices
- Ensure all city inputs are validated
- Test AI prompts with various question types
- Maintain responsive design principles

## Troubleshooting

### Common Issues

- **API Key Errors**: Ensure your OpenWeather API key is valid and has the correct permissions
- **City Not Found**: The app validates city names - try alternative spellings or include state/country
- **AI Responses**: Make sure your API key includes access to the One Call API 3.0 with AI features

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [OpenWeather API](https://openweathermap.org/) for weather data and AI capabilities
- React.js community for the excellent framework and resources