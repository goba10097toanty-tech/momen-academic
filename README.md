# Momen Academic

An Arabic, right-to-left study assistant that stores lectures and progress in the browser, with Gemini-powered explanations, summaries, image text extraction, and quizzes.

## Run locally

Serve this directory over HTTP (service workers do not work from `file://`):

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Gemini API key

Add your Gemini API key in **تقدمي** before using AI features. The key is stored in this browser's local storage and sent directly from the browser to Google's Gemini API. Do not use this client-only setup to distribute a shared API key; a public deployment should use a backend that keeps the key private.

The interface and lecture data work without an API key, but AI-powered features require internet access. PDF text extraction uses PDF.js from cdnjs.

## Install as an app

Use an HTTPS deployment or `localhost`, then choose the browser's install/add-to-home-screen option. The service worker caches the app shell for offline loading; Gemini and CDN-powered features still need an internet connection.
