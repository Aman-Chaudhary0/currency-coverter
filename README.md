# Currency Converter

A simple frontend currency converter built with HTML, CSS, and vanilla JavaScript. The app lets users enter an amount, choose source and target currencies, and fetch the latest exchange rate to calculate the converted value.

## Features

- Convert between multiple international currencies
- Default conversion from `USD` to `INR`
- Dynamic country flags for selected currencies
- Fetches live exchange rate data from a public currency API
- Runs as a lightweight static frontend project

## Tech Stack

- HTML5
- CSS3
- JavaScript
- [Font Awesome](https://cdnjs.com/libraries/font-awesome) for icons
- [Fawaz Ahmed Currency API](https://github.com/fawazahmed0/currency-api) via jsDelivr
- [Flags API](https://flagsapi.com/) for country flag images

## Project Structure

```text
currency-converter/
|-- index.html
|-- style.css
|-- app.js
|-- codes.js
```

## How It Works

1. `codes.js` provides a mapping between currency codes and country codes.
2. `app.js` populates the currency dropdowns when the page loads.
3. When the user clicks `Get Exchange Rate`, the app fetches the exchange rate for the selected currencies.
4. The converted amount is displayed on the page.
5. When a currency selection changes, the corresponding flag updates automatically.

## Run Locally

Because this is a static frontend project, no build step is required.

1. Clone or download the project.
2. Open the project folder.
3. Run it using a simple local server, such as the VS Code `Live Server` extension.
4. Open `index.html` in the browser through that server.

You can also try opening `index.html` directly in a browser, but using a local server is more reliable for frontend projects that fetch external resources.

## Usage

- Enter an amount
- Select the source currency
- Select the target currency
- Click `Get Exchange Rate`
- View the converted amount and current exchange rate

## Notes

- If the entered amount is empty or less than `1`, the app resets it to `1`.
- The app fetches exchange rates from an external API, so an internet connection is required.
- Exchange rates depend on the availability of the third-party API.

## Future Improvements

- Add better error handling for failed API requests
- Support swapping currencies with one click
- Improve mobile responsiveness
- Show loading state while fetching data
- Format converted values to a fixed number of decimal places

## Author

Aman Chaudhary
