# Weather App

An offline-first Android weather app built with Kotlin and Jetpack Compose, with live city suggestions, forecasts and air quality data.

## Screenshots

<table width="100%">
  <tr>
    <td width="25%"><img src="https://raw.githubusercontent.com/androidwithabhishek/ABHISHEK-GUPTA-PORTFOLIO/main/assets/images/projects/weather-app/wa1.png" width="100%" alt="Screenshot 1"></td>
    <td width="25%"><img src="https://raw.githubusercontent.com/androidwithabhishek/ABHISHEK-GUPTA-PORTFOLIO/main/assets/images/projects/weather-app/waex3.png" width="100%" alt="Screenshot 2"></td>
    <td width="25%"><img src="https://raw.githubusercontent.com/androidwithabhishek/ABHISHEK-GUPTA-PORTFOLIO/main/assets/images/projects/weather-app/wa2.png" width="100%" alt="Screenshot 3"></td>
    <td width="25%"><img src="https://raw.githubusercontent.com/androidwithabhishek/ABHISHEK-GUPTA-PORTFOLIO/main/assets/images/projects/weather-app/waex1.png" width="100%" alt="Screenshot 4"></td>
  </tr>
  <tr>
    <td width="25%"><img src="https://raw.githubusercontent.com/androidwithabhishek/ABHISHEK-GUPTA-PORTFOLIO/main/assets/images/projects/weather-app/wa3.png" width="100%" alt="Screenshot 5"></td>
    <td width="25%"><img src="https://raw.githubusercontent.com/androidwithabhishek/ABHISHEK-GUPTA-PORTFOLIO/main/assets/images/projects/weather-app/waex2.png" width="100%" alt="Screenshot 6"></td>
    <td width="25%"><img src="https://raw.githubusercontent.com/androidwithabhishek/ABHISHEK-GUPTA-PORTFOLIO/main/assets/images/projects/weather-app/wa5.png" width="100%" alt="Screenshot 7"></td>
    <td width="25%"><img src="https://raw.githubusercontent.com/androidwithabhishek/ABHISHEK-GUPTA-PORTFOLIO/main/assets/images/projects/weather-app/wa6.png" width="100%" alt="Screenshot 8"></td>
  </tr>
  <tr>
    <td width="25%"><img src="https://raw.githubusercontent.com/androidwithabhishek/ABHISHEK-GUPTA-PORTFOLIO/main/assets/images/projects/weather-app/wa8.png" width="100%" alt="Screenshot 9"></td>
    <td width="25%"><img src="https://raw.githubusercontent.com/androidwithabhishek/ABHISHEK-GUPTA-PORTFOLIO/main/assets/images/projects/weather-app/wa7.png" width="100%" alt="Screenshot 10"></td>
    <td width="25%"></td>
    <td width="25%"></td>
  </tr>
</table>

## City Suggestions

As you type a city name, the app shows matching suggestions using the **Geoapify Geocoding Autocomplete API**. Requests are debounced, so the API is not called on every keystroke.

## APIs Used

| API                             | What it does                                         |
| ------------------------------- | ---------------------------------------------------- |
| Geoapify Geocoding Autocomplete | Suggests city names while searching                  |
| OpenWeatherMap Current Weather  | Shows temperature, condition, humidity and pressure  |
| OpenWeatherMap Forecast         | Provides forecast data for the chart                 |
| OpenWeatherMap Air Pollution    | Shows the Air Quality Index (AQI)                    |
| Firebase Auth and Firestore     | Handles sign-in (email and Google) and user profiles |
| Supabase Storage                | Stores profile pictures                              |

## API Keys

1. Get your keys from [OpenWeatherMap](https://openweathermap.org/api) and [Geoapify](https://www.geoapify.com/).
2. Add them in `utils/AppUtils.kt`:
   ```kotlin
   object AppUtils {
       const val APIKEY = "YOUR_OPENWEATHERMAP_API_KEY"
       const val GEOPIFYAPIKEY = "YOUR_GEOAPIFY_API_KEY"
   }
   ```
3. Add your Firebase `google-services.json` file to the `app/` folder.
4. For profile pictures, add your Supabase URL and anon key in `SupabaseClientProvider.kt`.

## Demo

[![Watch Demo on YouTube](https://img.shields.io/badge/Watch%20Demo-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/shorts/vE7cZl4yLxQ)

## Author

**Abhishek Gupta**, Android Developer
[GitHub](https://github.com/androidwithabhishek)
