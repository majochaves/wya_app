# WYA: plan meetups with your friends

WYA ("where you at?") is a Flutter app for iOS and Android that helps friends meet up more often. You post when you're free and where, your friends do the same, and the app tells you when your plans line up.

I built it in 2023 as my final degree project (Trabajo de Fin de Grado) for Software Engineering at the Universidad de Málaga.

<table>
  <tr>
    <td><img src="docs/screenshots/01_welcome.png" width="200" alt="Welcome screen"></td>
    <td><img src="docs/screenshots/02_today.png" width="200" alt="Today: matches and shared events"></td>
    <td><img src="docs/screenshots/03_new_event.png" width="200" alt="Creating an event"></td>
    <td><img src="docs/screenshots/04_pick_location.png" width="200" alt="Picking a place on the map"></td>
  </tr>
  <tr>
    <td align="center">Welcome</td>
    <td align="center">Today: matches and friends' events</td>
    <td align="center">Creating an event</td>
    <td align="center">Picking the place</td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/05_event.png" width="200" alt="An open event with its map"></td>
    <td><img src="docs/screenshots/06_join_request.png" width="200" alt="A friend's closed event"></td>
    <td><img src="docs/screenshots/07_profile.png" width="200" alt="Profile"></td>
    <td></td>
  </tr>
  <tr>
    <td align="center">An open event: join it</td>
    <td align="center">A closed event: ask to join</td>
    <td align="center">Profile</td>
    <td></td>
  </tr>
</table>

## How it works

- **Events:** an event is a window of free time at a place, with a category (hang out, party, chill, sports, art…). You share it with all your friends or with groups of them. An open event lets friends join straight away; a closed one asks you to accept each request.
- **Matches:** when one of your events overlaps in time with a friend's event, and the two places are within your maximum match distance, the app shows it as a match on Today, so you can see who's free when you are.
- **Friends and groups:** search for people by username, send and accept friend requests, and organise friends into groups to share events with.
- **Chat and notifications:** message your friends one to one, and get notified about friend requests, join requests and accepted invitations.
- **Account:** email and password or Google sign-in, a profile picture, and settings for your match distance and whether friends can add you to events.

## Built with

- **Flutter** (Dart 2.19), with **Provider** for state and **go_router** for navigation
- **Firebase:** Authentication (email and Google), Cloud Firestore, Storage
- **Google Maps** and **Places** for choosing and showing where an event happens, and **Geolocator** for the distance between events
- `table_calendar` for the calendar, `flutter_chat_ui` for the chat

The code is split into `models/`, `services/` (Firestore and Storage access), `providers/` (app state), `screens/` and `widgets/`.

## Running it

The Firebase project the app used during the degree has been shut down, so it won't run as it is. To run it you need your own backend:

1. Install **Flutter 3.10** (Dart 2.19). The app predates Dart 3 and newer versions of Flutter won't resolve its packages.
2. Create a Firebase project with Email/Password and Google sign-in, Cloud Firestore and Storage, and connect the app to it with `flutterfire configure`.
3. Add a Google Maps API key with the Maps SDKs and the Places API enabled, in `android/app/src/main/AndroidManifest.xml`, `ios/Runner/AppDelegate.swift` and the place picker in `lib/`.
4. `flutter run`

## Status

Finished in June 2023 and no longer maintained. The screenshots come from the demo recorded for the degree presentation.
