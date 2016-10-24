# Was ist KaVau ?
KaVau ist eine App zum Verwalten von Direktkrediten, programmiert für Mitglieder des Mietshäuser Syndikats.
KaVau ist KEINE Buchhaltungssoftware.

# Was kann Kavau ?
* zwischen verschiedenen juristischen Teile des Projekts (Hausbesitz-GmbH, Hausverrein) unterscheiden
* für jeden ProjektTeil verschiedene Konten verwalten, wenn aus welchem Grund auch immer auf verschiedene Konten eingeworben wird
* Kreditgeber_innen verwalten
* Kreditverträge anlegen und editieren (Änderungen des Zinssatz während der Laufzeit eines Kredites sind NICHT möglich.)
* fällige Zinsen berechnen (nach der [Effektivzinsmethode](http://zinsmethoden.de/))
* Ein- und Auszahlungen verwalten
* Die Bagatellgrenzen des Kleinanlegerschutzgeseztes beachten.
* Jahresabschlußbriefe erstellen als pdfs
* Zahlungseinganngsbestätigungen erstellen als pdfs
* Briefe für Rückzahlungen erstellen als pdfs
* Kündigungsschreiben erstellen als pdfs
* Layout der pdfs samt Logo und ist weitgehen konfigurierbar
* Nutzer_innen mit verschiedenen Rollen verwalten:
  * Administrator_innen haben Zugriff auf alles inklusive der User-Verwaltung und der Konfiguration
  * Buchhalter_innen haben Zugriff auf alle Daten - nicht auf die User-Verwaltung und die Konfiguration
  * nichtprivelligierte Nutzer_innen können nichts editieren oder anlegen. Sie sehen auch keinerlei Personenbezogene Daten (Namen und Adressen der KreditgeberInnen)


# Wie wird KaVau installiert ?
Kavau ist auf Ruby on Rails (RoR) programmiert, im Hintergrund arbeitet eine Postgresql Datenbank. Prinzipiell kann KaVau lokal oder auf einem öffentlich erreichbaren Server betrieben werden.

## Installation auf einem lokalen Rechner
Im Grunde muß mensch nur Ruby on Rails + Postgresql auf seinem Rechner einrichten - dafür gibt es verschiedene Tutorials im Netz - und den Code via git auscheken, und schon gehts los. Hier wäre eine beschreibung der Installation unter Linux / Windows / OsX toll.

## Installation auf einem öffentlich erreichbaren Server
Die Installation auf einem Server ist mit Capistrano automatisiert - das heißt nicht dass das erste Installieren lustig und problemlos sein muß, sondern im Ernst hauptsächlich, dass das Einspielen von Updates simpel ist. Die [Installation mit Capistrano ist hier beschrieben](Deployment)
