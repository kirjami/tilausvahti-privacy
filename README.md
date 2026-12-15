# Tilausvahti – Tietosuojaseloste

[Suomeksi](#suomi) · [In English](#english)

---

## Suomi

*Voimassa alkaen 15.12.2026 (sovelluksen versio 0.2.2)*

Tilausvahti on Android-sovellus, jolla seurataan toistuvia tilauksia (esim. suoratoistopalvelut, lehdet, vakuutukset), niiden veloituksia ja määräaikoja. **Sovellus käsittelee tietojasi vain omalla laitteellasi. Kehittäjä ei kerää, vastaanota eikä jaa mitään tietoja.**

### Kehittäjä

Mide's Touch  
Yhteystieto: easytrail.dev@gmail.com

### Mitä tietoja sovellus käsittelee

Vain sen, minkä itse syötät tai mikä syntyy sovelluksen käytöstä:

- tilausten tiedot: nimi, kategoria, palveluntarjoaja, hinta ja mahdollinen normaalihinta (kampanjan tai kokeilun jälkeen), laskutusjakso, aloitus-, veloitus-, sitoutumisen päättymis- ja kokeilun päättymispäivät, irtisanomisaika, irtisanomis- ja päättymispäivä (jos tilaus on irtisanottu), maksutapa (valinta: esim. kortti, e-lasku, suoraveloitus) ja tieto siitä, veloitetaanko maksu automaattisesti, muistiinpanot (vapaa tekstikenttä, johon kirjoitat mitä haluat), irtisanomislinkki ja väri
- **käyttäjät:** jos lisäät sovellukseen käyttäjiä (esim. perheenjäseniä), sovellus tallentaa heidän nimensä ja värinsä sekä sen, mitkä tilaukset kuuluvat kenellekin ja jaetaanko kulut. Tiedot ovat vain laitteellasi, eikä niitä välitetä kenellekään
- **maksukortit:** jos lisäät kortin, sovellus tallentaa vain sen nimen (esim. "Visa ••4417"), **enintään 4 viimeistä numeroa** ja voimassaolon kuukauden ja vuoden. Koko korttinumeroa, turvakoodia tai haltijan nimeä ei kysytä eikä tallenneta, ja sovellus hylkää yli 4 numeron sarjan kortin nimessä
- maksuhistoria ja hinnanmuutokset, jotka sovellus kirjaa tilauksistasi
- tieto siitä, mitkä muistutukset on jo lähetetty (myös kortin vanhenemismuistutukset)
- asetukset: oletusmuistutusaika, teemavalinta (vaalea, tumma tai järjestelmän mukaan) ja tieto, onko ilmoituslupaa jo kysytty

Sovellus ei vaadi tiliä eikä kysy sijaintiasi, yhteystietojasi tai pankkitietojasi. Jos kirjoitat tällaisia tietoja vapaisiin kenttiin (esim. muistiinpanot tai käyttäjän ja kortin nimi), ne tallentuvat samalla tavalla laitteellesi.

### Missä tiedot säilytetään

Vain laitteellasi, sovelluksen omassa tallennustilassa. Sovellus ei salaa tietoja itse; niitä suojaa Androidin sovelluskohtainen eristys ja laitteesi näytön lukitus.

### Verkko ja kolmannet osapuolet

Sovelluksella **ei ole INTERNET-oikeutta**, joten se ei itse voi lähettää tai hakea tietoa verkosta. Siinä ei ole mainoksia, analytiikkaa, kaatumisraportointia eikä käyttäjätunnuksia. Tilausmallipohjat (esim. palvelun nimi ja irtisanomislinkki) tulevat sovelluksen mukana.

Kun napautat irtisanomislinkkiä, "Vertaile hintoja" -linkkiä (jos sellainen on asetettu) tai kauppasivun linkkiä, Android avaa osoitteen selaimessa tai Play Kaupassa. Silloin kyseinen sovellus hoitaa verkkoyhteyden; Tilausvahti ei lähetä mitään.

### Päivitystarkistus (Google Play In-App Updates)

Sovellus käyttää Googlen Play In-App Updates -kirjastoa. Kun napautat Asetuksissa versionumeroa (ja kun avaat sovelluksen Play Kaupasta asennettuna, jotta jo ladattu päivitys huomataan), sovellus kysyy laitteen Play Kaupalta, onko päivitys saatavilla. Yhteyden Googleen hoitaa Play Kauppa, ei Tilausvahti. Sovellus ei anna kirjastolle tilauksiasi tai muita tietojasi. Googlen käsittelyyn pätevät Googlen ehdot ja tietosuojakäytäntö.

### Androidin automaattinen varmuuskopio

Sovellus sallii Androidin automaattisen varmuuskopioinnin. Jos laitteessasi on Google-varmuuskopiointi päällä, varmuuskopioon tallentuvat **vain tilausten tietokanta ja sovelluksen asetukset** (ei muita tiedostoja eikä ilmoitusten ajastuksia). Samat tiedot siirtyvät myös, kun siirrät tiedot uuteen puhelimeen. Varmuuskopion säilytyksestä vastaa Google; kehittäjällä ei ole siihen pääsyä.

**Pois päältä:** Android-asetukset → Google → Varmuuskopiointi (tai Järjestelmä → Varmuuskopiointi) → kytke Google-varmuuskopiointi pois. Voit myös poistaa olemassa olevan varmuuskopion Google-tilisi varmuuskopioiden hallinnasta. Asetukset vaihtelevat laitevalmistajittain.

### Viennit ja tuonti

Asetuksista voit tallentaa tietosi JSON-varmuuskopioksi tai CSV-tiedostoiksi (tilaukset, maksuhistoria) ja tuoda JSON-varmuuskopion takaisin. Vientitiedostoihin sisältyvät myös käyttäjien nimet ja korttien nimet (ei koko korttinumeroa).

**Jakaminen toiselle laitteelle (yhdistäminen).** Asetusten "Jaa tiedot toiselle laitteelle" luo samanlaisen JSON-tiedoston väliaikaisesti sovelluksen välimuistiin ja avaa Androidin jakovalikon. Tiedosto annetaan vain sille sovellukselle, jonka itse valitset (esim. viestisovellus tai sähköposti); mitä se tekee tiedostolle, on sen sovelluksen asia. Tiedosto sisältää tilaustesi tiedot, joten jaa se vain luotettavalle vastaanottajalle. Vastaanottaja avaa tiedoston kohdasta "Yhdistä tiedostosta", ja sovellus yhdistää tiedot hänen omiinsa. Sovellus ei lähetä tiedostoa itse, eikä tämä käytä verkkoyhteyttä. Väliaikainen tiedosto poistetaan seuraavan jakamisen yhteydessä. Tiedostossa on lisäksi satunnainen laitetunniste (ei kerro laitteesta mitään) ja poistomerkinnät (vain tunniste ja poistohetki, ei sisältöä) viimeisen 90 päivän ajalta, jotta poistot etenevät yhdistettäessä. Tiedosto tallennetaan siihen paikkaan, jonka itse valitset Androidin tiedostonvalitsimessa. Sovellus ei lähetä tiedostoa minnekään. Kun tiedosto on tallennettu, sen suojauksesta ja jakamisesta vastaat itse.

### Käytetyt oikeudet

| Oikeus | Miksi |
|---|---|
| Ilmoitukset (POST_NOTIFICATIONS) | Muistutukset veloituksista, irtisanomisen määräajoista, kokeilujaksoista, sopimusten kilpailuttamisesta ja kortin vanhenemisesta. Ilmoituksessa näkyy tilauksen tai kortin nimi, päivämäärä ja summa; kilpailutus- ja kortin vanhenemismuistutukset kuuluvat samaan. Näkyvyys lukitusnäytöllä määräytyy laitteesi asetuksista. Voit kieltää luvan, jolloin sovellus toimii ilman muistutuksia. |
| Käynnistys valmistuttua (RECEIVE_BOOT_COMPLETED) | Muistutusten ajastus palautetaan puhelimen uudelleenkäynnistyksen jälkeen. |
| Herätyksenesto (WAKE_LOCK) | Taustatyökirjasto (WorkManager) pitää laitteen hetken hereillä päivittäisen muistutustarkistuksen ajan. |
| Verkon tila (ACCESS_NETWORK_STATE) | Oikeuden lisää sama taustatyökirjasto; sovellus ei käytä sitä tietojen lähettämiseen. |
| Sovelluksen sisäinen oikeus (…DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION) | AndroidX-kirjaston lisäämä; suojaa sovelluksen sisäisiä viestejä eikä anna pääsyä tietoihisi. |

Sovellus ei pyydä oikeutta sijaintiin, kontakteihin, kameraan, mikrofoniin, tiedostoihisi tai puhelimen tunnisteisiin.

### Tietojen poistaminen

- Yksittäisen tilauksen, käyttäjän tai kortin voit poistaa sovelluksessa; JSON-tuonnin "Korvaa kaikki" -valinta korvaa kaikki tiedot.
- **Poistettu tieto säilyy teknisesti 90 päivää.** Sovellus merkitsee poistetun tilauksen (ja sen maksut), käyttäjän tai kortin poistetuksi ja siivoaa ne lopullisesti vasta yli 90 päivän kuluttua. Poistetun tiedon sisältö ei näy sovelluksessa eikä vienneissä (vienneissä on vain poistomerkintä: tunniste ja poistohetki), mutta se on tämän ajan laitteen tietokannassa (ja mahdollisessa Android-varmuuskopiossa). Haluttaessa heti lopullinen poisto: tyhjennä sovelluksen tallennustila (alla).
- Kaikki sovelluksen tiedot poistuvat, kun poistat sovelluksen tai tyhjennät sen tallennustilan (Android-asetukset → Sovellukset → Tilausvahti → Tallennustila → Tyhjennä).
- Google-varmuuskopion ja itse tallentamasi vientitiedostot poistat erikseen (ks. yllä).

### Lapset

Sovellus ei ole suunnattu lapsille, eikä se kerää tietoa kenestäkään. "Lapset ja harrastukset" on vain yksi tilauskategorian nimi.

### Muutokset

Jos seloste muuttuu, päivitetty versio julkaistaan tässä osoitteessa ja voimaantulopäivä päivitetään. Merkittävistä muutoksista kerrotaan sovelluksen julkaisutiedoissa.

---

## English

*Effective 15 December 2026 (app version 0.2.2)*

Tilausvahti ("Subscription Guard") is an Android app for tracking recurring subscriptions (streaming services, magazines, insurance, etc.), their charges and deadlines. **The app processes your data only on your own device. The developer does not collect, receive or share any data.**

### Developer

Mide's Touch  
Contact: easytrail.dev@gmail.com

### What data the app handles

Only what you enter or what the app generates while you use it:

- subscription details: name, category, provider, price and an optional normal price (after a promotion or trial), billing cycle, start / charge / commitment-end / trial-end dates, notice period, cancellation and end dates (if the subscription has been cancelled), payment method (a choice, e.g. card, e-invoice, direct debit) and whether it is charged automatically, notes (a free-text field where you can write anything), a cancellation link and a colour
- **users:** if you add users to the app (e.g. family members), it stores their names and colours, which subscriptions belong to whom and whether costs are split. This stays on your device and is not passed on to anyone
- **payment cards:** if you add a card, the app stores only its label (e.g. "Visa ••4417"), **at most the last 4 digits** and the expiry month and year. The full card number, security code or cardholder name is never asked for or stored, and the app rejects a run of more than 4 digits in a card label
- payment history and price changes the app records for your subscriptions
- a record of which reminders have already been sent (including card expiry reminders)
- settings: default reminder lead time, theme choice (light, dark or follow the system) and whether the notification permission prompt has been shown

The app has no accounts and does not ask for your location, contact details or bank details. If you type such details into free-text fields (e.g. notes, or a user or card name), they are stored on your device like everything else.

### Where data is stored

Only on your device, in the app's own storage. The app does not encrypt the data itself; it is protected by Android's per-app isolation and your device's screen lock.

### Network and third parties

The app has **no INTERNET permission**, so it cannot send or fetch data over the network by itself. It contains no ads, analytics, crash reporting or user accounts. Subscription templates (e.g. a service name and cancellation link) are bundled with the app.

When you tap a cancellation link, a "Compare prices" link (if one is configured) or a store link, Android opens the address in your browser or Google Play. That app then makes the network connection; Tilausvahti sends nothing.

### Update check (Google Play In-App Updates)

The app uses Google's Play In-App Updates library. When you tap the version number in Settings (and when you open the app installed from Google Play, to notice an update that has already been downloaded), the app asks the Play Store on your device whether an update is available. The connection to Google is made by the Play Store, not by Tilausvahti. The app gives the library none of your subscription data. Google's own terms and privacy policy apply to Google's processing.

### Android automatic backup

The app allows Android's automatic backup. If Google backup is turned on for your device, **only the subscription database and the app's settings** are backed up (no other files and no notification scheduling data). The same data is also carried over when you transfer to a new phone. Google is responsible for storing the backup; the developer has no access to it.

**To turn it off:** Android settings → Google → Backup (or System → Backup) → turn Google backup off. You can also delete an existing backup in your Google account's backup management. Menus vary by device manufacturer.

### Exports and imports

In Settings you can save your data as a JSON backup or as CSV files (subscriptions, payment history) and import a JSON backup. The export files also include user names and card labels (never a full card number).

**Sharing to another device (merging).** "Share data to another device" in Settings creates a similar JSON file temporarily in the app's cache and opens Android's share sheet. The file is given only to the app you choose (e.g. a messaging app or email); what that app does with it is up to that app. The file contains your subscription data, so share it only with someone you trust. The recipient opens it with "Merge from file", and the app merges it into their own data. The app does not send the file itself and this uses no network connection. The temporary file is deleted the next time you share. The file also contains a random device identifier (it reveals nothing about the device) and deletion markers (only an identifier and the time of deletion, no content) for the last 90 days so that deletions carry over when merging. The file is saved to the location you choose in Android's file picker. The app does not send the file anywhere. Once saved, you are responsible for protecting and sharing it.

### Permissions used

| Permission | Why |
|---|---|
| Notifications (POST_NOTIFICATIONS) | Reminders about charges, cancellation deadlines, trial endings, comparing contracts and card expiry. A notification shows the subscription or card name, date and amount; this includes comparison and card-expiry reminders. Visibility on the lock screen follows your device settings. You can deny it and the app works without reminders. |
| Run at startup (RECEIVE_BOOT_COMPLETED) | Restores reminder scheduling after the phone restarts. |
| Wake lock (WAKE_LOCK) | The background-work library (WorkManager) keeps the device awake briefly while the daily reminder check runs. |
| Network state (ACCESS_NETWORK_STATE) | Added by the same library; the app does not use it to send data. |
| App-internal permission (…DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION) | Added by an AndroidX library; protects the app's internal broadcasts and gives no access to your data. |

The app does not request access to location, contacts, camera, microphone, your files or device identifiers.

### Deleting your data

- You can delete an individual subscription, user or card in the app; the "Replace all" option when importing a JSON backup replaces all data.
- **Deleted data is technically kept for 90 days.** The app marks a deleted subscription (and its payments), user or card as deleted and removes it permanently only after more than 90 days. Its content no longer appears in the app or in exports (exports contain only a deletion marker: an identifier and the time of deletion), but for that time it remains in the device database (and in any Android backup). For immediate permanent removal, clear the app's storage (below).
- All app data is removed when you uninstall the app or clear its storage (Android settings → Apps → Tilausvahti → Storage → Clear storage).
- A Google backup and any export files you saved are deleted separately (see above).

### Children

The app is not directed at children and collects no data from anyone. "Kids and hobbies" is only a subscription category name.

### Changes

If this policy changes, the updated version will be published at this address and the effective date updated. Significant changes will be mentioned in the app's release notes.
