# Knoppens Äventyr 🌱🎮

Platformsspel där du styr trädgårdsmästaren **Knoppen**: spring, hoppa, samla fröer,
knäck elaka ogräs genom att hoppa på dem, och nå målet på 6 banor.

- Spelet: `www/index.html` (en självständig fil, fungerar offline)
- Spellänk: https://holmkvist82.github.io/knoppens-arentyr/
- APK: byggs automatiskt under fliken **Actions** → workflown *Bygg APK* → artefakt `knoppens-arentyr-apk`

## Spela direkt
Öppna spellänken i Chrome på telefonen → menyn (⋮) → **Lägg till på startskärmen**.

## Bygga APK lokalt (Android Studio)
```bash
npm install
npx cap add android   # engångs
npx cap sync          # efter VARJE ändring av www/
cd android && ./gradlew assembleDebug
# APK: android/app/build/outputs/apk/debug/app-debug.apk
```

## Ändra spelet
Redigera `www/index.html` (hela spelet finns i den ena filen), kör `npx cap sync`, bygg igen.
Banorna definieras i `LEVELS`-listan i filen.

## App-identitet
- App-ID: `se.knoppen.arentyr`
- Namn: Knoppens Äventyr
