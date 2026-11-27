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

## Operational Notes

- Image search-result markup and hotlink protections change often, so the downloader may require maintenance.
- Downloaded files can be large; clear the local `images/` directory as appropriate.
- Image ownership remains with the original content owners.
