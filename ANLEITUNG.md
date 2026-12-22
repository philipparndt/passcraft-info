# Passcraft – Anleitung

Passcraft ist ein Passwort-Manager für iPhone, iPad und Mac. Diese Anleitung erklärt die
wichtigsten Abläufe Schritt für Schritt. Hinweise wie **nur Mac** oder **nur iPhone/iPad**
zeigen, wo eine Funktion nur auf einem Gerätetyp vorhanden ist.

Die Einstellungen öffnest du so:

- **Mac:** Menü **Passcraft → Einstellungen …** (⌘,). Oben stehen die Bereiche
  **Sync & Geräte**, **Sicherheit**, **Allgemein**, **Integrationen**, **Daten** und **Erweitert**.
- **iPhone/iPad:** In der Seitenleiste unten rechts auf das Zahnrad (**Einstellungen**) tippen.
  Dort stehen dieselben Bereiche untereinander.

## Inhalt

- [Erste Schritte](#erste-schritte)
- [Entsperren](#entsperren)
- [Einträge](#einträge)
- [Passwort-Generator](#passwort-generator)
- [Einmal-Codes](#einmal-codes)
- [Anhänge](#anhänge)
- [Tresore](#tresore)
- [Tresore teilen](#tresore-teilen)
- [Weiteres Gerät verbinden](#weiteres-gerät-verbinden)
- [iCloud-Sync](#icloud-sync)
- [Automatisch ausfüllen](#automatisch-ausfüllen)
- [Import und Export](#import-und-export)
- [Backup](#backup)
- [Sicherheitscheck](#sicherheitscheck)
- [Verlauf](#verlauf)
- [Papierkorb und Fundbüro](#papierkorb-und-fundbüro)
- [Tresor löschen](#tresor-löschen)
- [Mac-Extras](#mac-extras)
- [Sicherheit in Kürze](#sicherheit-in-kürze)
- [Häufige Fragen](#häufige-fragen)

---

## Erste Schritte

Für Passcraft brauchst du zwei Dinge:

- dein **Master-Passwort** – das merkst du dir,
- deinen **Secret Key** – den druckst du als **Emergency Kit** aus.

Nur mit beiden zusammen lässt sich dein Tresor auf einem neuen Gerät oder aus einem Backup
öffnen. **Niemand kann das Master-Passwort zurücksetzen – auch wir nicht.** Geht eines von
beiden verloren, sind die Daten nicht wiederherstellbar.

### Konto anlegen

1. Öffne Passcraft. Du siehst **Konto erstellen**.
2. Gib unter **Master-Passwort** ein Passwort ein. Es muss mindestens 12 Zeichen lang sein.
   Ein Satz aus mehreren Wörtern ist sicher und gut zu merken.
3. Gib es unter **Wiederholen** noch einmal ein.
4. Tippe auf **Weiter**.

Hast du schon ein Passcraft-Konto in iCloud, wähle stattdessen **Ich habe schon ein Konto in
iCloud** (siehe [Weiteres Gerät verbinden](#weiteres-gerät-verbinden)). Hast du eine
Backup-Datei, wähle **Aus Backup wiederherstellen** (siehe [Backup](#backup)).

### Secret Key und Emergency Kit

Nach **Weiter** zeigt Passcraft **Dein Secret Key** (er beginnt mit `PC1-`).

1. Tippe auf **Emergency Kit drucken** und drucke das Blatt aus – oder schreibe den Key ab.
2. Bewahre das Blatt an einem sicheren Ort auf, getrennt von deinen Geräten.
3. Setze das Häkchen bei **Ich habe den Secret Key sicher aufbewahrt …**.
4. Tippe auf **Tresor öffnen**.

Wichtig:

- Speichere den Secret Key **nicht** als PDF in iCloud Drive und nicht in Notizen, Mails oder
  Chats. Dort läge er neben deinen verschlüsselten Daten.
- Das Master-Passwort steht **nicht** im Emergency Kit.
- Der Secret Key ändert sich nie. Ein früher gedrucktes Emergency Kit bleibt gültig.

### Emergency Kit später erneut drucken

1. Einstellungen → **Sicherheit** → Abschnitt **Wiederherstellung**.
2. **Emergency Kit erneut erstellen** → **Erstellen …**.
3. Master-Passwort eingeben und **Secret Key anzeigen** wählen.
   Face ID oder Touch ID allein reicht dafür nicht.
4. **Emergency Kit drucken**.

---

## Entsperren

Beim Öffnen fragt Passcraft nach deinem Master-Passwort. Danach kannst du Face ID oder Touch
ID einschalten.

### Face ID / Touch ID einschalten

- Nach dem ersten Entsperren fragt Passcraft **Mit Face ID entsperren?** (bzw. Touch ID).
  Wähle **Aktivieren**.
- Oder später: Einstellungen → **Sicherheit** → **Entsperren** → Schalter **Mit Face ID
  entsperren** (bzw. Touch ID).

Gut zu wissen:

- Der Schlüssel dafür liegt in der Secure Enclave des Geräts und verlässt es nie.
- **Alle 14 Tage** fragt Passcraft zusätzlich nach dem Master-Passwort.
- Wenn du Finger oder Gesicht neu registrierst, brauchst du wieder das Master-Passwort.

### Sperren

- **Mac:** Schloss-Symbol **Sperren** in der Seitenleiste, ⌘L, oder Menü
  **Passcraft → Sperren** (⇧⌘L).
- **iPhone/iPad:** Schloss-Symbol **Sperren** oben in der Seitenleiste.

---

## Einträge

Ein Eintrag ist z. B. ein Login, eine Kreditkarte oder eine sichere Notiz. Passcraft bietet
Vorlagen wie **Login**, **Passwort**, **Sichere Notiz**, **Kreditkarte**, **Bankkonto**,
**Identität**, **E-Mail-Konto**, **WLAN**, **Server**, **SSH-Schlüssel**, **API-Zugang**,
**Datenbank**, **Softwarelizenz**, **Reisepass**, **Führerschein**, **Mitgliedschaft**,
**Krypto-Wallet**, **Dokument** und **Eigene Vorlage**.

### Eintrag anlegen

1. Tippe in der Eintragsliste auf **+** (**Neuer Eintrag**, Mac: ⌘N).
2. Wähle eine Vorlage.
3. Passe den **Titel** an und tippe auf **Weiter**.
4. Fülle die Felder aus. Über **Feld hinzufügen** kommen weitere Felder dazu, z. B. Text,
   Passwort, E-Mail, URL, Telefon, Datum oder Einmal-Passwort.
5. Tippe auf **Sichern** (Mac: ⌘S).

Der Eintrag landet im **Standard-Tresor** dieses Geräts (siehe [Tresore](#tresore)). Oben im
Editor kannst du einen anderen Tresor wählen.

### Neu aus Zwischenablage

Du hast Zugangsdaten als Text kopiert, z. B. aus einer Mail? Passcraft macht daraus einen
Entwurf.

- **Mac:** Menü **Ablage → Neu aus Zwischenablage** (⇧⌘V), oder im Fenster **Neuer Eintrag**
  auf **Neu aus Zwischenablage** klicken.
- **iPhone/iPad:** Im Fenster **Neuer Eintrag** unten auf die Einsetzen-Taste neben **Neu aus
  Zwischenablage** tippen.

Passcraft erkennt Benutzername, Passwort, Website, Einmal-Passwort, private Schlüssel oder
eine IBAN und öffnet den Editor. Gespeichert wird erst mit **Sichern**. Die Zwischenablage
wird nur gelesen, wenn du es auslöst.

### Eintrag bearbeiten

1. Öffne den Eintrag.
2. Tippe auf **Bearbeiten** (Stift-Symbol, Mac: ⌘E).
3. Ändere, was du willst. Am Passwortfeld erzeugt das Würfel-Symbol (**Passwort erzeugen**)
   ein neues Passwort.
4. Tippe auf **Sichern**, oder auf **Abbrechen**, um die Änderungen zu verwerfen.

Ein ersetztes Passwort geht nicht verloren: Es steht unter **Frühere Werte** im Eintrag und
im [Verlauf](#verlauf).

### Websites und „Vorschlagen bei“

Bei jeder Website legst du fest, wo Passcraft den Login vorschlägt:
**Domain inkl. Subdomains**, **Nur dieser Host**, **Beginnt mit**, **Exakte URL** oder
**Nie vorschlagen**.

### Eintrag duplizieren

1. Halte den Eintrag in der Liste gedrückt (Mac: Rechtsklick).
2. Wähle **Duplizieren**.
3. Passe die Kopie an und tippe auf **Sichern**.

Im selben Menü findest du auch **Benutzername kopieren**, **Passwort kopieren**,
**Zu Favoriten** und **In den Papierkorb**.

### Eintrag in einen anderen Tresor verschieben

- Tippe in der Detailansicht auf den Tresornamen und wähle unter **Verschieben nach** das Ziel.
- **Nur Mac:** Einträge aus der Liste auf einen Tresor in der Seitenleiste ziehen.

### Mehrere Einträge auf einmal

- **iPhone/iPad:** In der Liste **Auswählen** tippen, Einträge markieren, dann **Aktionen**.
- **Mac:** Mit ⌘-Klick oder ⇧-Klick mehrere Einträge markieren.

Möglich sind u. a. **Zu Favoriten**, **In Tresor verschieben** und **In den Papierkorb**.

### Werte anzeigen und kopieren

- Tippe auf ein Feld, um es zu kopieren. Passwörter und Codes werden nach einer Zeit wieder
  aus der Zwischenablage entfernt (Standard: 90 Sekunden). Einstellen kannst du das unter
  Einstellungen → **Allgemein** → **Zwischenablage leeren**.
- Im Menü eines Felds: **Groß anzeigen** (Mac: ⌥⌘L) oder **Als QR-Code anzeigen**.
- Bei WLAN-Einträgen: **WLAN beitreten** zeigt einen QR-Code, mit dem andere Geräte
  beitreten, ohne das Passwort abzutippen.

---

## Passwort-Generator

Öffnen:

- über das Würfel-Symbol **Generator** in der Symbolleiste der Eintragsliste, oder
- im Editor über das Würfel-Symbol am Passwortfeld.

Es gibt drei Arten:

| Art | Wofür |
|---|---|
| **Passwort** | Zufällige Zeichen. Länge und Zeichenarten (Klein-, Großbuchstaben, Ziffern, Sonderzeichen) wählbar. Standard: 24 Zeichen. |
| **Wörter** | Zufällige Wörter aus einer Liste von 7776 deutschen Wörtern. Gut zu merken und zu tippen – z. B. für das Master-Passwort. |
| **PIN** | Nur Ziffern. Nur dort sicher, wo Fehlversuche begrenzt sind (Karten, Geräte, Türen). |

**Neu** (Mac: ⌘R) erzeugt einen neuen Vorschlag, **Kopieren** kopiert ihn. Die Anzeige
darunter zeigt die geschätzte Stärke in Bit.

---

## Einmal-Codes

Passcraft kann Einmal-Codes (TOTP) für die Zwei-Faktor-Anmeldung erzeugen.

### Einmal-Code einrichten

1. Öffne den Eintrag und tippe auf **Bearbeiten**.
2. **Feld hinzufügen** → **Einmal-Passwort**.
3. Gib den Schlüssel ein – oder:
   - **iPhone/iPad:** **QR-Code scannen** mit der Kamera, **Aus Foto** oder **Einsetzen**.
   - **Mac:** **Bildschirm scannen** (sucht den QR-Code auf dem Bildschirm, z. B. auf der
     2FA-Seite im Browser), **Aus Bild …** oder **Einsetzen**.
4. Bei **Gültiger Schlüssel** auf **Sichern** tippen.

Der Mac braucht für **Bildschirm scannen** die Erlaubnis unter Systemeinstellungen →
**Datenschutz & Sicherheit → Bildschirm- & Systemaudioaufnahme**.

Ein Export aus Google Authenticator mit mehreren Konten wird nicht übernommen. Übertrage die
Konten einzeln (in Google Authenticator: Konto → QR-Code anzeigen).

### Code verwenden

Der Eintrag zeigt den aktuellen Code mit der Restzeit. Tippe darauf, um ihn zu kopieren.
AutoFill und die Safari-Erweiterung setzen den Code auch direkt ein.

---

## Anhänge

Du kannst Dateien an einen Eintrag hängen, z. B. einen Scan des Ausweises.

1. Eintrag öffnen → **Bearbeiten**.
2. **Anhang hinzufügen …** und Datei wählen.
3. **Sichern**.

- Eine Datei darf höchstens **100 MB** groß sein.
- Ordner gehen nicht. Packe den Ordner als ZIP-Archiv und hänge das Archiv an.
- In der Detailansicht: **Öffnen**, **Sichern unter …** oder **Teilen …**.

Anhänge werden wie alles andere verschlüsselt gespeichert und synchronisiert.

---

## Tresore

Ein Tresor ist eine Sammlung von Einträgen, z. B. „Privat“ und „Familie“.

### Neuen Tresor anlegen

1. In der Seitenleiste neben **Tresore** auf **+** tippen.
2. **Neuer Tresor …** wählen.
3. Name, Symbol und Farbe wählen und auf **Anlegen** tippen.

### Tresor bearbeiten und Standard-Tresor

Halte einen Tresor in der Seitenleiste gedrückt (Mac: Rechtsklick):

- **Bearbeiten …** – Name, Symbol, Farbe.
- **Als Standard-Tresor verwenden** – neue Einträge landen hier, wenn kein Tresor
  ausgewählt ist. Das gilt auch für Safari und AutoFill.

Den Standard-Tresor findest du auch unter Einstellungen → **Allgemein** → **Standard-Tresor**.
Die Wahl gilt nur für dieses Gerät.

---

## Tresore teilen

Du kannst einen ganzen Tresor mit anderen Personen teilen, z. B. mit deiner Familie. Jede
Person braucht ein **eigenes Passcraft-Konto** und eine **eigene Apple-ID**. Alle behalten
ihr eigenes Master-Passwort und ihre eigenen privaten Tresore. Zum Teilen muss der iCloud-Sync
eingerichtet sein.

### Rollen

| Rolle | Darf |
|---|---|
| **Besitzer** | alles: einladen, Rollen ändern, entfernen, umbenennen, löschen |
| **Darf bearbeiten** | Einträge lesen und ändern |
| **Nur lesen** | Einträge nur lesen |

Nur der Besitzer verwaltet die Mitglieder. Der Besitz lässt sich nicht übertragen.

### Person einladen (Besitzer)

1. Tresor in der Seitenleiste gedrückt halten (Mac: Rechtsklick) → **Teilen …**.
   Auf dem iPhone geht auch: nach links wischen → **Teilen**.
2. **Person einladen** wählen.
3. Bei **Für wen?** einen Namen eingeben (nur für deine Übersicht).
4. Die **Berechtigung** wählen: **Darf bearbeiten** oder **Nur lesen**.
5. Bei **Dein Name** eingeben, wie dich die anderen sehen.
6. **Einladung erstellen**.
7. Zeige den **QR-Code** vor Ort, oder wähle **Link senden** bzw. **Link kopieren**.

Wichtig:

- Eine Einladung gilt **7 Tage** und für **genau eine Person**.
- Der Link ist wie ein Schlüssel: Wer ihn zuerst öffnet, tritt bei. Schicke ihn nur direkt
  an die Person.
- Beim ersten Teilen zieht der Tresor in einen eigenen iCloud-Bereich um. Bei vielen
  Einträgen kann das eine Minute dauern.
- Damit die Person beitreten kann, muss Passcraft auf einem deiner Geräte **geöffnet und
  entsperrt** sein.

### Einladung annehmen

1. In der Seitenleiste neben **Tresore** auf **+** tippen → **Einladung annehmen …**.
2. **QR-Code scannen** oder **Link einfügen** und **Weiter**.
3. Prüfe, wer dich einlädt und welcher Tresor es ist.
4. Bei **Dein Name** deinen Vor- oder Spitznamen eingeben.
5. **Beitreten**.

Danach steht der Tresor mit **Wartet auf …** in der Seitenleiste. Sobald Passcraft beim
Besitzer geöffnet und entsperrt ist, erscheint der Tresor von selbst.

### Sicherheitscode vergleichen

Bei jedem Mitglied gibt es **Sicherheitscode …**. Die andere Person sieht denselben Code in
ihrer App. Stimmen beide überein, hat niemand die Freigabe manipuliert.

### Mitglieder verwalten (Besitzer)

Im Fenster **Teilen** bzw. **Mitglieder …**:

- **Rolle ändern:** beim Mitglied die Berechtigung umstellen.
- **Entfernen …:** Der Tresor bekommt einen neuen Schlüssel. Was schon auf den Geräten der
  Person liegt, bleibt dort lesbar. Ändere wichtige Passwörter des Tresors.
- **Zurückziehen:** eine offene Einladung ungültig machen.
- **Freigabe beenden …** → **Für alle beenden:** Alle Mitglieder verlieren den Zugriff, der
  Tresor bleibt bei dir.

### Tresor verlassen (Mitglied)

Tresor gedrückt halten (Mac: Rechtsklick) → **Tresor verlassen …** → **Verlassen**. Der Tresor
verschwindet von all deinen Geräten. Der Besitzer kann dich wieder einladen.

---

## Weiteres Gerät verbinden

Beide Geräte müssen mit **derselben Apple-ID** bei iCloud angemeldet sein.

### Auf dem neuen Gerät

1. Passcraft öffnen und **Ich habe schon ein Konto in iCloud** wählen.
2. Jetzt hast du zwei Wege:
   - **Secret Key eingeben:** Key aus dem Emergency Kit und Master-Passwort eingeben, dann
     **Entsperren**. Fertig.
   - **Mit anderem Gerät verbinden:** Das neue Gerät zeigt einen QR-Code. Weiter mit den
     nächsten Schritten.

### Auf dem eingerichteten Gerät

1. Passcraft entsperren.
2. Einstellungen → **Sync & Geräte** → **Gerät hinzufügen** → **Hinzufügen …**.
3. Mit Face ID, Touch ID oder Gerätecode bestätigen.
4. **QR-Code scannen** und den Code des neuen Geräts scannen.
   Hat das eingerichtete Gerät keine Kamera (z. B. ein Mac): **Code hier anzeigen** wählen
   und auf dem neuen Gerät **Code des anderen Geräts scannen** tippen.

### Bestätigen

1. Beide Geräte zeigen einen 6-stelligen **Bestätigungscode**.
2. Stimmen sie überein, auf dem neuen Gerät **Ja, Codes stimmen überein** wählen.
   Stimmen sie nicht überein: **Nein, abbrechen**.
3. Auf dem neuen Gerät das Master-Passwort eingeben.

Der QR-Code enthält nur einen einmaligen öffentlichen Schlüssel und ist kein Geheimnis. Dein
Secret Key geht verschlüsselt über iCloud und erscheint auf keinem Bildschirm. Nach 10 Minuten
erscheint ein neuer Code.

---

## iCloud-Sync

Passcraft speichert deine Einträge Ende-zu-Ende-verschlüsselt in deiner privaten iCloud.
Apple kann sie nicht lesen.

### Sync-Status

Unten in der Seitenleiste steht der Sync-Status. Ein Klick (bzw. Tippen) zeigt Details.
Alles Weitere unter Einstellungen → **Sync & Geräte**.

| Anzeige | Bedeutung |
|---|---|
| **Synchronisiert** | Alles ist abgeglichen. |
| **Synchronisiere …** | Der Abgleich läuft gerade. |
| **1 Änderung wartet** / **… Änderungen warten** | Lokale Änderungen sind noch nicht in iCloud, z. B. weil du offline bist. |
| **Sync-Problem** | Ein Fehler ist aufgetreten. Die Meldung darunter nennt den Grund. |
| **Aus** | Der Sync ist auf diesem Gerät ausgeschaltet oder iCloud ist nicht verfügbar. |

Mit **Jetzt synchronisieren** startest du den Abgleich von Hand. Mit dem Schalter
**iCloud-Sync auf diesem Gerät** schaltest du ihn für dieses Gerät aus und wieder ein. Deine
anderen Geräte sind davon nicht betroffen.

### Vollständigkeit und Abweichungen

Passcraft prüft regelmäßig, ob dieses Gerät und iCloud wirklich denselben Stand haben. Unter
Einstellungen → **Sync & Geräte** → **Vollständigkeit** siehst du das Ergebnis. Mit **Prüfen**
startest du die Prüfung sofort. Ein grünes Häkchen heißt: vollständig.

Findet die Prüfung etwas, erscheint die Zeile **Abweichungen** (oder **Abweichungen anzeigen
…** in den Sync-Details). Mögliche Befunde:

- **fehlten hier und wurden nachgeladen** – war unvollständig, ist behoben.
- **fehlten in iCloud und werden neu hochgeladen** – wird gerade behoben.
- **von anderen Geräten hochgeladen, aber von iCloud nicht geliefert** – ein anderes Gerät hat
  etwas hochgeladen, das hier nicht angekommen ist.
- **aus iCloud abgewiesen** – ein Datensatz hat die Prüfung nicht bestanden und wurde nicht
  übernommen.
- **in iCloud aufgelistet, aber nicht lesbar**
- **Anhänge ohne Inhalt** – die Datei eines Anhangs ist noch nicht da.

Was du tun kannst:

1. Abwarten. Offene Abweichungen behebt meist die nächste Prüfung, sobald ein Gerät online ist,
   das den Datensatz vollständig hat.
2. **Jetzt erneut prüfen**.
3. Wenn es bleibt: **Alles neu aus iCloud abrufen**. Das Gerät liest alle Daten noch einmal
   und führt sie mit den lokalen zusammen. **Es wird nichts gelöscht.**

### Wenn iCloud-Daten gelöscht wurden

Wurden die Passcraft-Daten in iCloud gelöscht (z. B. in den iCloud-Einstellungen), hält
Passcraft den Sync an und zeigt **iCloud-Daten wurden gelöscht**. Auf dem Gerät ist nichts
gelöscht. Du wählst:

- **Wieder hochladen** – lädt die Daten dieses Geräts als neue Kopie nach iCloud.
- **Nur auf diesem Gerät behalten** – der Sync bleibt hier aus, bis du ihn wieder
  einschaltest.
- **Später entscheiden**

Jedes deiner Geräte fragt selbst.

---

## Automatisch ausfüllen

### AutoFill (iPhone, iPad und Mac)

Mit AutoFill setzt Passcraft Passwörter, Einmal-Codes und Passkeys in Apps und Websites ein.

Einrichten:

- **iPhone/iPad:** Einstellungen-App → **Allgemein** → **Automatisch ausfüllen & Passwörter** →
  **Passcraft** einschalten.
- **Mac:** Systemeinstellungen → **Allgemein** → **Automatisch ausfüllen & Passwörter** →
  **Passcraft** einschalten.

(Die genauen Namen können je nach System-Version leicht abweichen.)

Verwenden: Tippe in ein Login-Feld und wähle Passcraft in der Leiste über der Tastatur bzw. im
Vorschlagsmenü. Passcraft fragt nach Face ID / Touch ID oder dem Master-Passwort.

- Für Face ID / Touch ID in AutoFill muss die biometrische Entsperrung in der App
  eingeschaltet sein.
- Passcraft kann neue **Passkeys** sichern. Gibt es schon einen Login für diese Website und
  diesen Benutzer, kommt der Passkey dort hinzu.
- Passt ein Login nur zu einer **ähnlichen** Adresse, warnt Passcraft und fragt nach, bevor
  es ihn einsetzt (siehe unten).

### Safari-Erweiterung (Mac, iPhone und iPad)

Die Erweiterung zeigt in Login-Feldern einen Passcraft-Knopf, sichert neue Logins und schlägt
starke Passwörter vor.

Einschalten:

- **Mac:** Safari → Einstellungen → **Erweiterungen** → **Passcraft für Safari** einschalten.
  Bei den Berechtigungen „Auf allen Websites erlauben“ oder pro Website zulassen.
- **iPhone/iPad:** Einstellungen-App → **Apps → Safari → Erweiterungen** → **Passcraft für
  Safari** einschalten.

Verwenden:

- **Ausfüllen:** Ins Feld klicken, auf den Passcraft-Knopf klicken und den Eintrag wählen.
  Mit der Tastatur: ↓ öffnet das Menü, ↑↓ wählt, ↩ füllt aus, Esc schließt.
  Passcraft füllt nie von selbst aus, nur nach deinem Klick.
- **Einmal-Code:** Am Code-Feld bietet das Menü Einträge mit Einmal-Passwort an.
- **Starkes Passwort:** Bei einem Feld für ein neues Passwort **Starkes Passwort verwenden**.
- **Sichern:** Nach dem Anmelden fragt ein Banner **Login sichern?** bzw.
  **Passwort aktualisieren?**. Erst mit **Sichern** wird gespeichert. Das alte Passwort bleibt
  im Verlauf.
- **Symbolleiste:** Das Passcraft-Symbol zeigt die Logins der aktuellen Seite mit
  **Ausfüllen** und Kopieren-Knöpfen, eine Suche, **Zuletzt benutzt**, **+ Neuer Login** und
  **Sperren**.
- **Entsperren:** im Symbol mit Touch ID / Face ID oder Master-Passwort. Die Erweiterung sperrt
  sich nach 10 Minuten ohne Nutzung von selbst.
- Die Erweiterung arbeitet nur auf **https**-Seiten.

### Warnung vor Phishing-Seiten

Passcraft setzt ein Passwort nur auf der Website ein, für die es gespeichert ist (dieselbe
Domain mit Subdomains). Ähnelt die Adresse nur einer gespeicherten (z. B. `paypa1.com` statt
`paypal.com`), warnt Passcraft: **Achtung: mögliche Phishing-Seite**.

1. Lies die Adresse in der Adressleiste genau. Passcraft zeigt beide Adressen mit markiertem
   Unterschied.
2. Im Zweifel: Seite schließen (**Seite verlassen**) und die Adresse selbst eintippen.
3. Nur wenn du **sicher** bist, dass beide Adressen zum selben Anbieter gehören: **Gehört
   zusammen …** und bestätigen. Danach bietet Passcraft den Login auch dort an.

---

## Import und Export

### Aus einem anderen Passwort-Manager importieren

1. Einstellungen → **Daten** → **Importieren** → **Importieren …**
   (oder Symbol **Importieren** in der Symbolleiste, Mac: Menü **Ablage → Importieren …**).
2. Wähle die Herkunft. Passcraft zeigt eine kurze Anleitung für den Export.
3. Ziehe die Exportdatei ins Fenster oder wähle **Datei auswählen …**.
4. Prüfe die Vorschau und starte den Import.
5. **Lösche die Exportdatei danach** – sie ist unverschlüsselt.

| Herkunft | Format |
|---|---|
| **1Password** | 1PUX-Export (mit Anhängen, ohne Passkeys) |
| **Apple Passwörter** | CSV (auch Safari) |
| **Bitwarden** | JSON, nicht verschlüsselt (auch Vaultwarden) |
| **Chrome, Edge, Brave** | CSV-Export |
| **Firefox** | CSV-Export |
| **KeePassXC** | CSV-Export |
| **Andere CSV-Datei** | erste Zeile mit Spaltennamen, z. B. Titel, URL, Benutzername, Passwort, Notizen, TOTP |

Schon importierte Einträge erkennt Passcraft wieder. Importierst du später erneut, siehst du
vorher, was neu ist und was sich in der Quelle geändert hat. Bei **Konflikten** wählst du
**Meine behalten**, **Aus der Datei übernehmen** oder **Beide behalten**.

### Direkt übertragen (Credential Exchange)

Ab iOS 26 bzw. macOS 26 können Passwort-Manager Daten direkt austauschen, ohne Datei. Das
überträgt auch **Passkeys**.

**Nach Passcraft:**

1. Passcraft einrichten und entsperren.
2. In der anderen App den Export starten und **Passcraft** als Ziel wählen
   (bei 1Password: **Einstellungen → Erweitert → Export starten**).
3. In Passcraft wählen:
   - **Nur Passkeys übernehmen** – Passkeys zu vorhandenen Einträgen hinzufügen, z. B. nach
     einem Import der .1pux-Datei.
   - **Vorhandene aktualisieren** – vorhandene Einträge aktualisieren, neue hinzufügen.
   - **Alles als neue Einträge importieren**.

**Von Passcraft zu einer anderen App:**

1. Einstellungen → **Daten** → **An anderen Passwort-Manager übertragen** → **Übertragen …**.
2. Tresore wählen.
3. Mit Face ID, Touch ID oder Gerätecode bestätigen.
4. Im Systemdialog die Ziel-App wählen.

Anhänge, Papierkorb und Verlauf werden nicht übertragen. In Passcraft bleibt alles unverändert.

---

## Backup

Ein Backup ist eine verschlüsselte Datei mit allen Tresoren, Einträgen, Anhängen und dem
Verlauf. Du kannst sie außerhalb von iCloud aufbewahren, z. B. auf einem USB-Stick.

### Backup erstellen

1. Einstellungen → **Daten** → **Backup erstellen …**.
2. Mit Face ID, Touch ID oder Gerätecode bestätigen.
3. Speicherort wählen.

Zum Öffnen brauchst du dein Master-Passwort (das beim Erstellen gültige) **und** deinen Secret
Key. Bewahre das Emergency Kit auf, aber nicht am selben Ort wie das Backup.

### Backup wiederherstellen

- **Neues Gerät:** Auf dem Startbildschirm **Aus Backup wiederherstellen** → **Backup-Datei
  wählen …** → Secret Key und Master-Passwort eingeben.
- **Mit vorhandenem Tresor zusammenführen:** Einstellungen → **Daten** → **Backup
  zusammenführen** → **Datei wählen …**. Es wird nichts überschrieben. Was du seitdem
  gelöscht hast, bleibt gelöscht.

---

## Sicherheitscheck

In der Seitenleiste unter **Sicherheitscheck** prüft Passcraft alle Einträge und zeigt eine
Punktzahl von 0 bis 100.

| Befund | Bedeutung |
|---|---|
| **Kompromittierte Passwörter** | Das Passwort taucht in bekannten Datenlecks auf (nur mit Leak-Check). |
| **Schwache Passwörter** | Leicht zu erraten. |
| **Mehrfach verwendete Passwörter** | Dasselbe Passwort in mehreren Einträgen. |
| **Unsichere Websites (http)** | Die Website wird unverschlüsselt aufgerufen. |
| **Läuft bald ab** / **Abgelaufen** | z. B. Reisepass, Führerschein, Karte. |
| **Alte Passwörter** | Seit über einem Jahr unverändert. |
| **Doppelte Einträge** | Gleiche Website und gleicher Benutzername. |
| **Zwei-Faktor-Authentifizierung verfügbar** | Die Website bietet Einmal-Codes an. |
| **Passkey verfügbar** | Die Website unterstützt Passkeys. |

Nützliche Aktionen:

- **Auf https umstellen** bzw. **Alle auf https umstellen** für unsichere Websites.
- **Zusammenführen …** bzw. **Alle zusammenführen …** für doppelte Einträge. Vorher siehst du
  genau, was passiert. Nichts geht verloren.
- **Ignorieren** blendet einen Befund für diesen Eintrag aus. Unter **Ignoriert** holst du ihn
  mit **Nicht mehr ignorieren** zurück. Änderst du das Passwort, wird es wieder geprüft.
- **Websites prüfen …** findet Logins von Diensten, deren Domain es nicht mehr gibt. Nur auf
  Knopfdruck, nur per DNS.

### Leak-Check (Datenlecks)

Der Leak-Check ist **standardmäßig aus**. Einschalten:

- im Sicherheitscheck bei **Online-Leak-Check ist aus** → **Aktivieren …**, oder
- Einstellungen → **Sicherheit** → **Datenlecks** → **Passwörter auf bekannte Datenlecks
  prüfen**.

Dabei werden nur die ersten 5 Zeichen eines Hashwerts jedes Passworts an den Dienst „Have I
Been Pwned“ geschickt. Passwörter, Benutzernamen und Websites verlassen das Gerät nie. Alle
anderen Prüfungen laufen nur auf deinem Gerät.

---

## Verlauf

Jede Änderung an einem Eintrag wird signiert gespeichert. Der Verlauf wird nie umgeschrieben.

### Früheren Stand ansehen und wiederherstellen

1. Eintrag öffnen.
2. **Verlauf** (Uhr-Symbol, Mac: ⌘Y).
3. Einen früheren Stand wählen.
4. **Diesen Stand wiederherstellen** → **Wiederherstellen**.

Wiederherstellen legt eine neue Änderung an. Die heutigen Werte bleiben im Verlauf erhalten.
Im Verlauf siehst du auch, welches Gerät oder ob ein KI-Assistent etwas geändert hat.

### Speicher sparen (optional)

Einstellungen → **Daten** → **Speicher**:

- **Lange Verläufe zusammenfassen** – bei Einträgen mit sehr vielen Änderungen werden alte
  durch eine signierte Zusammenfassung ersetzt. Aktueller Stand und alle früheren Passwörter
  bleiben immer erhalten.
- **Änderungsdetails aufbewahren** – wie lange sichtbar bleibt, wer was wann geändert hat.

---

## Papierkorb und Fundbüro

### Papierkorb

- **In den Papierkorb:** Eintrag gedrückt halten (Mac: Rechtsklick) → **In den Papierkorb**,
  auf dem iPhone auch nach links wischen. Mac: ⌘⌫.
- **Zurückholen:** In der Seitenleiste **Papierkorb** öffnen → **Wiederherstellen**.
- **Endgültig löschen:** im Papierkorb **Endgültig löschen …** oder **Papierkorb leeren**.
  Das gilt auf allen Geräten und in iCloud und lässt sich nicht rückgängig machen. Nur ein
  älteres Backup enthält den Eintrag dann noch.

Unter Einstellungen → **Daten** → **Papierkorb automatisch leeren** kannst du wählen, dass alte
Einträge nach 7, 30 oder 90 Tagen endgültig gelöscht werden. Standard ist **Nie**.

### Fundbüro

Passcraft schreibt jede Änderung auf diesem Gerät zusätzlich in ein verschlüsseltes
Änderungsprotokoll (etwa 90 Tage, nur auf diesem Gerät). Geht durch einen Absturz oder ein
Sync-Problem etwas verloren, taucht es im **Fundbüro** auf.

- Das **Fundbüro** erscheint in der Seitenleiste nur, wenn es etwas gefunden hat.
- Du erreichst es auch über Einstellungen → **Daten** (Zeile mit dem Untertitel
  „Änderungsprotokoll der letzten 90 Tage“) → **Öffnen …**.
- Pro Fund: **Eintrag wiederherstellen** bzw. **Wiederherstellen** oder **Verwerfen**.

---

## Tresor löschen

1. Tresor in der Seitenleiste gedrückt halten (Mac: Rechtsklick) → **Tresor löschen …**.
2. Wähle, was mit den Einträgen passiert:
   - **In einen anderen Tresor verschieben** – Werte, frühere Passwörter und Anhänge ziehen
     mit um, oder
   - **Mit dem Tresor endgültig löschen**.
3. Zur Bestätigung den **Namen des Tresors** eingeben.
4. **Verschieben und Tresor löschen** bzw. **Tresor und Einträge löschen** und mit Face ID /
   Touch ID bestätigen.

Gut zu wissen:

- Das Löschen gilt für alle deine Geräte und lässt sich nicht rückgängig machen.
- Deinen einzigen eigenen Tresor kannst du nicht löschen. Lege zuerst einen anderen an.
- Hatte ein anderes Gerät inzwischen etwas im Tresor geändert, geht das nicht verloren: Der
  Eintrag landet mit dem Tag **Aus gelöschtem Tresor** in deinem ersten Tresor.
- **Geteilter Tresor:** Nur der Besitzer kann ihn löschen. Die Mitglieder verlieren den
  Zugriff und sehen einen Hinweis. Was ein Mitglied geändert hat, ohne dass du es gesehen
  hast, behält es in seinem eigenen Tresor. Mitglieder können einen geteilten Tresor nur
  **verlassen**.

---

## Mac-Extras

### Tastenkürzel (nur Mac)

| Kürzel | Aktion |
|---|---|
| ⌘N | Neuer Eintrag |
| ⇧⌘V | Neu aus Zwischenablage |
| ⌘E | Bearbeiten |
| ⌘S | Sichern (im Editor) |
| ⌘Y | Verlauf |
| ⌘⌫ | In den Papierkorb legen |
| ⌥⌘L | Passwort groß anzeigen |
| ⌘R | Neues Passwort im Generator |
| ⌘[ / ⌘] | Zurück / Vorwärts |
| ⌘L / ⇧⌘L | Sperren |
| ⇧⌘K | KI-Chat ein- und ausblenden |
| ⌘, | Einstellungen |

### Integrationen (nur Mac, standardmäßig aus)

Unter Einstellungen → **Integrationen** gibt es drei Funktionen für Fortgeschrittene. Alle
sind **ausgeschaltet**, bis du sie einschaltest, und funktionieren nur, solange Passcraft
geöffnet und entsperrt ist. Jede Änderung steht im Verlauf und lässt sich zurücknehmen.

- **KI-Zugriff** (MCP): Ein externer KI-Assistent hilft beim Aufräumen (Websites, Felder, Tags,
  Duplikate). Er sieht Titel, Benutzernamen, Websites und Tags. Passwörter und andere
  Geheimnisse bekommt er nur einzeln und nur nach deiner Bestätigung mit Touch ID. Er kann
  nichts endgültig löschen. Was er liest, verarbeitet auch sein Anbieter.
- **Kommandozeile** (`pc`): Programme im Terminal lesen Geheimnisse über Secret-Referenzen
  (`op://Tresor/Eintrag/Feld`), kompatibel zu 1Passwords `op`. Jede Terminal-Sitzung fragt
  beim ersten Zugriff nach Touch ID. Die Referenz eines Felds kopierst du mit
  **Secret-Referenz kopieren**.
- **KI-Chat:** ein Chat rechts im Hauptfenster (⇧⌘K) zum Aufräumen. Geheime Werte bekommt nur
  ein lokales, geprüftes Modell auf deinem Mac – und nur für einen Eintrag, den du mit Touch ID
  freigibst. Der Chat wird nicht gespeichert.

Auf dem iPhone/iPad steht unter **Integrationen** nur der Hinweis **Nur auf dem Mac**.

---

## Sicherheit in Kürze

- **Ende-zu-Ende-verschlüsselt:** Deine Daten werden auf deinem Gerät verschlüsselt. In iCloud
  liegt nur verschlüsselter Inhalt. Weder Apple noch wir können ihn lesen.
- **Zwei Schlüssel:** Zum Entschlüsseln braucht es Master-Passwort **und** Secret Key
  (128 Bit Zufall). Gestohlene Daten sind ohne den Secret Key wertlos – auch bei einem
  schwachen Master-Passwort.
- **Post-Quanten-Kryptografie:** Schlüsselaustausch und Signaturen kombinieren ein bewährtes
  Verfahren mit einem neuen, gegen Quantencomputer entworfenen Verfahren
  (X25519 + ML-KEM-768, Ed25519 + ML-DSA-65). Ein Angreifer müsste beide brechen.
  Ausnahme: Passkeys selbst verwenden das von Websites vorgegebene Verfahren (P-256); ihre
  Speicherung in Passcraft ist trotzdem so geschützt.
- **Signierter Verlauf:** Jede Änderung ist signiert. Manipulierte Daten aus dem Sync werden
  erkannt und verworfen.
- **Selbsttest:** Einstellungen → **Sicherheit** → **Kryptografie** → **Selbsttest** prüft die
  Verschlüsselung auf deinem Gerät.

Nicht schützen kann Passcraft ein Gerät, das vollständig mit Schadsoftware übernommen ist,
oder den Fall, dass du Master-Passwort **und** Emergency Kit weitergibst.

---

## Häufige Fragen

### Ich habe mein Master-Passwort vergessen.

Das Master-Passwort lässt sich **nicht** zurücksetzen – auch nicht mit dem Emergency Kit, denn
dort steht nur der Secret Key. Solange ein Gerät noch mit Face ID / Touch ID entsperrt, kommst
du dort an deine Einträge. Spätestens nach 14 Tagen fragt Passcraft aber wieder nach dem
Master-Passwort. Ohne das Master-Passwort sind die Daten nicht wiederherstellbar.

### Ich habe meinen Secret Key verloren.

Solange ein Gerät eingerichtet ist, kannst du ihn dort wieder anzeigen und ein neues Emergency
Kit drucken: Einstellungen → **Sicherheit** → **Emergency Kit erneut erstellen**. Ein neues
Gerät kannst du auch ohne Abtippen über **Mit anderem Gerät verbinden** einrichten.

### „In deiner iCloud liegt ein anderes Passcraft-Konto.“

In deiner iCloud gehört der Passcraft-Datensatz zu einem anderen Konto als auf diesem Gerät,
z. B. von einer früheren Installation. Damit sich die Konten nicht vermischen, ist der Sync
aus.

- **Ist das Konto in iCloud dein richtiges?** Dann setze dieses Gerät zurück (Einstellungen →
  **Erweitert** → **Dieses Gerät zurücksetzen**) und richte es mit **Ich habe schon ein Konto
  in iCloud** neu ein. Achtung: Einträge, die nur auf diesem Gerät liegen, gehen dabei
  verloren. Sichere sie vorher.
- **Ist das Konto auf diesem Gerät dein richtiges?** Dann wähle unter Einstellungen →
  **Sync & Geräte** **iCloud mit diesem Gerät ersetzen …** → **Löschen und dieses Konto
  hochladen**. Das andere Konto wird in iCloud mit allen Einträgen gelöscht und kann nicht
  wiederhergestellt werden.

### Der Sync kommt nicht voran.

1. Prüfe, ob das Gerät online und bei iCloud angemeldet ist.
2. Einstellungen → **Sync & Geräte**: Steht dort **Aus**, schalte **iCloud-Sync auf diesem
   Gerät** ein.
3. **Jetzt synchronisieren** tippen.
4. Unter **Vollständigkeit** **Prüfen** und ggf. **Abweichungen** ansehen.
5. Hilft das nicht: Einstellungen → **Erweitert** → **Alles neu aus iCloud abrufen**. Es wird
   nichts gelöscht.
6. Für einen Fehlerbericht: Einstellungen → **Erweitert** → **Diagnoseprotokoll**. Es
   enthält nur Zustände und Zahlen, keine Inhalte.

### Die Safari-Erweiterung zeigt „Keine passenden Logins“, obwohl ich ein Konto habe.

Passcraft bietet einen Login nur auf der Domain an, für die er gespeichert ist. Gehören beide
Adressen sicher zum selben Anbieter, nutze **Gehört zusammen …** oder ergänze die Website im
Eintrag.

### Wie lange bleiben kopierte Passwörter in der Zwischenablage?

Standard sind 90 Sekunden, außerdem werden sie beim Sperren und Beenden entfernt. Ändern unter
Einstellungen → **Allgemein** → **Zwischenablage leeren**. Ohne **An andere Geräte
weitergeben** bleiben sie auf diesem Gerät.

### Wie lösche ich alles?

- **Nur dieses Gerät:** Einstellungen → **Erweitert** → **Dieses Gerät zurücksetzen**. Aus
  iCloud lässt sich das Konto mit Secret Key und Master-Passwort wieder einrichten.
- **Konto und alle Daten:** Einstellungen → **Erweitert** → **Konto und alle Daten löschen**.
  Das löscht auf diesem Gerät und in iCloud, endgültig.
