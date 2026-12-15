# Polyglot 4

An installable Android-friendly language-learning PWA for Turkish, Italian, French and Spanish.

## 52-week beginner course
- A complete 52-week course is stored in `content/lessons.json`.
- Lessons are presented side by side in Turkish, Italian, French and Spanish.
- Each week has a theme, learning focus, a core phrase and approximate pronunciation guides.
- Week 1 begins on **15 December 2026**. One new week unlocks every seven days.
- Earlier released weeks remain available in the week selector; future weeks stay locked until their release date.
- The app checks for the course while online and saves the course locally for offline access.

## App features
- Side-by-side translations and approximate pronunciation guides.
- Browser text-to-speech using installed language voices.
- Six phrase categories and a multiple-choice practice quiz.
- Offline access after the course has been downloaded once.
- The service worker refreshes the app files when a new deployment is available.

## Deploy
GitHub Actions publishes the site to GitHub Pages when changes are pushed to `main`. After a successful deployment, open the Pages URL in Chrome on Android and choose **Install app** or **Add to Home screen**.

## Updating the course
The 52-week course is preloaded. You do not need to upload a new lesson every week. The app calculates which week is available from the course start date and unlocks one additional lesson every seven days. New app code or course corrections still need to be committed and deployed to GitHub Pages.

Speech playback offline availability depends on the voices installed on the Android device.
