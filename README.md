# Private Vermögensverwaltung mit Nuclos

Dieses Projekt beschreibt den Aufbau einer privaten Immobilienverwaltung in
[Nuclos](https://www.nuclos.de/). Immobilien sind die erste Anlageklasse;
Depots und weitere Vermögenswerte sollen später denselben Vermögenskern nutzen.

**Stand:** Bauplan für eine neue Nuclos-Anwendung, keine fertige Anwendung und
kein importierbares Nuclet. Die unten aufgeführten Objekte, Masken, Rechte und
Prüfungen müssen in einer Nuclos-Instanz eingerichtet und getestet werden.
Eine automatische Betriebskostenabrechnung, Buchhaltung, Bankanbindung,
Steuerberechnung oder Anlageberatung ist nicht enthalten.

## Einrichtung

1. Eine zum gewählten Nuclos-Release passende Testinstallation nach der
   [Nuclos-Dokumentation](https://wiki.nuclos.de/) einrichten. Datenbank,
   Dokumente und Konfiguration regelmäßig sichern; die Wiederherstellung testen.
   Zunächst ausschließlich Testdaten verwenden.
2. Im Nuclos-Designer ein eigenes Nuclet, z. B. `PrivateVermoegensverwaltung`,
   anlegen. Die Businessobjekte unten in der angegebenen Reihenfolge erstellen.
   Die Tabellen nennen fachliche Felder; `ID` ist jeweils der von Nuclos
   verwaltete Schlüssel. Referenzen als **Referenzfelder**, nicht als freie
   Texte, anlegen. Bei Bedarf Auswahlwerte als eigene Stammdatenobjekte
   statt als Freitext anlegen.
3. Pflichtfelder, Eindeutigkeit, Zugriffsrechte und Masken konfigurieren sowie
   die beschriebenen fachlichen Prüfungen mit geeigneten Nuclos-Regeln
   umsetzen. Eine bloße Felddefinition setzt diese Prüfungen nicht automatisch um.
4. Die [Abnahmeszenarien](#abnahme-mit-testdaten) ausführen. Erst danach
   eine Sicherung erstellen und die Konfiguration als Nuclet in eine getrennte
   Zielinstanz übertragen. Zuvor den Import auf einer Kopie testen.
   Nuclets transportieren die Anwendung; Bestandsdaten werden separat importiert.

Die genauen Menübezeichnungen und unterstützten Versionen sind der
Dokumentation des eingesetzten Releases zu entnehmen:
[Businessobjekte](https://wiki.nuclos.de/display/SBLOW/Businessobjekt) und
[Import und Export](https://wiki.nuclos.de/display/SBLOWEN/Import+and+export).

## Datenmodell

Alle Beträge werden in **Euro-Cent als ganze Zahlen** gespeichert, ohne
Fließkomma. Bei der Einrichtung den Wertebereich des gewählten Nuclos-Feldtyps
prüfen; Eingabe und Anzeige müssen Cent eindeutig erkennen lassen. Nummern sind
je Businessobjekt eindeutig, mit Ausnahme der Einheitennummer (siehe unten).
Datumsgrenzen sind einschließlich; ein leeres Enddatum bedeutet „unbefristet“.
Pflichtfelder sind mit `*` gekennzeichnet.

### Gemeinsamer Vermögenskern

| Businessobjekt | Felder |
| --- | --- |
| Vermögenswert | Nummer*, Bezeichnung*, Art* (`Immobilie`, später z. B. `Depot` oder `Sonstiges`), Status* (`aktiv`, `inaktiv`), Notiz |
| Bewertung | Vermögenswert*, Stichtag*, Wert in Cent*, Quelle, Notiz |
| Dokument | Vermögenswert*, Bezeichnung*, Dokumentdatei*, Dokumentdatum, Notiz |

Ein Vermögenswert kann mehrere Bewertungen und Dokumente haben. Pro
Vermögenswert und Stichtag darf es höchstens eine Bewertung geben; der Wert
ist nicht negativ. Für eine Vermögensübersicht je Vermögenswert die letzte
Bewertung **am oder vor dem gewählten Stichtag** verwenden. Ohne Bewertung
ist der Wert unbekannt, nicht null. Eine Gesamtsumme ist nur für die bewerteten
Vermögenswerte auszuweisen; fehlende Bewertungen müssen erkennbar bleiben.
Immobilien und ihre Einheiten dürfen dabei nicht doppelt gezählt werden.

### Immobilienverwaltung

| Businessobjekt | Felder |
| --- | --- |
| Immobilie | Vermögenswert*, Straße und Hausnummer*, PLZ*, Ort*, Land*, Beschreibung |
| Einheit | Immobilie*, Nummer*, Bezeichnung*, Nutzungsart* (z. B. Wohnung, Gewerbe, Stellplatz), Fläche in m², Notiz |
| Kontakt | Nummer*, Name*, Anschrift, E-Mail, Telefon, Notiz |
| Mietvertrag | Nummer*, Einheit*, Beginn*, Ende, Status* (`Entwurf`, `aktiv`, `beendet`), monatliche Kaltmiete in Cent*, monatliche Betriebskostenvorauszahlung in Cent*, vereinbarte Kaution in Cent*, Notiz |
| Vertragskontakt | Mietvertrag*, Kontakt*, Rolle* (`Mieter`, `Vermieter`), Notiz |
| Forderung | Mietvertrag*, Art* (`Kaltmiete`, `Betriebskostenvorauszahlung`, `Kaution`, `Sonstiges`), Zeitraum von/bis, Fälligkeit*, Betrag in Cent*, Notiz |
| Zahlung | Mietvertrag*, Datum*, Betrag in Cent*, Verwendungszweck, Notiz |
| Zahlungszuordnung | Zahlung*, Forderung*, Betrag in Cent* |
| Ausgabe | Immobilie*, Einheit (optional), Datum*, Kategorie*, Betrag in Cent*, Empfänger (Kontakt, optional), Beleg (Dokument, optional), Notiz |
| Aufgabe | Immobilie*, Einheit (optional), Titel*, Fälligkeitsdatum, Status* (`offen`, `erledigt`), Kontakt (optional), Notiz |

Die Immobilie verweist eindeutig auf einen Vermögenswert der Art `Immobilie`;
ein solcher Vermögenswert soll genau einen Immobiliendatensatz haben. Den
Vermögenswert zunächst anlegen und die Immobilie anschließend verknüpfen;
unvollständige Stammdaten vor Auswertungen prüfen. Eine Einheit
gehört zu genau einer Immobilie. Ihre Nummer ist innerhalb dieser Immobilie
eindeutig. Ein Mietvertrag gehört zu genau einer Einheit; mehrere Mieter bzw.
Vermieter werden über Vertragskontakte erfasst. Eine Kombination aus Vertrag,
Kontakt und Rolle darf nur einmal vorkommen. Für aktive und beendete Verträge
muss jeweils mindestens ein Mieter und ein Vermieter erfasst sein. Den Vertrag
zunächst als Entwurf speichern, Kontakte zuordnen und erst dann aktivieren.

Ende darf nicht vor Beginn liegen; für beendete Verträge ist es Pflicht.
Aktive und beendete Mietverträge derselben Einheit dürfen sich zeitlich nicht
überschneiden; Entwürfe zählen nicht als Belegung. Eine Einheit an einem
Stichtag als belegt anzeigen, wenn ein aktiver oder beendeter Vertrag den
Stichtag einschließt, andernfalls als frei. So bleibt die historische Belegung
auch nach Vertragsende sichtbar. Beim Beenden Enddatum und Status gemeinsam
pflegen.

Geldbeträge in Verträgen sind nicht negativ; Forderungen, Zahlungen und
Zuordnungen müssen positiv sein. Ausgaben sind nicht negativ. Bei einer
Zuordnung müssen Zahlung und Forderung zum selben Vertrag gehören. Die Summe
der Zuordnungen darf weder den Zahlungsbetrag noch den Forderungsbetrag
überschreiten. Offen = Forderungsbetrag minus zugeordnete Zahlungen;
nicht zugeordnete Zahlung = Zahlungsbetrag minus Zuordnungen.
Teilzahlungen und Zahlungen für mehrere Forderungen sind damit möglich.
Kautionen getrennt von Miete und Betriebskostenvorauszahlungen erfassen.
Bei Ausgabe und Aufgabe muss eine angegebene Einheit zur angegebenen
Immobilie gehören; ein angegebener Beleg muss zu deren Vermögenswert gehören.

Forderungen werden in dieser ersten Ausbaustufe **manuell** angelegt, ebenso
Zahlungen und deren Zuordnungen. Monatliche Vertragsbeträge erzeugen noch keine
automatischen Forderungen. Betriebskostenvorauszahlungen und Ausgaben sind nur
Erfassungsdaten, keine rechtssichere Nebenkostenabrechnung. Änderungen von
Vertragsbeträgen sind nicht historisiert: für Zeiträume mit anderen Beträgen
die Forderungen ausdrücklich mit den jeweils gültigen Werten erfassen.

## Masken, Auswertungen und Rechte

* Auf der Immobilie Einheiten, Aufgaben, Ausgaben, Dokumente und Bewertungen
  anzeigen; auf der Einheit die Mietverträge und auf dem Mietvertrag Kontakte,
  Forderungen und Zahlungen mit Zuordnungen.
* Listen für freie Einheiten zum Stichtag, offene Forderungen nach Fälligkeit,
  offene Aufgaben und die letzte Bewertung je Vermögenswert bereitstellen.
  Stichtagsauswertungen dürfen spätere Bewertungen nicht berücksichtigen.
* Eine Administrationsrolle für Konfiguration und Benutzerverwaltung und eine
  Verwaltungsrolle für die benötigten Geschäftsdaten einrichten. Optional eine
  reine Leserolle ohne Schreib- und Löschrechte anlegen. Zugriff zunächst
  verweigern und nur benötigte Objekt-, Feld- und Dokumentrechte vergeben;
  den Zugriff mit getrennten Testbenutzern prüfen.
* Personen- und Vertragsdaten sind vertraulich: Zugriff beschränken, Transport
  verschlüsseln, Sicherungen schützen und Aufbewahrung/Löschung vor dem
  Produktivbetrieb nach den eigenen rechtlichen Anforderungen festlegen.
  Keine echten Daten oder Zugangsdaten in dieses Repository einchecken.

## Erweiterung um Depot und weitere Werte

Für ein Depot einen eigenen Vermögenswert der Art `Depot` und später ein
Businessobjekt `Depot` mit eindeutiger Referenz darauf ergänzen. Positionen,
Transaktionen, Kurse und Währungen gehören in depotbezogene Objekte, nicht in
Mietverträge oder Immobilieneinheiten. Andere Anlageklassen erhalten analog
eigene Detailobjekte. Bewertungen im Kern bleiben stichtagsbezogen und in
Euro; Fremdwährungen benötigen vor einer gemeinsamen Auswertung eine
nachvollziehbare Umrechnung mit Kurs und Kursdatum. Keine Depotposition
zusätzlich zum bereits als Ganzes bewerteten Depot summieren.

## Abnahme mit Testdaten

1. Einen Vermögenswert `Immobilie`, eine Immobilie und zwei Einheiten anlegen.
   Zweite Immobilie mit demselben Vermögenswert sowie doppelte Einheitennummer
   in derselben Immobilie müssen abgewiesen werden.
2. Zwei Kontakte und einen aktiven Vertrag vom 01.01. bis 31.12. für die erste
   Einheit anlegen; beide Kontakte als Mieter bzw. Vermieter zuordnen. Ein
   zweiter aktiver Vertrag mit überschneidendem Zeitraum muss scheitern.
   Am 31.12. ist die erste Einheit belegt, am 01.01. des Folgejahres frei.
   Nach dem Beenden muss die Auswertung für den 31.12. weiterhin belegt zeigen.
3. Forderungen über 80.000 und 20.000 Cent und eine Zahlung über 90.000 Cent
   zum selben Vertrag anlegen. 80.000 bzw. 10.000 Cent zuordnen: offen sind
   0 bzw. 10.000 Cent, nicht zugeordnet sind 0 Cent. Überzuordnung und Zuordnung
   zu einer Forderung eines anderen Vertrags müssen scheitern.
4. Zwei Bewertungen zu unterschiedlichen Stichtagen anlegen. Eine Auswertung
   zwischen diesen Stichtagen verwendet nur die frühere; vor der ersten zeigt
   sie „unbekannt“. Einen zweiten Vermögenswert ohne Bewertung anlegen und
   prüfen, dass er nicht stillschweigend als null behandelt wird.
5. Mit Verwaltungs- und Lesebenutzer zulässige und unzulässige Zugriffe
   einschließlich Dokumenten prüfen. Die Sicherung in einer Testumgebung
   wiederherstellen und die oben angelegten Daten und Rechte kontrollieren.
