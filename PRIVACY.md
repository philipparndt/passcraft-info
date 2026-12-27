# Privacy Policy

[English](#privacy-policy) · [Deutsch](#datenschutzerklärung)

**Passcraft for iPhone, iPad and Mac**
As of December 27, 2026

## In short

Passcraft collects no data about you. There are no analytics, no tracking, no
ads and no third-party SDKs. I do not run a server that holds your data.

Your vault is encrypted on your device before it leaves it. The key is made from
your **master password** and your **Secret Key**. Only your device knows both.
Neither I nor Apple can read your items.

Some features contact a server. Each of them is described below, together with
what is sent. Most of them are off by default or run only when you start them
yourself.

## What is stored where

### On your device

Your items are kept in an encrypted database on the device. This covers titles,
usernames, passwords, websites, notes, attachments and the change history.
AutoFill and the Safari extension read from the same database, also on the
device.

Without sync, everything stays on this device. If you delete the app, the vault
on that device is gone.

### In your iCloud

With sync, Passcraft stores your vault in **your own iCloud**. The app uses the
private CloudKit database of your Apple Account for this. Apple only stores
encrypted records, which were encrypted on your device beforehand.

Apple can still see the technical details that any storage service sees:
- how many records there are
- how large they are
- when they were changed
- random identifiers of the records

Titles, websites and usernames are not among them.

Apple's terms apply to your iCloud data. You can delete it at any time in
Passcraft's settings.

### On your own server (optional)

If you run a Passcraft server yourself, or someone you trust runs one for you,
the app can sync through it, instead of iCloud or alongside it. This is off
until you enter an address. There is no server run by me, and I learn nothing
about yours.

The server also receives only encrypted records. Whoever runs it can see:
- a random account identifier and your public keys
- how many records there are, how large they are and when they were changed
- random identifiers of vaults and items
- which account has access to which shared vault
- your IP address and the time of access, as with any server

Titles, usernames, websites, contents, your master password and your Secret Key
are not among them. The connection is encrypted (HTTPS). Whoever runs the server
is responsible for the data stored on it.

### Shared vaults

If you share a vault, this happens through iCloud sharing or through your own
server. The contents are encrypted for the keys of the members. Member names,
roles and invitations are encrypted too.

Apple, or whoever runs the server, only sees how many members there are, their
random account identifiers and their public keys.

## Features that use the network

| Feature | Default | What is sent, and to whom |
|---|---|---|
| **Website icons** | on, can be turned off | The app loads the icon **directly from the website** of the item, only over HTTPS and without cookies. No third-party icon service is involved. The website only learns that someone is loading its icon. |
| **Sync with your own server** | off | Encrypted records go to the server whose address you entered, see above. |
| **Leak check** (Have I Been Pwned) | off | Only the **first 5 characters** of a SHA-1 hash go to `api.pwnedpasswords.com`. Hundreds of other people's passwords share this beginning. The comparison happens on your device. These never leave the device: the password, the full hash, the username or the website. |
| **Switch to HTTPS** (Security Check) | only when you tap the button | One request per website to the saved address with `https://`, without cookies. It checks whether the site answers securely. |
| **Check websites** (discontinued services) | only when you tap the button | Only DNS queries through your system's name service. Your router, provider or DNS server sees the domains that are looked up. The websites themselves are not contacted. |
| **AI Chat** (Mac only) | off | See below. |
| **ai-connector on the local network** (Mac only) | only while setting up AI Chat | A Bonjour search on the local network. macOS asks for permission to use the local network. |

Apart from this and the iCloud sync, the app makes no connections. In
particular, there are no crash reports to me, no usage statistics and no check
for updates.

### AI Chat (Mac only, off by default)

AI Chat helps you tidy up your vault. You choose the model yourself. It can run
on your Mac, on a server of your own or with a cloud provider such as OpenAI or
OpenRouter. Each of these levels has its own switch and must be confirmed with
Touch ID or the device password.

- The model only receives the details it needs for tidying up: titles,
  usernames, websites, tags and field names of the items it asks for. With a
  server of your own and in the cloud, these details leave your Mac. The rules
  of the provider or of whoever runs the server then apply to them.
- Only a local, verified model on your Mac receives secret values. These include
  passwords, one-time codes, PINs, card numbers and notes. It receives them for
  one item per request, and only after you confirm with Touch ID. A server of
  your own or a cloud provider never receives a secret value.
- Shared vaults are excluded for a server of your own and for the cloud.
- The conversation is kept in memory only. It ends when the vault is locked.

### AI access (MCP) and command line (Mac only, off by default)

Both run only locally on your Mac. Passcraft does not open any access from the
network for them. Every access is logged in the app.

## Clipboard

Copied passwords are removed from the clipboard after a time you can set, 90
seconds by default. This also happens when the vault is locked. They are marked
as confidential for clipboard managers.

Other devices receive them through Universal Clipboard only if you turn that on.

## Permissions

- **Face ID / Touch ID**: to unlock. The biometric data never leaves the system.
  Passcraft only receives "recognized" or "not recognized".
- **Camera**: only to scan QR codes, for example for one-time codes or to
  connect a device. No pictures are stored.
- **Local network**: only for your own server, if it is on the local network,
  and on the Mac to search for an ai-connector, see above.

## Children

Passcraft is not aimed specifically at children and collects no data from
anyone.

## What I do not do

- no analytics or crash reporting SDKs
- no ads, no advertising ID
- no account with me, no email address
- no selling or passing on of data, because I have none

## Questions

Questions about this policy are welcome in the [issue tracker](../../issues).
**Please never post passwords, your Secret Key or screenshots with real items
there.**

## Changes

If this policy changes, the new version is published in this repository. The
changes can be traced in the commit history.

---

# Datenschutzerklärung

[English](#privacy-policy) · [Deutsch](#datenschutzerklärung)

**Passcraft für iPhone, iPad und Mac**
Stand: 27. Dezember 2026

## Kurz gesagt

Passcraft sammelt keine Daten über dich. Es gibt keine Analyse, kein Tracking,
keine Werbung und kein SDK von Dritten. Ich betreibe keinen Server, auf dem
deine Daten liegen.

Dein Tresor wird auf deinem Gerät verschlüsselt, bevor er es verlässt. Den
Schlüssel bilden dein **Master-Passwort** und dein **Secret Key**. Beide kennt
nur dein Gerät. Weder ich noch Apple können deine Einträge lesen.

Manche Funktionen nehmen Kontakt zu einem Server auf. Sie sind unten einzeln
beschrieben, mit dem, was dabei gesendet wird. Die meisten davon sind
standardmäßig aus oder laufen nur, wenn du sie selbst startest.

## Was wo gespeichert wird

### Auf deinem Gerät

Deine Einträge liegen in einer verschlüsselten Datenbank auf dem Gerät.
Das gilt für Titel, Benutzernamen, Passwörter, Websites, Notizen, Anhänge und
den Änderungsverlauf. AutoFill und die Safari-Erweiterung lesen aus derselben
Datenbank, ebenfalls auf dem Gerät.

Ohne Sync bleibt alles auf diesem Gerät. Wenn du die App löschst, ist der
Tresor dort weg.

### In deinem iCloud

Mit dem Sync legt Passcraft deinen Tresor in **deinem eigenen iCloud** ab.
Dafür nutzt die App die private CloudKit-Datenbank deiner Apple-ID. Apple
speichert nur verschlüsselte Datensätze, die vorher auf deinem Gerät
verschlüsselt wurden.

Für Apple sichtbar bleiben technische Angaben, die ein Speicherdienst immer
sieht:
- wie viele Datensätze es gibt
- wie groß sie sind
- wann sie geändert wurden
- zufällige Kennungen der Datensätze

Titel, Websites und Benutzernamen gehören nicht dazu.

Für deine iCloud-Daten gelten Apples Bedingungen. Du kannst sie jederzeit in
den Einstellungen von Passcraft löschen.

### Auf deinem eigenen Server (optional)

Betreibst du selbst einen Passcraft-Server, oder jemand, dem du vertraust, kann
die App darüber synchronisieren, statt über iCloud oder zusätzlich dazu. Das ist
aus, bis du eine Adresse einträgst. Einen Server von mir gibt es nicht, und von
deinem erfahre ich nichts.

Auch der Server bekommt nur verschlüsselte Datensätze. Wer ihn betreibt, sieht:
- eine zufällige Konto-Kennung und deine öffentlichen Schlüssel
- wie viele Datensätze es gibt, wie groß sie sind und wann sie geändert wurden
- zufällige Kennungen der Tresore und Einträge
- welches Konto Zugang zu welchem geteilten Tresor hat
- deine IP-Adresse und den Zeitpunkt des Zugriffs, wie bei jedem Server

Titel, Benutzernamen, Websites, Inhalte, dein Master-Passwort und dein Secret Key
gehören nicht dazu. Die Verbindung ist verschlüsselt (HTTPS). Für die Daten auf
dem Server ist verantwortlich, wer ihn betreibt.

### Geteilte Tresore

Teilst du einen Tresor, geschieht das über die Freigabe von iCloud oder über
deinen eigenen Server. Der Inhalt wird für die Schlüssel der Mitglieder verschlüsselt. Mitgliedernamen, Rollen
und Einladungen sind ebenfalls verschlüsselt.

Apple oder der Betreiber des Servers sieht nur, wie viele Mitglieder es gibt, deren zufällige Konto-Kennungen
und ihre öffentlichen Schlüssel.

## Funktionen, die das Netz benutzen

| Funktion | Standard | Was gesendet wird, an wen |
|---|---|---|
| **Website-Symbole** | an, abschaltbar | Die App lädt das Symbol **direkt von der Website** des Eintrags, nur über HTTPS und ohne Cookies. Dabei ist kein Symbol-Dienst eines Dritten beteiligt. Die Website erfährt nur, dass jemand ihr Symbol lädt. |
| **Sync mit eigenem Server** | aus | Verschlüsselte Datensätze gehen an den Server, dessen Adresse du eingetragen hast, siehe oben. |
| **Leak-Prüfung** (Have I Been Pwned) | aus | Nur die **ersten 5 Zeichen** eines SHA-1-Hashs gehen an `api.pwnedpasswords.com`. Diesen Anfang teilen sich Hunderte fremder Passwörter. Der Vergleich passiert auf deinem Gerät. Nie verlassen das Gerät: das Passwort, der ganze Hash, Benutzername oder Website. |
| **Auf HTTPS umstellen** (Sicherheitscheck) | nur auf Knopfdruck | Pro Website eine Anfrage an die gespeicherte Adresse mit `https://`, ohne Cookies. Sie prüft, ob die Seite sicher antwortet. |
| **Websites prüfen** (abgeschaltete Dienste) | nur auf Knopfdruck | Nur DNS-Abfragen über den Namensdienst deines Systems. Dein Router, Provider oder DNS-Server sieht dabei die abgefragten Domains. Die Websites selbst werden nicht angefragt. |
| **KI-Chat** (nur Mac) | aus | Siehe unten. |
| **ai-connector im lokalen Netz** (nur Mac) | nur beim Einrichten des KI-Chats | Suche per Bonjour im lokalen Netz. macOS fragt dabei nach der Erlaubnis für das lokale Netzwerk. |

Außer diesen und dem iCloud-Sync stellt die App keine Verbindungen her. Insbesondere gibt es keine
Absturzberichte an mich, keine Nutzungsstatistik und keine Prüfung auf
Updates.

### KI-Chat (nur Mac, standardmäßig aus)

Der KI-Chat hilft beim Aufräumen des Tresors. Du wählst das Modell selbst. Es
kann auf deinem Mac laufen, auf einem eigenen Server oder bei einem
Cloud-Anbieter wie OpenAI oder OpenRouter. Jede Stufe hat ihren eigenen
Schalter und muss mit Touch ID oder dem Gerätepasswort bestätigt werden.

- An das Modell gehen nur die Angaben, die es zum Aufräumen braucht: Titel,
  Benutzernamen, Websites, Tags und Feldnamen der Einträge, die es abfragt.
  Bei einem eigenen Server und in der Cloud verlassen diese Angaben dabei
  deinen Mac. Für sie gelten dann die Regeln des Anbieters oder des
  Server-Betreibers.
- Geheime Werte bekommt nur ein lokales, geprüftes Modell auf deinem Mac. Dazu
  gehören Passwörter, Einmal-Codes, PINs, Kartennummern und Notizen. Es bekommt
  sie für einen Eintrag pro Anfrage und erst nach deiner Bestätigung mit
  Touch ID. Ein eigener Server oder ein Cloud-Anbieter bekommt nie einen
  geheimen Wert.
- Geteilte Tresore sind für eigenen Server und Cloud ausgenommen.
- Die Unterhaltung liegt nur im Arbeitsspeicher. Sie endet beim Sperren.

### KI-Zugriff (MCP) und Kommandozeile (nur Mac, standardmäßig aus)

Beides läuft nur lokal auf deinem Mac. Passcraft öffnet dafür keinen Zugang
aus dem Netz. Jeder Zugriff wird in der App protokolliert.

## Zwischenablage

Kopierte Passwörter werden nach einer einstellbaren Zeit wieder aus der
Zwischenablage entfernt, standardmäßig nach 90 Sekunden. Das passiert auch beim
Sperren. Sie sind für Zwischenablage-Verwaltungen als vertraulich markiert.

Andere Geräte bekommen sie über die universelle Zwischenablage nur, wenn du das
einschaltest.

## Berechtigungen

- **Face ID / Touch ID**: zum Entsperren. Die biometrischen Daten verlassen nie
  das System. Passcraft bekommt nur „erkannt“ oder „nicht erkannt“.
- **Kamera**: nur zum Scannen von QR-Codes, zum Beispiel für
  Einmal-Codes oder zum Verbinden eines Geräts. Es werden keine Bilder
  gespeichert.
- **Lokales Netzwerk**: nur für deinen eigenen Server, wenn er im lokalen Netz
  steht, und auf dem Mac für die Suche nach einem ai-connector, siehe oben.

## Kinder

Passcraft richtet sich nicht gezielt an Kinder und sammelt von niemandem Daten.

## Was ich nicht tue

- keine Analyse- oder Absturzbericht-SDKs
- keine Werbung, keine Werbe-ID
- kein Konto bei mir, keine E-Mail-Adresse
- kein Verkauf und keine Weitergabe von Daten, denn ich habe keine

## Fragen

Fragen zu dieser Erklärung sind im [Issue-Tracker](../../issues) willkommen.
**Bitte nie Passwörter, deinen Secret Key oder Bildschirmfotos mit echten
Einträgen dort posten.**

## Änderungen

Ändert sich diese Erklärung, steht die neue Fassung in diesem Repository. Die
Änderungen sind im Commit-Verlauf nachvollziehbar.
