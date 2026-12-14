# Tilausvahti – Tietosuojaseloste

[Suomeksi](#suomi) · [In English](#english)

---

## Suomi

*Voimassa alkaen 14.12.2026 · Sovelluksen versio 0.1.x*

Tilausvahti on Android-sovellus, jolla seurataan toistuvia tilauksia (esim. suoratoistopalvelut, lehdet, vakuutukset), niiden veloituksia ja määräaikoja. **Sovellus käsittelee tietojasi vain omalla laitteellasi. Kehittäjä ei kerää, vastaanota eikä jaa mitään tietoja.**

### Mitä tietoja sovellus käsittelee

Vain sen, minkä itse syötät tai mikä syntyy sovelluksen käytöstä:

- tilausten tiedot: nimi, kategoria, palveluntarjoaja, hinta, laskutusjakso, aloitus-, veloitus-, sitoutumisen päättymis- ja kokeilun päättymispäivät, irtisanomisaika, maksutapa ja muistiinpanot (vapaita tekstikenttiä, joihin kirjoitat mitä haluat), irtisanomislinkki ja väri
- maksuhistoria ja hinnanmuutokset, jotka sovellus kirjaa tilauksistasi
- tieto siitä, mitkä muistutukset on jo lähetetty
- asetukset: oletusmuistutusaika ja tieto, onko ilmoituslupaa jo kysytty

Sovellus ei vaadi tiliä eikä kysy nimeäsi, sijaintiasi, yhteystietojasi tai pankki- tai korttitietojasi. Jos kirjoitat tällaisia tietoja vapaisiin kenttiin (esim. maksutapa tai muistiinpanot), ne tallentuvat samalla tavalla laitteellesi.

### Missä tiedot säilytetään

Vain laitteellasi, sovelluksen omassa tallennustilassa. Sovellus ei salaa tietoja itse; niitä suojaa Androidin sovelluskohtainen eristys ja laitteesi näytön lukitus.

### Verkko ja kolmannet osapuolet

Sovelluksella **ei ole INTERNET-oikeutta**, joten se ei itse voi lähettää tai hakea tietoa verkosta. Siinä ei ole mainoksia, analytiikkaa, kaatumisraportointia eikä käyttäjätunnuksia. Tilausmallipohjat (esim. palvelun nimi ja irtisanomislinkki) tulevat sovelluksen mukana.

Kun napautat irtisanomislinkkiä tai kauppasivun linkkiä, Android avaa osoitteen selaimessa tai Play Kaupassa. Silloin kyseinen sovellus hoitaa verkkoyhteyden; Tilausvahti ei lähetä mitään.

### Päivitystarkistus (Google Play In-App Updates)

Sovellus käyttää Googlen Play In-App Updates -kirjastoa. Kun napautat Asetuksissa versionumeroa (ja kun avaat sovelluksen Play Kaupasta asennettuna, jotta jo ladattu päivitys huomataan), sovellus kysyy laitteen Play Kaupalta, onko päivitys saatavilla. Yhteyden Googleen hoitaa Play Kauppa, ei Tilausvahti. Sovellus ei anna kirjastolle tilauksiasi tai muita tietojasi. Googlen käsittelyyn pätevät Googlen ehdot ja tietosuojakäytäntö.

### Androidin automaattinen varmuuskopio

Sovellus sallii Androidin automaattisen varmuuskopioinnin. Jos laitteessasi on Google-varmuuskopiointi päällä, varmuuskopioon tallentuvat **vain tilausten tietokanta ja sovelluksen asetukset** (ei muita tiedostoja eikä ilmoitusten ajastuksia). Samat tiedot siirtyvät myös, kun siirrät tiedot uuteen puhelimeen. Varmuuskopion säilytyksestä vastaa Google; kehittäjällä ei ole siihen pääsyä.

**Pois päältä:** Android-asetukset → Google → Varmuuskopiointi (tai Järjestelmä → Varmuuskopiointi) → kytke Google-varmuuskopiointi pois. Voit myös poistaa olemassa olevan varmuuskopion Google-tilisi varmuuskopioiden hallinnasta. Asetukset vaihtelevat laitevalmistajittain.

### Viennit ja tuonti

Asetuksista voit tallentaa tietosi JSON-varmuuskopioksi tai CSV-tiedostoiksi (tilaukset, maksuhistoria) ja tuoda JSON-varmuuskopion takaisin. Tiedosto tallennetaan siihen paikkaan, jonka itse valitset Androidin tiedostonvalitsimessa. Sovellus ei lähetä tiedostoa minnekään. Kun tiedosto on tallennettu, sen suojauksesta ja jakamisesta vastaat itse.

### Käytetyt oikeudet

| Oikeus | Miksi |
|---|---|
| Ilmoitukset (POST_NOTIFICATIONS) | Muistutukset veloituksista, irtisanomisen määräajoista ja kokeilujaksoista. Ilmoituksessa näkyy tilauksen nimi, päivämäärä ja summa; näkyvyys lukitusnäytöllä määräytyy laitteesi asetuksista. Voit kieltää luvan, jolloin sovellus toimii ilman muistutuksia. |
| Käynnistys valmistuttua (RECEIVE_BOOT_COMPLETED) | Muistutusten ajastus palautetaan puhelimen uudelleenkäynnistyksen jälkeen. |
| Herätyksenesto ja etualapalvelu (WAKE_LOCK, FOREGROUND_SERVICE) | Taustatyökirjasto (WorkManager) ajaa päivittäisen muistutustarkistuksen luotettavasti. |
| Verkon tila (ACCESS_NETWORK_STATE) | Lisää sama taustatyökirjasto; sovellus ei käytä sitä tietojen lähettämiseen. |
| Sovelluksen sisäinen oikeus (…DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION) | AndroidX-kirjaston lisäämä; suojaa sovelluksen sisäisiä viestejä eikä anna pääsyä tietoihisi. |

Sovellus ei pyydä oikeutta sijaintiin, kontakteihin, kameraan, mikrofoniin, tiedostoihisi tai puhelimen tunnisteisiin.

### Tietojen poistaminen

- Yksittäisen tilauksen voit poistaa sovelluksessa; JSON-tuonnin "Korvaa kaikki" -valinta korvaa kaikki tiedot.
- Kaikki sovelluksen tiedot poistuvat, kun poistat sovelluksen tai tyhjennät sen tallennustilan (Android-asetukset → Sovellukset → Tilausvahti → Tallennustila → Tyhjennä).
- Google-varmuuskopion ja itse tallentamasi vientitiedostot poistat erikseen (ks. yllä).

### Lapset

Sovellus ei ole suunnattu lapsille, eikä se kerää tietoa kenestäkään. "Lapset ja harrastukset" on vain yksi tilauskategorian nimi.

### Muutokset

Jos seloste muuttuu, päivitetty versio julkaistaan tässä osoitteessa ja voimaantulopäivä päivitetään. Merkittävistä muutoksista kerrotaan sovelluksen julkaisutiedoissa.

### Yhteystieto

easytrail.dev@gmail.com

---

## English

*Effective 14 December 2026 · App version 0.1.x*

Tilausvahti ("Subscription Guard") is an Android app for tracking recurring subscriptions (streaming services, magazines, insurance, etc.), their charges and deadlines. **The app processes your data only on your own device. The developer does not collect, receive or share any data.**

### What data the app handles

Only what you enter or what the app generates while you use it:

- subscription details: name, category, provider, price, billing cycle, start / charge / commitment-end / trial-end dates, notice period, payment method and notes (free text fields where you can write anything), a cancellation link and a colour
- payment history and price changes the app records for your subscriptions
- a record of which reminders have already been sent
- settings: default reminder lead time and whether the notification permission prompt has been shown

The app has no accounts and does not ask for your name, location, contact details or bank or card details. If you type such details into free-text fields (e.g. payment method or notes), they are stored on your device like everything else.

### Where data is stored

Only on your device, in the app's own storage. The app does not encrypt the data itself; it is protected by Android's per-app isolation and your device's screen lock.

### Network and third parties

The app has **no INTERNET permission**, so it cannot send or fetch data over the network by itself. It contains no ads, analytics, crash reporting or user accounts. Subscription templates (e.g. a service name and cancellation link) are bundled with the app.

When you tap a cancellation link or a store link, Android opens the address in your browser or Google Play. That app then makes the network connection; Tilausvahti sends nothing.

### Update check (Google Play In-App Updates)

The app uses Google's Play In-App Updates library. When you tap the version number in Settings (and when you open the app installed from Google Play, to notice an update that has already been downloaded), the app asks the Play Store on your device whether an update is available. The connection to Google is made by the Play Store, not by Tilausvahti. The app gives the library none of your subscription data. Google's own terms and privacy policy apply to Google's processing.

### Android automatic backup

The app allows Android's automatic backup. If Google backup is turned on for your device, **only the subscription database and the app's settings** are backed up (no other files and no notification scheduling data). The same data is also carried over when you transfer to a new phone. Google is responsible for storing the backup; the developer has no access to it.

**To turn it off:** Android settings → Google → Backup (or System → Backup) → turn Google backup off. You can also delete an existing backup in your Google account's backup management. Menus vary by device manufacturer.

### Exports and imports

In Settings you can save your data as a JSON backup or as CSV files (subscriptions, payment history) and import a JSON backup. The file is saved to the location you choose in Android's file picker. The app does not send the file anywhere. Once saved, you are responsible for protecting and sharing it.

### Permissions used

| Permission | Why |
|---|---|
| Notifications (POST_NOTIFICATIONS) | Reminders about charges, cancellation deadlines and trial endings. A notification shows the subscription name, date and amount; visibility on the lock screen follows your device settings. You can deny it and the app works without reminders. |
| Run at startup (RECEIVE_BOOT_COMPLETED) | Restores reminder scheduling after the phone restarts. |
| Wake lock and foreground service (WAKE_LOCK, FOREGROUND_SERVICE) | The background-work library (WorkManager) runs the daily reminder check reliably. |
| Network state (ACCESS_NETWORK_STATE) | Added by the same library; the app does not use it to send data. |
| App-internal permission (…DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION) | Added by an AndroidX library; protects the app's internal broadcasts and gives no access to your data. |

The app does not request access to location, contacts, camera, microphone, your files or device identifiers.

### Deleting your data

- You can delete an individual subscription in the app; the "Replace all" option when importing a JSON backup replaces all data.
- All app data is removed when you uninstall the app or clear its storage (Android settings → Apps → Tilausvahti → Storage → Clear storage).
- A Google backup and any export files you saved are deleted separately (see above).

### Children

The app is not directed at children and collects no data from anyone. "Kids and hobbies" is only a subscription category name.

### Changes

If this policy changes, the updated version will be published at this address and the effective date updated. Significant changes will be mentioned in the app's release notes.

### Contact

easytrail.dev@gmail.com

