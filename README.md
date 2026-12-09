# Android-mobil på Linux

Et eksperimentelt projekt om at bruge en Android-telefonemulator på Linux og undersøge, om en fysisk Bluetooth-enhed kan bruges fra Android gennem [Bumble](https://google.github.io/bumble/). Baggrunden var ønsket om at forbinde et Xiaomi Watch 2 til Mi Fitness på Debian, hvor en eksisterende Waydroid-installation ikke gav adgang til fysisk Bluetooth. Projektet ændrer ikke Waydroid eller firewallregler.

## Status og begrænsninger

**Xiaomi Watch 2 er parret med Mi Fitness i emulatoren:** Brugeren bekræftede, at opsætningen lykkedes efter nulstilling af uret. Løsningen er eksperimentel og ikke en generelt verificeret erstatning for en telefon; vedvarende synkronisering er ikke separat testet. Bumble beskriver broen til en fysisk controller som avanceret og muligvis ikke officielt understøttet. Google Play, Google-konto, Mi Fitness, enhedens firmware og en controller kan hver især sætte yderligere begrænsninger.

I en test på Debian 13, GNOME/Wayland, en Intel Bluetooth 4.2-controller og Android Emulator 37.3.10 med et Android 14 Google Play-aftryk lykkedes følgende: Bumble 0.0.236 kunne udføre en passiv BLE-scanning, og Android-emulatorens Bluetooth-stak udvekslede HCI-kommandoer med den fysiske controller via Bumble. Controller-informationsværktøjet afsluttede dog med en segmenteringsfejl. Efterfølgende bekræftede brugeren, at parringen lykkedes efter nulstilling af uret. Det er en enkelt brugertest; længerevarende synkronisering er ikke separat undersøgt.

## Forudsætninger

- Linux med passende KVM-adgang og tilstrækkelig diskplads; en fysisk Bluetooth-adapter til eksperimentet.
- Python 3.10 eller nyere og Java til Googles SDK-værktøjer. En Google-konto kan være nødvendig i Play Store.
- En Android SDK-installation og et Google Play-systemaftryk. Brug Googles [SDK Manager](https://developer.android.com/tools/sdkmanager), [AVD Manager](https://developer.android.com/tools/avdmanager) og [vejledning om virtuelle enheder](https://developer.android.com/studio/run/managing-avds). Accepter selv de relevante SDK-licenser.

## Opret en telefonemulator

Klon projektet, og kør nedenstående i projektmappen. Eksemplet forudsætter, at `sdkmanager` og `avdmanager` allerede er installeret og findes på `PATH`. Det bruger en separat projektlokal AVD og ændrer ikke dine eksisterende virtuelle enheder. Tjek tilgængelige pakker og enhedsprofiler med `sdkmanager --list` og `avdmanager list device`, hvis eksemplet ikke passer til din SDK-version.

```bash
export ANDROID_HOME="$PWD/.tools/android-sdk"
export ANDROID_USER_HOME="$PWD/.android"
export ANDROID_AVD_HOME="$PWD/.avd"
mkdir -p "$ANDROID_HOME" "$ANDROID_USER_HOME" "$ANDROID_AVD_HOME"
sdkmanager --sdk_root="$ANDROID_HOME" 'cmdline-tools;latest' 'emulator' 'platform-tools' 'system-images;android-34;google_apis_playstore;x86_64'
"$ANDROID_HOME/cmdline-tools/latest/bin/avdmanager" create avd -n Android_Phone -k 'system-images;android-34;google_apis_playstore;x86_64' -d pixel_7
```

For at bruge computerens tastatur i Android skal du lukke emulatoren og sætte `hw.keyboard = yes` i `.avd/Android_Phone.avd/config.ini`. Klik derefter i et tekstfelt i emulatoren.

Start med `bin/start-emulator`. Scriptet bruger hardwaregrafik (`-gpu host`); hvis grafikdriveren ikke virker, kan du starte emulatoren manuelt med `-gpu swiftshader_indirect`. Opret en genvej i brugerens programmenu med `bin/install-launcher`. Flyttes projektmappen, skal genvejen installeres igen. Den normale genvej tilslutter **ikke** fysisk Bluetooth.

## Undersøg fysisk Bluetooth

Installer Bumble i et isoleret virtuelt miljø, og identificér din adapter:

```bash
python3 -m venv .venv-bumble
.venv-bumble/bin/python -m pip install 'bumble[android]==0.0.236'
.venv-bumble/bin/bumble-usb-probe
```

Følg [Bumbles Linux-vejledning](https://google.github.io/bumble/platforms/linux.html) for at frigive den **korrekte** controller og give begrænset, midlertidig adgang. En controller kan ikke samtidig betjene værtens Bluetooth-enheder normalt; hav en anden mus og et tastatur klar. Brug ikke generelle adgangsrettigheder til alle USB-enheder, og kontrollér enhedens identitet, da bus- og enhedsnumre kan ændre sig. Gendan både controllerens tilstand og eventuelle midlertidige rettigheder efter testen. Pas på med fabriksnulstilling af et allerede parret ur: det kan slette data.

Bumbles [Android-vejledning](https://google.github.io/bumble/platforms/android.html) viser HCI-broen og emulatorens `-packet-streamer-endpoint`. Kontrollér, at broen kun er tilgængelig lokalt; eksponér den ikke på et offentligt netværk. Vejledningen er et udgangspunkt for test, et udgangspunkt for en eksperimentel opsætning; resultatet kan variere mellem enheder og versioner. Hvis en fysisk controller forbindes efter Android er startet, kan det kræve genstart eller genaktivering af Android Bluetooth.

## Privatliv og sikkerhed

AVD-data kan indeholde konti, tokens, apps og personlige oplysninger. SDK, virtuelle miljøer, lokale AVD'er og logs er udeladt via `.gitignore`; undersøg altid `git status` og de filer, der er staged, før du deler. Del ikke Bluetooth-adresser, adgangskoder eller fejlrapporter uden at gennemgå dem. Ingen SDK-aftryk, Google-apps eller tredjepartssoftware distribueres i dette repository.

## Kilder

- [Bumble: Android-platformen](https://google.github.io/bumble/platforms/android.html) og [Linux-platformen](https://google.github.io/bumble/platforms/linux.html)
- [Android Developers: virtuelle enheder](https://developer.android.com/studio/run/managing-avds)
- [Xiaomi: Watch 2 FAQ](https://www.mi.com/global/support/faq/details/KA-106411/)
