# iHealth-AI_Assistant-MM
A health app built in MIT App Inventor with an AI assistant that gives suggestions for health problems, saved chat history, and a location-based map to find nearby hospitals, pharmacies, and ERs.


## Why I built this

Many communities have limited access to medical facilities, whether because of
distance, cost, or a shortage of clinics. iHealth AI Assistant is designed to
help people in those situations take a sensible first step. It gives general
self-care suggestions for health concerns, and if something sounds serious, it
helps users find the nearest hospital, pharmacy, or ER.

It does not replace a doctor. It is meant to help people decide what to do
next, especially when care isn't close by.


## Features

- **AI health assistant:** users describe a symptom or health concern and get
  general suggestions, such as self-care tips and when to see a doctor.
- **Search history:** every question and answer is saved with a unique timestamp,
  so users can look back on past conversations.
- **Delete history:** users can clear all saved history with one tap.
- **Nearby facilities map:** find the closest hospitals, pharmacies, and ERs
  using the phone's location sensor and Google Maps.


## How it works

- **ChatBot component** sends the user's question and returns a response.
- **TinyDB** stores each question and answer under a timestamp tag
  (`Clock.FormatDateTime`), so new entries never overwrite old ones.
- **LocationSensor + WebViewer** build a Google Maps search URL from the
  user's coordinates, with a fallback "near me" search if no location is found yet.

## How to open the project

1. Download the `.aia` file from this repo.
2. Go to [MIT App Inventor](https://ai2.appinventor.mit.edu).
3. Choose **Projects → Import project (.aia) from my computer**.
4. Test it with the MIT AI2 Companion app on your phone.

## Screenshots

Chat Screen <img width="480" height="614" alt="Screenshot 2026-11-27 at 3 37 44 PM" src="https://github.com/user-attachments/assets/0eddb4ba-e2a5-4eb2-ab91-93911af5b129" />

Map Screen <img width="2048" height="1845" alt="unnamed" src="https://github.com/user-attachments/assets/7c530fd0-e05e-4b7c-99d5-88afd24f94f9" />

## Challenges and what I learned

- **History only saved one entry.** TinyDB overwrites values that share a tag, and
  my tag was blank because the text box was cleared before the response arrived.
  I fixed it by saving the question in a global variable and using a timestamp
  as a unique tag.
- **Google Maps in a WebViewer.** It failed in the web emulator and showed an
  "open in app" prompt on phones. I experimented with different URL formats to
  reduce that prompt.
- **Debugging across devices.** Some components, like ActivityStarter, are
  Android-only, which taught me to check platform support when testing on iPhone.

## Limitations

- Requires an internet connection and location permission.
- Map behavior varies by device and browser.
- Chatbot responses may be inaccurate and should not replace a doctor.

## Future improvements

- Show results inside the app with the built-in Map component and OpenStreetMap data
- Sort history by date and add a search bar
- Add a confirmation prompt before deleting history
