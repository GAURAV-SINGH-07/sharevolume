# SEC Common Stock Shares Outstanding Viewer

This is a single-file, responsive web application built with HTML, Tailwind CSS, and vanilla JavaScript. It fetches and displays the highest and lowest "Entity Common Stock Shares Outstanding" data for a given company from the U.S. Securities and Exchange Commission (SEC) EDGAR API.

## Features

-   **Dynamic Data Fetching**: Retrieves real-time "Entity Common Stock Shares Outstanding" data from the SEC's XBRL API.
-   **Company Filtering**: Filters data to only show entries with a fiscal year (FY) greater than 2020 and a valid numeric value.
-   **Min/Max Display**: Clearly highlights the highest and lowest outstanding share values found, along with their respective fiscal years.
-   **Responsive Design**: Utilizes Tailwind CSS for a modern, mobile-first, and responsive user interface.
-   **Dynamic CIK Loading**: Supports loading data for any 10-digit CIK (Central Index Key) by passing it as a URL parameter (e.g., `index.html?CIK=0001018724`). If no CIK is provided, it defaults to Atmos Energy (CIK: 0000731802).
-   **Client-Side Rendering**: Updates the page content without a full page reload when a new CIK is requested.

## How to Use

1.  **Open `index.html`**: Simply open the `index.html` file in your web browser. By default, it will display data for Atmos Energy.
2.  **Change Company (CIK)**: To view data for a different company, append a `?CIK=` parameter to the URL in your browser's address bar, followed by the 10-digit CIK of the desired company.
    *   Example for Apple Inc.: `index.html?CIK=0000320193`
    *   Example for Microsoft Corp.: `index.html?CIK=0000789019`

## Development Notes

-   **SEC User-Agent**: The application attempts to send a descriptive `User-Agent` header as per SEC guidance.
-   **CORS Proxy**: A public CORS proxy (`api.allorigins.win`) is used for client-side API requests to bypass Cross-Origin Resource Sharing restrictions. For production environments, it is highly recommended to implement a custom backend proxy for more reliable and secure API interaction, especially for handling rate limits and ensuring `User-Agent` headers are consistently sent.

## Technologies Used

-   HTML5
-   Tailwind CSS (CDN)
-   Vanilla JavaScript
-   SEC EDGAR API

## Requirements

-   A modern web browser with JavaScript enabled.
-   Internet connection to fetch data from the SEC API.
