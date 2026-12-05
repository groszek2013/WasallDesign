# Wasall – zlecenia

Aplikacja na telefon dla Wasall Design: zlecenia z terminami, kalendarz, magazyn materiałów z ostrzeżeniem o niskim stanie, edytowalny cennik z automatycznym liczeniem kosztu (z rabatami pakietowymi) i ustawienia.

## Instalacja na telefonie
Otwórz link do aplikacji (GitHub Pages) i stuknij **Zainstaluj na telefonie**.
- Android / Chrome: pojawi się okno instalacji.
- iPhone / Safari: Udostępnij → Do ekranu początkowego.

Działa też bez internetu.

## Dane
Wszystkie dane zapisują się na telefonie (w pamięci przeglądarki). Przed zmianą telefonu lub czyszczeniem przeglądarki użyj **Magazyn → Kopia zapasowa danych**.

## Pliki
- `index.html` – cała aplikacja
- `manifest.webmanifest`, `sw.js`, ikony – instalacja i praca offline

## Chmura (Firebase)
Po wklejeniu konfiguracji do `firebase-config.js` aplikacja prosi o jednorazowe logowanie przez Google i synchronizuje dane między urządzeniami. Reguły bezpieczeństwa bazy są w `firestore.rules` – każdy widzi tylko swoje dane.
