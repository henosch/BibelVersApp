# BibelVers: Umstellung auf Android 18 (API 38)

Stand: 29. Dezember 2026, App-Version 2.3.6 (Code 24), `targetSdk 37`, `minSdk 23`

**Start:** erst wenn Android 18 aus der Beta ist (von Google für das 2. Quartal 2027 angekündigt). Vorher nichts umstellen.

## Einschätzung bisher (nur Abgleich mit Googles Liste, nicht getestet)
- Im App-Code ist voraussichtlich kein Umbau nötig.
- WebView sperrt `content://`: nicht betroffen, `datenschutz.html` kommt aus den Assets.
- Kamera, Vibration, Dateiweitergabe, Dauerdienste im Hintergrund: nutzt die App nicht.
- `synchronized` auf Wertobjekten: im App-Code nicht vorhanden, Bibliotheken noch offen.

## Schritte
1. Googles endgültige Änderungsliste noch einmal lesen, sie kann sich seit Beta 2 geändert haben.
2. Endgültige SDK-Plattform 38, Build-Tools 38 und Emulator-Abbild laden (zur Beta zusammen rund 2,7 GB).
3. Die App aus dem Store unverändert auf Android 18 testen.
4. Git-Zweig `android-18` anlegen, `main` bleibt unberührt.
5. Gradle, Android-Gradle-Plugin und Bibliotheken aktualisieren, damit auch die 6 Lint-Meldungen vom Dezember 2026 verschwinden.
6. In `app/build.gradle` `compileSdk` und `targetSdk` auf 38 setzen, `minSdk 23` möglichst behalten.
7. Version und `versionCode` erhöhen, Changelog anlegen, Stand und App-Version in beiden `datenschutz.html` anpassen.

## Stand 29. Dezember 2026
- Erledigt: Schritt 4 (Zweig) und Schritt 5 (Gradle 9.9.4, lifecycle 2.11.1, Robolectric 4.18.1). Lint ohne Meldung.
- `core-ktx` bleibt auf 1.19.1 und `coordinatorlayout` auf 1.3.0: Die neueren verlangen Android 7 (minSdk 24).
- Offen, bis Android 18 fertig ist: Schritte 1 bis 3, 6 und 7, danach Testen und Veröffentlichen.

## Testen
- `./gradlew lint testDebugUnitTest` ohne Fehler, danach signiertes Release bauen.
- Emulator mit Android 18 und mit Android 6, dazu das Pixel 10 Pro XL.
- Start, neuer Vers, Link zum Bibleserver, alle drei Übersetzungen, Hell und Dunkel, Datenschutzseite.
- Tagesvers zur eingestellten Uhrzeit, auch nach Neustart und App-Update.
- Livestream im Querformat, Darstellung auf Tablet und großem Bildschirm.

## Veröffentlichen
- Zweig in `main` übernehmen und pushen, dann mit `fastlane deploy_production` als Entwurf hochladen.
- In der Play Console prüfen, dass kein unterstütztes Gerät wegfällt, dann gibt Mike frei.

Quelle: https://developer.android.com/about/versions/18/features-and-changes
