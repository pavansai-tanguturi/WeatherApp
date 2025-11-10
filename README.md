# WeatherApp 🌤️

A modern iOS weather application built with SwiftUI that provides real-time weather information based on your current location.

## Features

- 📍 **Location-based Weather**: Automatically detects your current location and displays weather information
- 🌡️ **Real-time Data**: Fetches current weather data from OpenWeatherMap API
- 🎨 **Modern UI**: Clean, intuitive interface built with SwiftUI
- 🌙 **Dark Theme**: Optimized for dark mode with a beautiful gradient background
- 📱 **Native iOS**: Built specifically for iOS using native frameworks

## Screenshots

*Add screenshots of your app here*

## Requirements

- iOS 15.0+
- Xcode 14.0+
- Swift 5.7+

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/pavansai-tanguturi/WeatherApp.git
   cd WeatherApp
   ```

2. **Open in Xcode**
   ```bash
   open WeatherApp.xcodeproj
   ```

3. **Build and Run**
   - Select a target device (iPhone simulator or physical device)
   - Press `Cmd + R` or click the Run button

## API Configuration

This app uses the OpenWeatherMap API to fetch weather data. The API key is currently hardcoded in the project for demonstration purposes.

**For production use:**
1. Get your API key from [OpenWeatherMap](https://openweathermap.org/api)
2. Replace the API key in `WeatherManager.swift`:
   ```swift
   // Replace this line in WeatherManager.swift
   "https://api.openweathermap.org/data/2.5/weather?lat=\(latitude)&lon=\(longitude)&appid=YOUR_API_KEY&units=metric"
   ```

## Project Structure

```
WeatherApp/
├── WeatherApp/
│   ├── WeatherAppApp.swift         # Main app entry point
│   ├── Views/
│   │   ├── ContentView.swift       # Main content view and navigation logic
│   │   ├── WelcomeView.swift       # Welcome screen with location permission request
│   │   ├── LoadingView.swift       # Loading animation view
│   │   └── WeatherView.swift       # Main weather display view
│   ├── Managers/
│   │   ├── LocationManager.swift   # Core Location management
│   │   └── WeatherManager.swift    # Weather API calls and data models
│   ├── Components/
│   │   └── WeatherRow.swift        # Reusable weather info row component
│   ├── Extensions.swift            # Swift extensions
│   ├── Modeldata.swift             # Data models
│   ├── weatherData.json            # Sample weather data
│   └── Assets.xcassets/            # App icons and images
├── WeatherApp.xcodeproj/           # Xcode project file
├── WeatherAppTests/                # Unit tests
└── WeatherAppUITests/              # UI tests
```

## Key Components

### LocationManager
Handles location permissions and coordinates using Core Location framework:
- Requests user permission for location access
- Provides current coordinates to weather service
- Manages loading states

### WeatherManager
Manages weather data fetching:
- Makes API calls to OpenWeatherMap
- Handles JSON parsing and error handling
- Returns structured weather data

### Views
- **ContentView**: Main navigation logic between welcome, loading, and weather views
- **WelcomeView**: Prompts user for location permission
- **LoadingView**: Shows loading animation while fetching data
- **WeatherView**: Displays comprehensive weather information

## Permissions

The app requires location permission to function properly:
- **Location Services**: Used to get current coordinates for weather data
- The app will prompt for permission on first launch

## Weather Data

The app displays:
- Current temperature
- Weather condition (sunny, cloudy, rainy, etc.)
- City name
- Additional weather metrics (humidity, wind speed, etc.)
- Current date and time

## Development

### Adding New Features

1. **New Weather Metrics**: Add properties to `ResponseBody` struct in `WeatherManager.swift`
2. **UI Components**: Create new SwiftUI views in the `Views/` or `Components/` directories
3. **Extensions**: Add utility functions in `Extensions.swift`

### Testing

Run unit tests:
```bash
# In Xcode: Cmd + U
# Or from command line:
xcodebuild test -scheme WeatherApp -destination 'platform=iOS Simulator,name=iPhone 15'
```

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author

**Pavan Sai Tanguturi**
- GitHub: [@pavansai-tanguturi](https://github.com/pavansai-tanguturi)

## Acknowledgments

- [OpenWeatherMap](https://openweathermap.org/) for providing the weather API
- Apple's SwiftUI documentation and tutorials
- iOS development community for inspiration and best practices

---

**Note**: Remember to replace the hardcoded API key with your own before deploying to production. Consider using secure storage methods for API keys in production applications.