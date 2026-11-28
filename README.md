# iHealth AI Assistant

A mobile health app built with MIT App Inventor for communities with limited
access to medical care. It gives general self-care suggestions, saves past
conversations, and helps users find the nearest hospitals, pharmacies, and ERs.

> **Disclaimer:** This app is not a substitute for professional medical advice.
> In an emergency, call 911.

## Why I built this

Many communities have limited access to medical facilities, whether because of
distance, cost, or a shortage of clinics. This app is designed to help people in
those situations take a sensible first step. It gives general self-care
suggestions, and if something sounds serious, it helps users find the nearest
care. It does not replace a doctor.


## Features

- **AI health assistant:** users describe a symptom or concern and get general
  self-care suggestions, plus guidance on when to see a doctor.
- **Chat history:** every question and answer is saved with a unique timestamp
  so users can look back on past conversations.
- **Delete history:** users can clear all saved history with one tap.
- **Nearby facilities map:** find the closest hospitals, pharmacies, and ERs
  using the phone's location and Google Maps.
- **Safety prompts:** the assistant is instructed not to diagnose and to direct
  emergencies to 911.


## How it works

- **ChatBot component** sends the user's question and returns a response.
- **TinyDB** stores each question and answer under a timestamp tag
  (`Clock.FormatDateTime`), so new entries never overwrite old ones.
- **LocationSensor + WebViewer** build a Google Maps search URL from the
  user's coordinates, with a fallback "near me" search if no location is found yet.
- **Prompt design:** each question is sent to the chatbot with instructions to give
  short self-care suggestions, avoid diagnosing, and recommend emergency care when
  needed.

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

- Offline tips for common conditions
- Support for multiple languages
- A setting for the local emergency number
- Showing results inside the app with the built-in Map component
- Testing with real users from the communities it's meant to serve
