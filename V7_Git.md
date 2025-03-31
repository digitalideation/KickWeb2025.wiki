# Git, Github
## Überblick 
<img src="images/git-github.jpg" width="400"/><br/>
Daniel Shiffmans Einführung zu Git, Github: https://www.youtube.com/watch?v=BCQHnlnPusY
### Git
* Git ist ein Open-Source-Tool zur Versionskontrolle, das 2005 von Entwicklern des Linux-Betriebssystems entwickelt wurde: https://git-scm.com/downloads
Es wird häufig zur Kontrolle des Quellcodes von Programmierern verwendet, die gemeinsam Software entwickeln. <br/>

* Zu den Entwicklungszielen von Git gehören Geschwindigkeit, Datenintegrität und Unterstützung für verteilte, nicht-lineare Arbeitsabläufe - Tausende von parallelen Zweigen, die auf verschiedenen Computern laufen.<br/>

* Wie die meisten anderen verteilten Versionskontrollsysteme und im Gegensatz zu den meisten Client-Server-Systemen verwaltet Git eine lokale Kopie des gesamten Projektarchivs, auch Repo genannt, mit Verlaufs- und Versionsverfolgungsfunktionen, unabhängig vom Netzwerkzugang oder einem zentralen Server. Ein Repository wird auf jedem Computer in einem Standardverzeichnis mit zusätzlichen, versteckten Dateien gespeichert, um Versionskontrollfunktionen bereitzustellen. Git bietet Funktionen zum Synchronisieren von Änderungen zwischen Repos, die einen gemeinsamen Verlauf haben; sie werden voneinander kopiert (geklont). Für die Zusammenarbeit unterstützt Git die Synchronisierung mit Repos auf entfernten Rechnern. Obwohl alle Repos (mit der gleichen Historie) Peers sind, verwenden Entwickler oft einen zentralen Server, um ein Repos zu hosten, das eine integrierte Kopie enthält. 

### GitHub
* GitHub ist eine Entwicklerplattform, auf der Entwickler ihren Code erstellen, speichern, verwalten und gemeinsam nutzen können. Sie verwendet die Software Git und bietet die verteilte Versionskontrolle von Git sowie Zugriffskontrolle, Bug-Tracking, Software-Feature-Requests, Aufgabenmanagement, kontinuierliche Integration und Wikis für jedes Projekt. GitHub ist seit 2018 eine Tochtergesellschaft von Microsoft. Es wird häufig zum Hosten von Open-Source-Softwareentwicklungsprojekten verwendet. https://github.com/ -- eine Alternative ist GitLab: https://about.gitlab.com/platform/ 

# Step by Step Tutorial 
Eigenes Repository erstellen, bestehendes Projekt verknüpfen und veröffentlichen
<a href="pdf/Git-Github.pdf" target="_blank">PDF Git Github Workflows Repo einrichten, initialisieren, veröffentlichen</a> 

* Terminal öffnen `git --version` eingeben. Antwort? Zum Beispiel `git version 2.24.3 (Apple Git-128)` ansonsten Git installieren https://git-scm.com/downloads. Allenfalls müsst ihr noch die Entwicklertools (für Apple) laden.
* Repository auf GitHub erstellen. Logge dich über den Browser ein in deinen Github Account. Erstelle auf Github ein neues Repository: `FS25-KICKWEB`. Setze es auf Public und
mache kein Häckchen bei Add a Readme file
* Lokales Projekt öffnen. 
Öffne deinen KiWeb Folder, in den du bis jetzt gearbeitet hast im VisualStudioCode. Achte darauf, dass in
diesem Folder bloss .html, .css, .js und sogenannte Assets, also
Bilder und Fonts sind – keine Entwürfe als InDesign Dateien, grosse Photoshop Files etc.
* Authentifizieren (einmalig). Weil du das erste Mal VisualStudioCode mit Git verknüpfst, musst du dich authentifizieren und ins Terminal deinen Github
Namen und dein Github E-Mail eingeben. Die Angaben unten in Anführungszeichen (John Doe, johndoe@example.com) mit deinen
Github Angaben (Username und E-Mail) ersetzen (Anführungszeichen behalten)!
Über das Menü Terminal kannst du im Visual Studio Code ein Terminalfenster öffnen.
Nach der Eingabe drückst du Enter. Du wirst nun auf ein Browserfenster geführt, auf dem du den
Zugriff von Visual Studio Code auf das Github Repo bestätigst. <br/>
`$ git config --global user.name "John Doe"` <br/>
`$ git config --global user.email "johndoe@example.com"`
* Projekt initiieren, verknüpfen und auf den GitHub Service laden
Die Angaben in spitzer Klammer mit deiner URL ersetzen (ohne spitze Klammer). Die URL zu deinem Repo findest du auf GitHub
unter dem grünen Button Code <br/>
`git init` <br/>
`git add .` <br/>
`git commit -m "first commit"` <br/>
`git branch -M main` <br/>
`git remote add origin <hier-deine-url-reinkopieren-ohne-spitze-klammer>` <br/>
`git push -u origin main` <br/>
Auf GitHub kannst du über Commits prüfen, ob der Push erfolgreich war
* Workflow bei Änderungen  <br/>
`commit` <br/>
`pull` <br/>
`push` <br/>
Mit `commit` spielst du deine Änderungen in deine lokale
Versionsverwaltung ein. -> Wenn du deine Files normal speicherst, dann sind sie zwar gespeichert, aber noch nicht in die Versionsverwaltung aufgenommen.
Mit `pull` holst du dir den aktuellen Stand vom Server.
So verhinderst du merge Konflikte mit Anpassungen von
anderen.
Mit `push` spielst du deine Änderungen auf den Server.

* <b>Schick mir die Adresse zu deinem GitHub Repo auf Slack</b>

* Repository auf GitHub Pages veröffentlichen. Über Github Pages kannst du dein Github Repo
verknüpfen und öffentlich sichtbar machen, wie die
Applikation ausschaut. Nach jedem push können die
Anpassungen präsentiert werden.
(Es gibt allerdings einen kleinen zeitlichen Delay, bis
Änderungen sichtbar sind). Auf Settings (Menü oben rechts) klicken und dann auf Pages (Menü links unten). Dort den Branch auswählen `main` und `save` klicken. Es dauert eine kleine Weile, bis das Repository veröffentlicht ist und die Live URL zuoberst erscheint. Diese URL kopieren. 
Erstelle bei dir lokal auf der obersten Ebene ein File `readme.md` und kopiere die URL dort hinein. 
Übe den Workflow von  <br/>
`commit` <br/>
`pull` <br/>
`push` <br/>

* Ein `index.html` erstellen <br/> 
Wenn du nun auf die URL im readme.md klickst, dann erscheint höchstwahrscheinlich eine Meldung `Page not found`. Diese hat mir dem Abarbeiten eines Requests auf dem Server zu tun. Wenn ich eine URL angebe, die nicht spezifisch auf ein `.html` File zeigt, dann versucht der Server ein File auszuliefern, das mit `index.html` betitelt ist. (Das ist eine Einstellung, die auf den Servern hinterlegt ist). Nun erstellst du noch ein solches File auf der obersten Ebene deines Projekts und verlinkst die beiden Sprints. Dann ist es nochmals Zeit, den Workflow zu übern :-) 
<br/>
`commit` <br/>
`pull` <br/>
`push` <br/> 
Voilà, dann kannst du die GitHub Pages Live URL nochmals testen und dein index.html wird angezeigt, über die Links kommst du zu den Sprints. 

