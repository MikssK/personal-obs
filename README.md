 Personal Observatory

**Your personal Earth and Space Monitoring Station\.**

Personal Observatory is a web\-based dashboard inspired by NASA mission control centers\. It brings space exploration, Earth monitoring, environmental data, and live camera feeds together in a single futuristic interface\.

Designed primarily for tablets in landscape orientation\.

## Features

- **ISS Tracker** \- Real\-time position, altitude, velocity, and orbital trajectory of the International Space Station\.
- **Astronomy Picture of the Day** \- Daily astronomical images and descriptions from NASA\.
- **Space Weather** \- Geomagnetic activity, Kp index, and geomagnetic storm monitoring\.
- **Earthquake Monitor** \- Recent earthquakes worldwide, including magnitude, depth, and location\.
- **Solar Observatory** \- Latest solar imagery from NASA’s Solar Dynamics Observatory\.
- **Weather Station** \- Local weather conditions with automatic geolocation and manual city selection\.
- **World Clock** \- Current time across multiple international time zones\.
- **Live Feed** \- Embedded live streams from space, astronomical observatories, volcanoes, and other observation sites\.
- **Video Wall** \- Four simultaneous, independently configurable camera feeds\.

## Additional Functionality

- Automatic data refresh
- Automatic module and camera rotation
- Customizable dashboard
- Fullscreen mode
- Touch\-friendly interface
- Custom YouTube stream support
- Persistent local settings
- Connection error handling
- Last update timestamps
- Responsive, dark\-themed interface

## Data Sources

Personal Observatory uses publicly available scientific data and external observation services\.

|Provider         |Data                        |
|-----------------|----------------------------|
|NASA             |Astronomy Picture of the Day|
|Where the ISS at?|ISS tracking                |
|NOAA SWPC        |Geomagnetic activity        |
|USGS             |Earthquake monitoring       |
|NASA SDO         |Solar imagery               |
|Open-Meteo       |Weather data                |
|Natural Earth    |World map                   |
|YouTube          |Live camera streams         |

## Technologies

- HTML5
- CSS3
- Vanilla JavaScript
- Public APIs
- Browser Geolocation API
- Local Storage
- YouTube IFrame Player API

No dedicated backend, database, paid subscription, or private API keys are required\.

## Installation

1. Download or clone this repository\.
2. Upload `index.html` to a static hosting service such as GitHub Pages\.
3. Open the published website in your browser\.
4. Configure the dashboard according to your preferences\.

An internet connection is required to retrieve live data\.

### iPad Installation

1. Open Personal Observatory in Safari.
2. Tap the Share button.
3. Select **Add to Home Screen**.
4. Launch the application from your home screen\.
5. Rotate your device to landscape orientation\.

For continuous monitoring, disable automatic screen locking if available\.

## Privacy

Personal Observatory does not require user registration\. Dashboard preferences are stored locally in the browser\.

Geolocation is accessed only with the user’s permission\. External API providers and embedded video services may process requests according to their respective privacy policies\.

## 🗺️ Roadmap

- [x] ISS tracking
- [x] Astronomy Picture of the Day
- [x] Space weather monitoring
- [x] Earthquake monitoring
- [x] Solar imagery
- [x] Automatic weather geolocation
- [x] Live camera integration
- [x] Video Wall
- [ ] Aurora forecast map
- [ ] Moon phase tracker
- [ ] Near\-Earth asteroid monitoring
- [ ] Rocket launch schedule
- [ ] Satellite tracking
- [ ] Global volcanic activity monitor
- [ ] Deep Space Network monitoring
- [ ] Historical data visualization

## 📌 Project Status

**Current version: 1\.1**

Personal Observatory is an independent experimental project under active development\.

Data availability depends on external providers\. Live streams may become unavailable or restricted, and some browser features may require user interaction\. Live API integration and iPad compatibility are still undergoing validation\.

This project is not affiliated with or endorsed by NASA, NOAA, USGS, or any other data provider\. It is intended for educational and informational purposes, not for emergency monitoring\.
