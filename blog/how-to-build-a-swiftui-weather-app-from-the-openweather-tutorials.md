# How to Build a SwiftUI Weather App from the OpenWeather Tutorials

In this tutorial we will learn how to assemble the OpenWeather series into a small SwiftUI app that asks for location and shows the current forecast. The sample vendors `APIClient` as ordinary source files—no package manager step—so you can open the project, paste a key, and run. This also wraps up the OpenWeather tutorial series.

## The Series

Start with the weather response itself, then the client, typed query, and GPS:

1. [How to Retrieve the Current Weather Forecast from OpenWeather](/how-to-retrieve-the-current-weather-forecast-from-openweather)
2. [How to Build a Bare-Bones Async JSON Client in Swift](/how-to-build-a-bare-bones-async-json-client-in-swift)
3. [How to Type OpenWeather Query Items in a Swift API Client](/how-to-type-openweather-query-items-in-a-swift-api-client)
4. [How to Request Location Permission and Read GPS Coordinates on iOS](/how-to-request-location-permission-and-read-gps-coordinates-on-ios)

Alongside those posts, keep the key out of git with [How to Keep API Keys Out of Source Control](/how-to-keep-api-keys-out-of-source-control)—the sample uses the `.xcconfig` + Info.plist path from that article.

## The Sample

Clone [OpenWeatherSample](https://github.com/iliaskarim/OpenWeatherSample), open `OpenWeatherSample.xcodeproj`, paste your OpenWeather API key into `Secrets.xcconfig`, and run. On the Simulator, set **Features → Location** before the first refresh.

Most of the target is code you already wrote in the series:

- `Vendor/APIClient.swift` — [APIClient](https://github.com/iliaskarim/APIClient) sources, compiled into the app
- `CurrentWeather` and `CurrentWeatherQuery` — the models from the client and typed-query posts
- `WeatherConfig` — the `.xcconfig` loader from the keys post
- `LocationProvider` — the Core Location wrapper from the location post

What the sample adds is a SwiftUI shell around that call site: an `@main` app entry, a small model object that publishes loading state, and a view that renders the forecast.

## Wiring for SwiftUI

`WeatherModel` owns the client, the location provider, and the weather endpoint. Its `init` matches the decoder and `APIClient` setup from the client post. `load()` is the location-post call site, with `phase` updates so the UI can show progress or an error:

```swift
@MainActor
final class WeatherModel: ObservableObject {
  enum Phase {
    case idle
    case loading
    case loaded(CurrentWeather)
    case failed(String)
  }

  @Published private(set) var phase: Phase = .idle

  private let client: APIClient
  private let provider = LocationProvider()
  private let weatherEndpoint = Endpoint<CurrentWeatherQuery, Void, CurrentWeather>(
    path: "data/2.5/weather"
  )

  init() {
    let decoder = JSONDecoder()
    decoder.keyDecodingStrategy = .convertFromSnakeCase

    client = APIClient(
      baseURL: URL(string: "https://api.openweathermap.org")!,
      decoder: decoder
    )
  }

  func load() async {
    phase = .loading
    do {
      let coordinate = try await provider.coordinate()

      let query = CurrentWeatherQuery(
        appid: WeatherConfig.apiKey,
        lat: coordinate.latitude,
        lon: coordinate.longitude,
        units: "imperial"
      )

      let forecast: CurrentWeather = try await client.response(
        endpoint: weatherEndpoint,
        queryItems: query
      )
      phase = .loaded(forecast)
    } catch is LocationError {
      phase = .failed(
        "Location access is off. Enable it in Settings → Privacy & Security → Location Services, then try again."
      )
    } catch {
      phase = .failed(error.localizedDescription)
    }
  }
}
```

`ContentView` holds that model in a `@StateObject`, kicks off `load()` from `.task`, and switches on `phase` for loading, success, and failure. The success path is a short `ForecastView` that prints place, temperature, humidity, and the OpenWeather icon URL from the first [retrieve](/how-to-retrieve-the-current-weather-forecast-from-openweather) post:

```swift
AsyncImage(
  url: URL(string: "https://openweathermap.org/img/wn/\(icon)@2x.png")
) { image in
  image.resizable().scaledToFit()
} placeholder: {
  ProgressView()
}
.frame(width: 100, height: 100)
```

`OpenWeatherSampleApp` is the usual `@main` `App` that hosts `ContentView` in a `WindowGroup`. The target still sets `NSLocationWhenInUseUsageDescription` from the location post, and Info.plist still exposes `WeatherAPIKey = $(WEATHER_API_KEY)` from the keys post.

That screen is the finish line for the tutorials above: the same types and `response` call, now loading a forecast for wherever the device is.

## Conclusion

We’ve walked from OpenWeather’s Current Weather response through a bare-bones async JSON client, typed query items, When In Use location access, and a keyed build setting—and this post closes that loop with a runnable sample. This ends the OpenWeather tutorial series. Rest assured further series will follow.

[OpenWeatherSample on GitHub](https://github.com/iliaskarim/OpenWeatherSample)
