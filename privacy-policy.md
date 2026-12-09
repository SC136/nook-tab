# Nook Tab privacy policy

_Last updated 3 December 2026_

Nook Tab is a customisable new tab page. It has no account, advertising, analytics, or developer-operated backend. The developer does not receive your settings, searches, or location.

## Data stored on your device

Your appearance settings, layout, shortcuts, to-do list, greeting name, uploaded background image, and Live sky location are stored locally in your browser. The extension does not sync them. Uninstalling the extension clears its local storage.

## Most-visited shortcuts

When you turn on **Most visited** and grant permission in a supported browser, Nook Tab reads the titles and addresses of top sites ranked by your browser. It uses this list to show shortcuts on the new tab page. Nook Tab does not store, export, or send the list to anyone. These shortcuts use bundled themed icons, favicons from your browser, or letter icons generated on your device. Turn **Most visited** off to revoke access and return to your saved shortcuts.

## Requests to other services

| When | Data sent | Recipient |
| --- | --- | --- |
| You use themed shortcut icons | The icon name derived from the shortcut's hostname | jsDelivr (cdn.jsdelivr.net) |
| You use original shortcut icons, or a themed icon is unavailable | The shortcut's origin, such as `https://github.com`, without its path or query | Google's favicon service (t3.gstatic.com) |
| You select Material 3 in the web version | Requests for its font and colour library | Google Fonts (fonts.googleapis.com and fonts.gstatic.com) and jsDelivr (cdn.jsdelivr.net) |
| You enter a city for Live sky | The city name for a location lookup | Open-Meteo (geocoding-api.open-meteo.com) |
| Live sky is active and you have set a place | Coordinates rounded to two decimal places (about 1 km) for weather and sun times | Open-Meteo (api.open-meteo.com) |
| You use a background image by web address | A request for the image at that address | The image host |

The services receiving these requests can see your IP address. The browser extension includes the Material 3 font and colour library in its package. Choose **Letters** for shortcut icons, turn off **Live sky**, and use a local image or another background type to avoid the extension's optional icon, weather, and image requests.

## Searches

The search box sends your query to the search engine you select. **Default** uses the search engine configured in your browser. Nook Tab does not keep a search history.

## Location

**Use my location** asks your browser for your position when you click it. Nook Tab rounds the coordinates to two decimal places, stores them locally, and uses them for the weather requests above. You can clear the saved location by clearing the city field.

## Sharing a setup

**Export** creates a file on your device with your appearance settings, layout, shortcuts, search preferences, and background. The export excludes your greeting name, to-do list, and Live sky location. You choose whether to share the file.

## Contact

For privacy questions, contact the project maintainer through the [Nook Tab issue tracker](https://github.com/SC136/nook-tab/issues).
