**Teilprüfung 1**

**Git und GitHub – Versionsverwaltung und Kollaboration**

**Prüfungskennung:** K4.0057\_4.0\_04.2.C.01

**Einleitung**

Im Rahmen dieser Teilprüfung wird die initiale Konfiguration eines Git-Repositories sowie die Einrichtung eines strukturierten Entwicklungsablaufs mit Git und GitHub durchgeführt.

Ziel ist es, die grundlegenden Funktionen der Versionsverwaltung anzuwenden. Dazu gehören die Erstellung eines lokalen Repositories, die Konfiguration einer .gitignore-Datei, die Einrichtung verschiedener Branches, das Zusammenführen von Entwicklungsständen sowie die Verbindung mit einem Remote-Repository auf GitHub.

Zusätzlich wird die Verwaltung von Anforderungen mithilfe von GitHub-Issues und Milestones erläutert.

Die nachfolgende Dokumentation beschreibt die einzelnen Arbeitsschritte in chronologischer Reihenfolge und erläutert die verwendeten Git-Befehle.

**a) Erstellung eines lokalen Git-Repositories**

**Schritt 1: Projektverzeichnis erstellen**

Zunächst wird ein neuer Projektordner auf dem lokalen Rechner angelegt.

Anschließend wird dieser Ordner in Visual Studio Code geöffnet.

Das Projektverzeichnis dient als Speicherort für sämtliche Dateien der Webanwendung.

**Schritt 2: Git-Repository initialisieren**

Nach dem Öffnen des Projektordners wird das Terminal in Visual Studio Code gestartet.

Mit folgendem Befehl wird ein neues lokales Git-Repository initialisiert:

```bash

git init
```

**Erklärung:**

Der Befehl `git init` erstellt ein neues Git-Repository im aktuellen Projektverzeichnis. Dabei wird ein versteckter Ordner mit der Bezeichnung `.git` angelegt.

In diesem Ordner speichert Git sämtliche Informationen zur Versionsverwaltung, beispielsweise Commits, Branches und die Änderungshistorie.

**Schritt 3: README.md erstellen**

Im Projektverzeichnis wird eine neue Datei mit dem Namen `README.md` angelegt.

Diese Datei dient der Beschreibung des Projekts und enthält grundlegende Informationen.

Beispiel für den Inhalt:

```markdown

\# Webanwendung

\## Projektbeschreibung

Dieses Projekt dient der Entwicklung

einer Webanwendung.

\## Funktionen

\- Login

\- Passwort zurücksetzen

\## Technologien

\- HTML

\- CSS

\- JavaScript

\- Git

\- GitHub
```
Die README-Datei ermöglicht es anderen Entwicklern, sich schnell einen Überblick über das Projekt zu verschaffen.

**Schritt 4: Dateien zur Versionsverwaltung hinzufügen**

Damit Git die erstellten Dateien in die Versionsverwaltung aufnehmen kann, werden diese zunächst zur sogenannten Staging Area hinzugefügt.

Dazu wird folgender Befehl verwendet:

```bash

git add .
```
**Erklärung:**

Der Befehl git add . fügt alle neuen und geänderten Dateien des aktuellen Projektverzeichnisses zur Staging Area hinzu.

Die Staging Area ist ein Zwischenbereich, in dem festgelegt wird, welche Änderungen beim nächsten Commit gespeichert werden sollen.

**Schritt 5: Ersten Commit erstellen**

Nach dem Hinzufügen der Dateien wird der erste Commit durchgeführt.

Dazu wird folgender Befehl verwendet:

```bash

git commit -m "Initial commit: Projektstruktur und README erstellt"
```
**Erklärung:**

Mit git commit werden die vorgemerkten Änderungen dauerhaft in der lokalen Versionshistorie gespeichert.

Die Option -m ermöglicht es, direkt eine aussagekräftige Commit-Nachricht anzugeben.

Die Commit-Nachricht beschreibt, welche Änderungen durchgeführt wurden.

**Ergebnis**

Das lokale Git-Repository wurde erstellt und initial eingerichtet. Die README-Datei dokumentiert die grundlegenden Informationen zum Projekt.

Der erste Commit bildet den Ausgangspunkt für die weitere Entwicklung und Versionsverwaltung.


**b) Erstellung und Konfiguration der .gitignore-Datei**

**Schritt 1: .gitignore-Datei erstellen**

Im Hauptverzeichnis des Projekts wird eine neue Datei mit dem Namen `.gitignore` angelegt.

Die Datei enthält Regeln, anhand derer Git erkennt, welche Dateien und Verzeichnisse nicht berücksichtigt werden sollen.


**Schritt 2: Regeln definieren**

In die `.gitignore`-Datei werden beispielsweise folgende Einträge aufgenommen:

```gitignore
# Temporäre Dateien
*.tmp
*.temp
*.bak

# Log-Dateien
*.log

# Abhängigkeiten
node_modules/

# Entwicklungsumgebungen
.vscode/
.idea/

# Betriebssystemdateien
.DS_Store
Thumbs.db

# Build-Verzeichnisse
dist/
build/
```
**Schritt 3: Bedeutung der Einträge**

Die einzelnen Regeln haben folgende Bedeutung:

| Eintrag          | Funktion                                           |
|------------------|----------------------------------------------------|
| `*.tmp`          | Ignoriert temporäre Dateien.                       |
| `*.temp`         | Ignoriert Dateien mit der Endung .temp.            |
| `*.bak`          | Ignoriert Sicherungskopien.                        |
| `*.log`          | Ignoriert Log-Dateien.                             |
| `node_modules/`  | Ignoriert installierte Paketabhängigkeiten.        |
| `.vscode/`       | Ignoriert lokale Einstellungen von Visual Studio Code. |
| `.idea/`         | Ignoriert Einstellungen von JetBrains-Entwicklungsumgebungen. |
| `.DS_Store`      | Ignoriert automatisch generierte macOS-Dateien.    |
| `Thumbs.db`      | Ignoriert Windows-Miniaturansichten.               |
| `dist/`, `build/`| Ignoriert generierte Build-Verzeichnisse.          |

**Schritt 4: Änderungen zur Versionsverwaltung hinzufügen**

Nachdem die Datei erstellt und gespeichert wurde, wird sie zur Staging Area hinzugefügt.

```bash

git add .gitignore
```

Anschließend werden die Änderungen mit einem Commit gespeichert:

```bash

git commit -m "Add gitignore configuration"
```

**Schritt 5: Funktion überprüfen**

Die Konfiguration kann mit folgendem Befehl überprüft werden:

```bash

git status
```

Zusätzlich kann geprüft werden, ob eine bestimmte Datei durch eine Regel ausgeschlossen wird:

```bash

git check-ignore -v datei.log
```

Git zeigt dabei an, welche Regel für das Ignorieren der Datei verantwortlich ist.

**Hinweis:** Bereits von Git versionierte Dateien werden durch nachträgliche Einträge in `.gitignore` nicht automatisch aus der Versionsverwaltung entfernt.

**Ergebnis**

Die `.gitignore`-Datei wurde erstellt und mit entsprechenden Regeln konfiguriert. Dadurch werden unnötige temporäre Dateien, Log-Dateien, Entwicklungsdateien und Abhängigkeiten von der Versionsverwaltung ausgeschlossen.

![](file:///C:/Users/Karim/AppData/Local/Temp/msohtmlclip1/01/clip_image002.gif)

**c) Einrichtung der Branches develop und feature-login**

**Schritt 1: Vorhandene Branches überprüfen**

Zunächst werden die bereits vorhandenen Branches angezeigt.

Dazu wird folgender Befehl verwendet:

```bash

git branch
```

Git zeigt alle lokalen Branches an. Der aktuell ausgewählte Branch wird mit einem Sternchen gekennzeichnet.

**Schritt 2: develop-Branch erstellen**

Falls der Branch noch nicht vorhanden ist, wird er mit folgendem Befehl erstellt:

```bash

git branch develop
```

Alternativ kann der Branch direkt erstellt und ausgewählt werden:

```bash

git switch -c develop
```

**Schritt 3: feature-login-Branch erstellen**

Für die Entwicklung der Login-Funktionalität wird ein weiterer Branch erstellt.

Dazu wird zunächst sichergestellt, dass sich das Repository auf dem Branch develop befindet.

Anschließend wird folgender Befehl ausgeführt:

```bash

git switch -c feature-login
```

Damit wird der neue Branch erstellt und gleichzeitig aktiviert.

**Schritt 4: Zwischen Branches wechseln**

Um zwischen den beiden Branches zu wechseln, wird der Befehl `git switch` verwendet.

Wechsel zum Entwicklungsbranch:

```bash

git switch develop
```

Wechsel zum Feature-Branch:

```bash

git switch feature-login
```

**Schritt 5: Branches überprüfen**

Die vorhandenen Branches können jederzeit mit folgendem Befehl angezeigt werden:

```bash

git branch
```

Die Branch-Struktur des Projekts umfasst damit den Entwicklungsbranch develop und den Feature-Branch feature-login.

**Ergebnis**

Die beiden benötigten Branches wurden eingerichtet.

Die Login-Funktionalität kann nun unabhängig vom zentralen Entwicklungszweig entwickelt werden. Nach Abschluss der Entwicklung werden die Änderungen in den Branch develop integriert.

![](file:///C:/Users/Karim/AppData/Local/Temp/msohtmlclip1/01/clip_image004.gif)

**d) Zusammenführen des feature-login-Branches in develop**

**Schritt 1: Entwicklung auf feature-login abschließen**

Zunächst werden die erforderlichen Änderungen im Feature-Branch durchgeführt.

In diesem Projekt wurden die folgenden HTML-Dateien erstellt beziehungsweise bearbeitet:

- login.html
- passwort-zuruecksetzen.html

Nach Abschluss der Änderungen werden diese Dateien zur Staging Area hinzugefügt:

```bash

git add .
```
Anschließend werden die Änderungen mit einem Commit gespeichert:

```bash

git commit -m "Login-Seite und Passwort-Zuruecksetzen-Seite erstellt"
```
**Schritt 2: Änderungen überprüfen**

Vor dem Merge wird kontrolliert, ob alle Änderungen gespeichert wurden.

Dazu wird folgender Befehl verwendet:

```bash

git status
```
Ein sauberes Arbeitsverzeichnis wird durch folgende Meldung angezeigt:

```text

nothing to commit, working tree clean
```
**Schritt 3: Zum develop-Branch wechseln**

Bevor der Merge durchgeführt werden kann, muss der Zielbranch ausgewählt werden.

Dazu wird folgender Befehl ausgeführt:

```bash

git switch develop
```
Damit befindet sich das Repository auf dem Branch, in den die Änderungen integriert werden sollen.

**Schritt 4: Merge durchführen**

Nun werden die Änderungen aus dem Feature-Branch in den Entwicklungsbranch übernommen.

Dazu wird folgender Befehl verwendet:

```bash

git merge feature-login
```
Git vergleicht die beiden Branches und integriert die Änderungen.

Wenn keine Konflikte auftreten, wird der Merge automatisch abgeschlossen.

**Schritt 5: Merge-Ergebnis überprüfen**

Nach dem Merge wird die Commit-Historie kontrolliert:

```bash

git log --oneline --graph --all
```
Mit diesem Befehl können die einzelnen Commits und die Verzweigungen der Entwicklungszweige nachvollzogen werden.

Zusätzlich wird der aktuelle Status überprüft:

```bash

git status
```
**Schritt 6: Umgang mit Merge-Konflikten**

Ein Merge-Konflikt entsteht, wenn Git Änderungen nicht automatisch zusammenführen kann.

Dies kann beispielsweise passieren, wenn dieselbe Stelle einer Datei in unterschiedlichen Branches verändert wurde.

In einem solchen Fall wird die betroffene Datei in einem Editor geöffnet.

Git kennzeichnet die unterschiedlichen Versionen durch Konfliktmarkierungen:

```text

<<<<<<< HEAD

Änderung im aktuellen Branch

\=======

Änderung im anderen Branch

\>>>>>>> feature-login
```
Die Konfliktmarkierungen werden entfernt und die gewünschte Version wird manuell festgelegt.

Anschließend wird die Datei gespeichert und zur Staging Area hinzugefügt:

```bash

git add dateiname.html
```
Nachdem alle Konflikte behoben wurden, kann der Merge abgeschlossen werden.

Falls ein Merge noch nicht abgeschlossen ist, kann dieser mit folgendem Befehl beendet werden:

```bash

git merge --continue
```
Alternativ kann ein laufender Merge abgebrochen werden:

```bash

git merge --abort
```
**Ergebnis**

Die Login-Funktionalität wird vom Feature-Branch in den Entwicklungsbranch integriert.

Dadurch stehen die fertiggestellten Änderungen anschließend im Branch develop zur Verfügung.

![](file:///C:/Users/Karim/AppData/Local/Temp/msohtmlclip1/01/clip_image005.gif)

**e) Erstellung und Verknüpfung eines GitHub-Remote-Repositories**

**Schritt 1: GitHub öffnen**

Zunächst wird die Internetseite von GitHub aufgerufen:

https://github.com

Nach der Anmeldung wird über die Schaltfläche „New repository“ ein neues Repository erstellt.

**Schritt 2: Repository konfigurieren**

Bei der Erstellung werden folgende Angaben vorgenommen:

- Repository-Name: Webanwendung
- Beschreibung: Entwicklung einer Webanwendung
- Sichtbarkeit: entsprechend den Vorgaben des Projekts

Da bereits ein lokales Repository mit Commits existiert, sollte bei der Erstellung auf zusätzliche Initialisierungsdateien wie README oder .gitignore verzichtet werden.

Dadurch wird vermieden, dass unterschiedliche Ausgangshistorien entstehen.

Anschließend wird das Remote-Repository erstellt.

**Schritt 3: Remote-Verbindung herstellen**

Nach der Erstellung zeigt GitHub die URL des neuen Repositories an.

Diese URL wird verwendet, um das lokale Repository mit GitHub zu verbinden.

Der Befehl lautet:

```bash

git remote add origin https://github.com/BENUTZERNAME/Webanwendung.git 
```
[SYa2955/Webanwendung: Dies ist ein neues Webanwendungsprojekt. Ziel Entwicklung einer webbasierten Anwendung mit einer Login-Funktionalität.](https://github.com/SYa2955/Webanwendung)

Der Platzhalter BENUTZERNAME wird durch den tatsächlichen GitHub-Benutzernamen ersetzt.

**Erklärung:**

- git remote add fügt eine neue Remote-Verbindung hinzu.
- origin ist der übliche Name für das entfernte Repository.
- Die URL verweist auf das Repository auf GitHub.

**Schritt 4: Remote-Verbindung überprüfen**

Die Verbindung kann mit folgendem Befehl kontrolliert werden:

```bash

git remote -v
```
Git zeigt die hinterlegte Adresse für das Abrufen und Übertragen von Änderungen an.

**Schritt 5: develop-Branch zu GitHub übertragen**

Nach erfolgreichem Merge wird der Entwicklungsbranch auf GitHub übertragen.

Dazu wird folgender Befehl verwendet:

```bash

git push -u origin develop
```
**Erklärung:**

- git push überträgt lokale Commits zum Remote-Repository.
- origin bezeichnet das verbundene GitHub-Repository.
- develop gibt den zu übertragenden Branch an.
- \-u richtet die Upstream-Verbindung ein.

Dadurch kann Git bei zukünftigen Übertragungen den entsprechenden Remote-Branch automatisch zuordnen.

**Schritt 6: Übertragung überprüfen**

Nach dem Push wird GitHub im Browser geöffnet.

Dort wird kontrolliert, ob der Branch develop vorhanden ist und die aktuellen Dateien enthält.

Zusätzlich kann die lokale Verbindung überprüft werden:

```bash

git status
```
**Ergebnis**

Das lokale Repository ist mit einem Remote-Repository auf GitHub verbunden.

Der Entwicklungsbranch develop wird auf GitHub bereitgestellt und kann dort eingesehen werden.


**f) Erstellung eines GitHub-Issues und Zuordnung zu einem Milestone**

**Schritt 1: GitHub-Repository öffnen**

Zunächst wird das entsprechende Repository auf GitHub geöffnet.

Anschließend wird der Menüpunkt „Issues“ ausgewählt.

Über die Schaltfläche „New issue“ kann ein neues Issue erstellt werden.

**Schritt 2: Issue erstellen**

Für das Projekt wird beispielsweise folgende neue Anforderung dokumentiert:

**Titel:**

Passwort-Zurücksetzen-Funktion implementieren

**Beschreibung:**

```text

Ziel:

Benutzern soll ermöglicht werden, ihr Passwort

zurückzusetzen, wenn sie ihre Zugangsdaten

vergessen haben.

Anforderungen:

\- Eingabe einer registrierten E-Mail-Adresse

\- Überprüfung der E-Mail-Adresse

\- Bereitstellung eines Passwort-Zurücksetzen-Links

\- Vergabe eines neuen Passworts

Ergebnis:

Die Passwort-Zurücksetzen-Funktion soll

in die bestehende Anmeldeseite integriert werden.
```
Nach Eingabe der Informationen wird das Issue über die Schaltfläche „Submit new issue“ erstellt.

**Schritt 3: Milestone erstellen**

Damit das Issue einem Entwicklungsziel zugeordnet werden kann, wird ein Milestone angelegt.

Dazu wird im GitHub-Repository der Bereich „Issues“ geöffnet.

Anschließend wird der Bereich „Milestones“ ausgewählt.

Über „New milestone“ wird ein neuer Milestone erstellt.

Beispiel:

- Titel: Login-Funktionalität abschließen
- Beschreibung: Umsetzung und Fertigstellung der Login-Funktion einschließlich Passwort-Zurücksetzen.
- Fälligkeitsdatum: entsprechend dem Projektzeitplan.

Nach Eingabe der Informationen wird der Milestone gespeichert.

**Schritt 4: Issue einem Milestone zuordnen**

Das zuvor erstellte Issue wird geöffnet.

Auf der rechten Seite befindet sich der Bereich „Milestone“.

Dort wird der zuvor erstellte Milestone ausgewählt.

Damit ist das Issue dem entsprechenden Entwicklungsziel zugeordnet.

**Schritt 5: Zuordnung überprüfen**

Nach der Zuordnung wird kontrolliert, ob der richtige Milestone im Issue angezeigt wird.

Zusätzlich kann der Milestone geöffnet werden, um zu überprüfen, ob das Issue dort aufgeführt ist.

**Ergebnis**

Das Issue dokumentiert die neue Anforderung zur Passwort-Zurücksetzen-Funktion.

Durch die Zuordnung zu einem Milestone wird die Anforderung einem übergeordneten Entwicklungsziel zugewiesen.

Dadurch können Aufgaben strukturiert geplant und ihr Bearbeitungsfortschritt nachvollzogen werden.


**Abschließende Zusammenfassung**

Im Rahmen dieser Teilprüfung wurden die grundlegenden Funktionen der Versionsverwaltung mit Git und GitHub behandelt.

Die Aufgaben umfassen die Einrichtung eines lokalen Git-Repositories, die Erstellung einer README-Datei und einer .gitignore-Datei sowie die Einrichtung der Branches develop und feature-login.

Darüber hinaus wurde der Ablauf eines Merges erläutert, bei dem die Änderungen eines Feature-Branches in den Entwicklungsbranch übernommen werden.

Die Verbindung mit einem Remote-Repository auf GitHub ermöglicht die zentrale Speicherung der Projektdateien. Mithilfe von Issues und Milestones können zusätzliche Anforderungen dokumentiert und strukturiert verwaltet werden.

Durch die Anwendung dieser Funktionen wird eine nachvollziehbare und strukturierte Zusammenarbeit innerhalb eines Softwareentwicklungsprojekts ermöglicht.