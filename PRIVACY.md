# Datenschutzerklärung

**Passcraft für iPhone, iPad und Mac**
Stand: 22. Dezember 2026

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

### Geteilte Tresore

Teilst du einen Tresor, geschieht das über die Freigabe von iCloud. Der Inhalt
wird für die Schlüssel der Mitglieder verschlüsselt. Mitgliedernamen, Rollen
und Einladungen sind ebenfalls verschlüsselt.

Apple sieht nur, wie viele Mitglieder es gibt, deren zufällige Konto-Kennungen
und ihre öffentlichen Schlüssel.

## Funktionen, die das Netz benutzen

| Funktion | Standard | Was gesendet wird, an wen |
|---|---|---|
| **Website-Symbole** | an, abschaltbar | Die App lädt das Symbol **direkt von der Website** des Eintrags, nur über HTTPS und ohne Cookies. Dabei ist kein Symbol-Dienst eines Dritten beteiligt. Die Website erfährt nur, dass jemand ihr Symbol lädt. |
| **Leak-Prüfung** (Have I Been Pwned) | aus | Nur die **ersten 5 Zeichen** eines SHA-1-Hashs gehen an `api.pwnedpasswords.com`. Diesen Anfang teilen sich Hunderte fremder Passwörter. Der Vergleich passiert auf deinem Gerät. Nie verlassen das Gerät: das Passwort, der ganze Hash, Benutzername oder Website. |
| **Auf HTTPS umstellen** (Sicherheitscheck) | nur auf Knopfdruck | Pro Website eine Anfrage an die gespeicherte Adresse mit `https://`, ohne Cookies. Sie prüft, ob die Seite sicher antwortet. |
| **Websites prüfen** (abgeschaltete Dienste) | nur auf Knopfdruck | Nur DNS-Abfragen über den Namensdienst deines Systems. Dein Router, Provider oder DNS-Server sieht dabei die abgefragten Domains. Die Websites selbst werden nicht angefragt. |
| **KI-Chat** (nur Mac) | aus | Siehe unten. |
| **ai-connector im lokalen Netz** (nur Mac) | nur beim Einrichten des KI-Chats | Suche per Bonjour im lokalen Netz. macOS fragt dabei nach der Erlaubnis für das lokale Netzwerk. |

Sonst stellt die App keine Verbindungen her. Insbesondere gibt es keine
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
- **Lokales Netzwerk** (Mac): nur für die Suche nach einem ai-connector,
  siehe oben.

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
