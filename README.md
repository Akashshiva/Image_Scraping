# Image Scraper

A Flask-based utility for searching for images on the web, downloading the returned image assets locally, and recording the collected image data in MongoDB.

> **Responsible use:** This project is for learning and experimentation. Respect source websites' terms, robots policies, copyright, and rate limits. Do not download or redistribute content without the appropriate rights.

## Features

- Browser-based search form
- Downloads image results for a supplied query
- Stores downloaded files under `images/`
- Persists image metadata/data to MongoDB
- Logs runtime events to `scrapper.log`

## Technology Stack

Python · Flask · Requests · Beautiful Soup · PyMongo · HTML/CSS

## Project Structure

```text
.
├── app.py              # Flask application and image-download workflow
├── requirements.txt    # Python dependencies
├── templates/          # HTML pages
└── static/             # Styling assets
```

## Getting Started

### Prerequisites

- Python 3.9 or later
- A MongoDB deployment

### Installation

```bash
git clone https://github.com/Akashshiva/Image_Scraping.git
cd Image_Scraping
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
pip install -r requirements.txt
```

Before running the app, configure a MongoDB connection string through an environment variable or local configuration file. Never commit database credentials.

### Run Locally

```bash
python app.py
```

Visit the local Flask address, enter a search query, and the application will create the `images/` directory if it does not already exist.

## Operational Notes

- Image search-result markup and hotlink protections change often, so the downloader may require maintenance.
- Downloaded files can be large; clear the local `images/` directory as appropriate.
- Image ownership remains with the original content owners.

## License

No license has been specified. Add a license before using or distributing this project beyond personal or educational purposes.
