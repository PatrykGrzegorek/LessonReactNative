# PeriodApp

Aplikacja mobilna zbudowana na **Expo SDK 54** z szablonem `tabs@54` (Expo Router).

## Wymagania

- [Node.js](https://nodejs.org/) (dla SDK 54 zalecane **20.19.x** lub nowsze)
- npm (dołączony do Node.js)
- Aplikacja **[Expo Go](https://expo.dev/go)** na telefonie (Android lub iOS)

## Utworzenie projektu od zera

```bash
npx create-expo-app@latest MojProjektSDK54 --template tabs@54
cd MojProjektSDK54
```

Komenda `create-expo-app` sama instaluje zależności — **nie trzeba** uruchamiać `npm install` po utworzeniu projektu.

## Uruchomienie aplikacji

W katalogu projektu:

```bash
npx expo start --tunnel --clear
```

- `--tunnel` — udostępnia aplikację przez tunel (przydatne, gdy telefon i komputer są w różnych sieciach)
- `--clear` — czyści cache Metro bundlera

Po uruchomieniu zeskanuj **kod QR** w terminalu aplikacją **Expo Go** na telefonie.

## Uruchomienie istniejącego repozytorium

Jeśli klonujesz lub masz już gotowy projekt (np. to repo):

```bash
npm install
npx expo start --tunnel --clear
```

Następnie otwórz aplikację w **Expo Go** przez kod QR.

## 8. Nawigacja między ekranami

Szablon `tabs@54` od razu konfiguruje nawigację w Expo Router:

| Warstwa | Plik | Opis |
|--------|------|------|
| **Tabs** | `app/(tabs)/_layout.tsx` | Dolny pasek z zakładkami (`Tab One`, `Tab Two`) |
| **Stack** | `app/_layout.tsx` | Główny stos ekranów nad zakładkami |

- Przełączanie między głównymi sekcjami odbywa się przez **dolne zakładki** (`Tabs`).
- Ekrany poza zakładkami (np. `modal`) są na **stosie** (`Stack`) — np. ikona info na pierwszej zakładce otwiera ekran modalny.
- Na **Androidzie** systemowy przycisk **Wstecz** cofa do poprzedniego ekranu na stosie, jeśli taki ekran był wcześniej otwarty (np. z modala wraca do zakładki).

Dokumentacja Expo SDK 54: https://docs.expo.dev/versions/v54.0.0/
