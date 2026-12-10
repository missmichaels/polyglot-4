# Polyglot 4

An installable Android-friendly language-learning PWA for Turkish, Italian, French and Spanish.

## Features
- Side-by-side translations and approximate pronunciation guides.
- Browser text-to-speech using installed language voices.
- Phrase categories: greetings, shopping, restaurants, travel, conversation and everyday life.
- Multiple-choice practice quiz.
- Downloaded lesson library is saved locally and available offline.
- Online lesson library is checked on app launch and when the device reconnects.

## Deploy
This repository includes a GitHub Actions workflow that publishes the site to GitHub Pages. In GitHub, open **Settings → Pages** and set the source to **GitHub Actions** if it is not already selected. After the workflow completes, open the Pages URL in Chrome on Android and choose **Install app** or **Add to Home screen**.

## Add weekly lesson content
Edit `content/lessons.json` and publish the change. Keep the six category keys and use this format:

```json
{
  "version": 2,
  "publishedAt": "2026-12-14T06:00:00Z",
  "lessons": {
    "greetings": [
      {
        "en": "Good evening.",
        "tr": ["İyi akşamlar.", "ee-YEE ak-sham-LAR"],
        "it": ["Buonasera.", "bwoh-nah-SEH-rah"],
        "fr": ["Bonsoir.", "bohn-SWAHR"],
        "es": ["Buenas noches.", "BWEH-nahs NOH-chehs"]
      }
    ]
  }
}
```

Each language value is an array: translated phrase, then approximate pronunciation. English phrases are used to avoid adding duplicates. The app fetches the JSON while online and caches it for offline use.

**Automation note:** The existing weekly ChatGPT lesson task is separate from GitHub publishing. This repository makes publishing possible, but the scheduled lesson task has not yet been connected to automatically commit new lesson JSON. That requires a separate authorized publishing workflow.

Speech offline availability depends on the voices installed on the Android device.
