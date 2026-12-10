StreamDex 6.0.0
StreamDex ist ein umfangreiches Twitch-Streaming- und Community-Tool von FreeSchok. Es bündelt Giveaway-Verwaltung, Twitch-Chatbot, Chat-Games, ein eigenes Punkte-System, OBS-Browser-Overlays, Automationen, Discord-Anbindungen sowie Moderations- und Zuschauer-Panels in einer zentralen Desktop-Anwendung.

Die Hauptanwendung liegt in StreamDex.exe. In dieser Version sind große Teile des Web-UIs, zahlreiche HTML-/CSS-/JavaScript-Oberflächen und mehrere Erweiterungsmodule direkt in der Python-Datei eingebettet.

Inhaltsverzeichnis
- Funktionsüberblick
- Aufbau des Web-UIs
- Giveaway Tool
- Chat-Games und Community
- Currency und Zuschauer-Panel
- Commands und Automationen
- OBS und Overlay-System
- Twitch-Funktionen
- Discord
- StreamDex-System und Erweiterungen
- Daten, Backups und Updates
- Installation aus dem Quellcode
- Ersteinrichtung
- Ports und lokale Dienste
- Datenschutz und Sicherheit
- Projektstruktur
- Hinweise und Voraussetzungen
- Support und Community
- Lizenz
Funktionsüberblick
StreamDex ist auf die tägliche Arbeit rund um einen Twitch-Kanal ausgelegt. Die Anwendung verbindet unter anderem:
- Twitch-Anmeldung per OAuth und einen integrierten Chatbot.
- Giveaways mit Teilnehmerverwaltung, Ziehungen, Gewinnerbestätigung und geplanten Aktionen.
- Chat-Games und Zuschauer-Interaktionen.
- Ein eigenes Punkte- und Belohnungssystem.
- OBS-Browser-Quellen, Overlays, Szenen- und Design-Editoren.
- Twitch-Alerts, Kanalpunkte-Ereignisse und Stream-Statistiken.
- Discord-Webhook, Live-Ankündigungen und private Support-Tickets.
- Moderations- und Zuschauer-Web-Panels.
- Automationen, Backups, Import- und Exportfunktionen.
StreamDex kann viele Funktionen lokal auf dem Streaming-PC ausführen. Für Twitch-, OBS-, Discord- und optionale Online-Funktionen müssen die jeweiligen Konten, Berechtigungen und Verbindungen eingerichtet sein.
Aufbau des Web-UIs
Das moderne StreamDex-Web-UI ist in neun Hauptbereiche gegliedert. In der vorliegenden app.py sind 70 Menüseiten mit passenden Seiten-Renderern hinterlegt. Erweiterungsmodule können zusätzliche Menüpunkte registrieren.
Hauptbereich	Enthaltene Seiten und Werkzeuge
Stream	Live-Statistiken, Mod-Panel, OBS Tools, Twitch Chat, Stream-Presets, Feedback und Support
Giveaway Tool	Dashboard, Planer, Setup, Statistik-Dashboard, Gewinnerverwaltung, Prize Podium, Chat-Vorlagen, Design, Banner-Design, Gewinnerkarten-Design, Sounds und Logs
Chat Games	Chat-Games, Kanalpunkte, Stempeluhr, Stempeluhr-Design, Hi-Lo, Zahlenraten, DBD-Wunschliste, Raffle, Slot Machine, Mega Slot, Angeln, Farm, Steal, Heist, Sim Racing und Lurk-Tool
Currency	Punkte-Einstellungen, Eventpunkte und Zuschauer-Store
Commands	Befehlsübersicht, Clip, Shoutout, Songrequest, eigene Commands, zeitgesteuerte Commands, Automationen, Chatbot und Discord
Overlay Editor	Alerts, Szenen-Editor, eigene Overlays, Goal-Bars und Themen-Chat
Import	Punkte-Import, Backup-Import und Command-Import
StreamDex	Modulverwaltung, Fehlerdiagnose, Token-Status und Simulation
Twitch	Twitch-Statistiken, temporäre VIPs, Stream-Credits, Credits-Design, Subathon, 24-Stunden-Stream, Raid-Greeter, Watchtime, Counter, Ad-Benachrichtigung und Streamdeck-Steuerung


Das Interface unterstützt Deutsch und Englisch. Ein Einrichtungs-Assistent und ein geführter Rundgang helfen beim Kennenlernen der Bereiche. Zusätzlich sind im untersuchten Quellstand 15 Erweiterungsmodule direkt in app.py eingebettet; weitere kompatible Plugins können über den Ordner plugins/ ergänzt werden.
Giveaway Tool
Das Giveaway-System ist ein zentraler Bestandteil von StreamDex. Es bietet unter anderem:
- Start und Verwaltung von Giveaways über konfigurierbare Twitch-Chat-Befehle.
- Teilnehmerregistrierung und Teilnahmebedingungen, zum Beispiel Follower-Regeln.
- Geplante Giveaways sowie mehrere voneinander unabhängige parallele Giveaways.
- Verwaltung von Preisen, Sponsoren, Teilnehmern und Gewinnern.
- Mehrfachziehungen und eine separate Gewinnerverwaltung.
- Reaktionszeit für Gewinner, Timeout-Behandlung und konfigurierbare weitere Ziehungen.
- Optionale Code-Zustellung an bestätigte Gewinner per Twitch-Whisper.
- Chat-Vorlagen für Start, Teilnahme, Gewinner, Timeout und weitere Ereignisse.
- Statistiken und Export von Teilnehmern beziehungsweise Giveaway-Verläufen.
- Eine animierte Winner Stage mit Glücksrad-/Slot-Animation, Gewinnerkarte, Sounds und Effekten.
- Ein Prize Podium für die Darstellung von Gewinnern und Platzierungen.
Die Overlay- und Design-Einstellungen können angepasst und mit Testansichten überprüft werden. Die konkreten Chat-Befehle, Texte und Teilnahmebedingungen werden in StreamDex konfiguriert.
Chat-Games und Community
StreamDex enthält zahlreiche Zuschauer-Spiele und Interaktionen. Welche Spiele aktiv sind, wird in den Einstellungen gesteuert.
Integrierte Chat-Games
- Angeln: Fische, Angelruten, Gewässer, Köder, Verbesserungen, Aufträge, Aquarium und Ereignisse.
- Farm: Pflanzen anbauen, ernten, verkaufen und Werkzeuge beziehungsweise Erweiterungen verwalten.
- Mining / Mine 2.0: Ressourcen sammeln, Minenbereiche und weitere Mining-Mechaniken.
- 2D-Viewer-Arena: Zuschauer-Avatare, Duelle und weitere Community-Interaktionen.
- Hi-Lo und Zahlenraten: Chat-basierte Rate- und Kartenspiele.
- Slot Machine und Mega Slot: Konfigurierbare Slot-Spiele mit eigenen Symbolen und Overlays.
- Raffle / Punkte-Verlosung: Zuschauer können an einer Punkte-Verlosung teilnehmen.
- Steal und Heist: Chat-Aktionen und unterschiedliche Raub-/Heist-Spielmodi.
- Sim-Racing-Giveaway: Teilnehmer treten in einem Rennen gegeneinander an.
- DBD-Wunschliste: Dead-by-Daylight-Wunschliste mit Perk-Auswahl und Overlay.
- Check-in und Stempeluhr: Zuschauer-Check-in und ID-Karten-/Stempelanimation.
- Lurk-Tool: Lurk-Befehle und Lurker-Verwaltung.
Weitere eingebettete Erweiterungen
Zusätzlich zu den Hauptseiten enthält app.py ein Plugin-System. Die folgenden Erweiterungen sind im aktuellen Quellstand direkt eingebettet:
Erweiterung	Zweck
Hue Studio	Hue-Lichtshows und Trigger für Lichtaktionen
Minen	Mining-Befehle und Minen-2.0-Mechaniken
2D-Viewer-Arena	Avatare und Community-Interaktionen
TTS	Text-to-Speech-Funktionen
Wunschlisten-Baukasten	Eigene Wunschlisten mit Chat-Befehlen und Overlay
Turnier & Bracket	Turniere mit Teilnehmern, Teams und Preispool
Spielen mit Zuschauern	Warteschlange und Auswahl für Zuschauer-Spiele
Social Media Rotator	Rotierende Social-Media-Links als Overlay
Digital Sub Printer UI	Gestaltung und Steuerung des digitalen Sub-Druckers
Snowball Royale	Winterliches Battle-Royale-Chatgame mit OBS-Overlay
Ultimate Level Card	XP-/Level-Karten und Event-Replay
Bingo	Twitch-Bingo mit Zahlen und OBS-Overlay
Duck Race	Entenrennen mit Hindernissen und Gewinnerdarstellung
Kill Challenge	Anpassbarer Kill-Fortschritt mit Ereignis- und Overlay-Unterstützung
Weihnachts-Giveaway	Weihnachts-Giveaway mit Paket-/Code-Verwaltung und Gewinner-Synchronisation


Die Erweiterungsseiten werden vom Plugin-System im Menü registriert. Zusätzlich können eigene Plugins aus dem Ordner plugins/ geladen werden.
Currency und Zuschauer-Panel
StreamDex bringt ein eigenes Punkte- und Belohnungssystem mit. Je nach Konfiguration können Zuschauer Punkte erhalten, ausgeben oder untereinander weitergeben.

Enthaltene Möglichkeiten sind unter anderem:
- Passive Punkte für Zuschauer während eines Streams.
- Punkte für Follows, Subs und Bits.
- Punkte verschenken und Eventpunkte verwalten.
- Punkte-Ausgaben und Belohnungen über einen Store.
- Lotterie, Rubbellose und Duelle im Zuschauer-Panel.
- Quests, Erfolge, Fortschritt und Sammelmechaniken.
- Sparkonto und weitere Economy-Funktionen.
- Avatar-System mit Teilen, Gegenständen und Codes.
- Community-/Freundesfunktionen sowie Farm- und Mining-Elemente im Panel.
Mod-Panel
Das Mod-Panel ist eine separate Weboberfläche für das Moderationsteam. Der Quellcode enthält unter anderem Funktionen für:
- Chat- und Moderationsaktionen.
- Reports und Meldungswarteschlangen.
- Auto-Moderation und Wort-/Regelverwaltung.
- Notizen, Gründe, Vorlagen und Audit-Log.
- Timer, Schichten und Mod-Chat.
- Giveaway-Verwaltung und Gewinneraktionen.
- Statistiken und Stream-Steuerung.
Zuschauer-Panel
Das optionale Zuschauer-Panel stellt ausgewählte Community- und Spielefunktionen als Weboberfläche bereit. Dazu gehören je nach Aktivierung beispielsweise Angeln, Farm, Mine, Duelle, Store, Lotterie, Fortschritt, Sparkonto und Avatar-Funktionen.

Mod-Panel und Zuschauer-Panel werden in StreamDex konfiguriert. Für externen Zugriff kann – abhängig von der Einrichtung – ein Cloudflare-Tunnel, DuckDNS oder ein eigener Reverse-Proxy verwendet werden.
Commands und Automationen
StreamDex bietet eine Befehlsübersicht sowie verschiedene Möglichkeiten, Twitch-Chat-Antworten zu automatisieren:
- Eigene Chat-Commands mit individuellen Antworttexten.
- Zeitgesteuerte Commands.
- Clip-Befehl und Shoutout-Befehl, optional mit automatischen Shoutouts.
- Lurk- und Watchtime-Befehle.
- Eigene Chat-Nachrichten und wiederverwendbare Vorlagen.
- Automationsregeln nach Ereignis, Bedingung und Aktion.
- Aktionen für OBS-Szenen, Quellen, Text, Filter, Lautstärke und Stummschaltung.
- Sound-Aktionen und externe HTTP-Aufrufe/Webhooks.
Automationen und Commands können über die Oberfläche angepasst und getestet werden. Ob ein Befehl ausgeführt wird, hängt zusätzlich von seinen jeweiligen Funktionsschaltern und Voraussetzungen ab.
OBS und Overlay-System
StreamDex stellt einen lokalen HTTP-Server bereit, über den OBS-Browser-Quellen und die integrierten Overlays ausgeliefert werden.
Overlay-Auswahl
Im Quellcode sind unter anderem folgende Overlay-Typen hinterlegt:
- Giveaway-Banner, Winner Stage und Mehrfach-Gewinnerliste.
- Check-in-ID-Karte und Stempeluhr.
- Slot Machine, Mega Slot und Safe-Knacker.
- Angeln, Mining-/Gathering-Ansichten, Kraken-Event und Viewer-Arena.
- Sim-Racing-Overlay und Bestenliste.
- Twitch-Alerts und Raid-Greeter.
- Themen-Chat mit mehreren Chats und anpassbaren Designs.
- Shoutout-Overlay und Songrequest-Player.
- Goal-Bars und allgemeine Bestenlisten.
- Subathon- und 24-Stunden-Stream-Timer samt Zielanzeigen.
- Stream-Credits am Stream-Ende.
- Ad-Benachrichtigung mit Countdown.
Die OBS-Tools-Seite bietet eine Übersicht der Browser-Quellen. Viele Overlays sind für eine Streamfläche von 1920 × 1080 vorgesehen beziehungsweise empfehlen diese Größe.
Editor und OBS-Steuerung
- Alert-Editor mit Ereignistypen wie Follow, Sub, Prime, Gift-Subs, Raid, Bits und Hype Train.
- Szenen-Editor für beispielsweise Starting Soon, Pause/Break und Ending.
- Eigene Overlays mit Text, Countdown, Giveaway-Hinweisen und eingebetteten Inhalten.
- Import eigener HTML-Overlays.
- Goal-Bar-Editor mit frei positionierbaren Elementen.
- Themen-Chat-Editor mit Presets und mehreren Chat-Layouts.
- Sound-Slots für Ziehung, Countdown, Glücksrad, Timeout und Gewinner.
- OBS-WebSocket-Anbindung für Szenen- und Quellensteuerung sowie Automationsaktionen.
Die OBS-WebSocket-Verbindung muss in OBS aktiviert und in StreamDex mit den passenden Verbindungsdaten eingerichtet werden.
Twitch-Funktionen
Die Twitch-Anmeldung erfolgt über OAuth im Standardbrowser. Nach erfolgreicher Anmeldung zeigt StreamDex eine gebrandete Bestätigungsseite und kehrt anschließend zur Anwendung zurück.

Je nach eingerichteten Berechtigungen enthält StreamDex unter anderem:
- Twitch-Chatbot und Chat-Verarbeitung.
- Live-Status und Live-Statistiken.
- Twitch-Event-Ereignisse und Live-Alerts.
- Kanalpunkte-Einlösungen und zugehörige Medien-/Stempeluhr-Aktionen.
- Temporäre VIP-Vergabe mit automatischem Ablauf.
- Watchtime und Watchtime-Ziele.
- Stream-Credits und Credits-Design.
- Subathon- und 24-Stunden-Stream-Funktionen.
- Raid-Greeter.
- Ad-Benachrichtigungen vor und während Werbepausen.
- Eigene Counter.
- Songrequest mit YouTube- und Spotify-Links; Textsuche bei YouTube benötigt einen YouTube-API-Key.
Beim ersten Login fordert StreamDex die im OAuth-Flow hinterlegten Twitch-Berechtigungen an. Funktionen, für die keine Berechtigung erteilt wurde, können entsprechend nicht mit Twitch kommunizieren.
Discord
StreamDex enthält mehrere Discord-Anbindungen:
Discord-Webhook
Über einen Discord-Webhook können ausgewählte Meldungen – zum Beispiel Clip- oder Ereignisbenachrichtigungen – an einen Discord-Kanal gesendet werden.
Discord-Live-Ankündigung
StreamDex kann beim Livegehen eine konfigurierbare Stream-Ankündigung an Discord senden. Die Nachricht wird über die Discord-Einstellungen eingerichtet.
Privates Support-Ticketsystem
Das integrierte Discord-Ticket-System verwendet einen eigenen Bot und den Slash-Befehl /ticket:
1. Ein Nutzer führt /ticket aus und gibt seine Nachricht ein.
2. StreamDex erstellt einen eigenen privaten Textkanal für diese Anfrage.
3. Im Kanal werden der Name des Absenders und die eingereichte Nachricht veröffentlicht.
4. Zugriff erhalten der Ticket-Ersteller, die eingetragenen Support-Rollen und der Bot.
5. Wenn keine Kategorie-ID eingetragen ist, kann der Bot die Kategorie – standardmäßig StreamDex Tickets – automatisch erstellen.
Für das Ticketsystem werden ein Discord-Bot-Token, eine Server-ID und mindestens eine Support-Rollen-ID benötigt. Der Bot muss auf den Server eingeladen werden und die zum Erstellen und Verwalten der Ticket-Kanäle nötigen Rechte besitzen. Der Token wird in den lokalen StreamDex-Einstellungen gespeichert und darf nicht veröffentlicht werden.
StreamDex-System und Erweiterungen
Der Bereich StreamDex stellt interne Diagnose- und Verwaltungsfunktionen bereit:
- Modulübersicht zum Aktivieren und Prüfen verschiedener Funktionsbereiche.
- Fehlerdiagnose und technische Informationen.
- Token-Status und Hintergrundüberwachung.
- Simulationsbereich für unterstützte Ereignisabläufe.
Plugin-Schnittstelle
Der Plugin-Manager unterstützt Erweiterungen mit einer PLUGIN_INFO-Definition und einer register(api)-Funktion. Die Plugin-API ermöglicht unter anderem:
- Chat-Handler registrieren.
- Funktionen und Services bereitstellen.
- Web-UI-Seiten und Menüeinträge hinzufügen.
- RPC-Methoden für die Web-Oberfläche registrieren.
- Tour-Schritte und Standardeinstellungen ergänzen.
Plugins können als .py- oder .env-Python-Quelldateien oder als Paketordner mit __init__.py im Ordner plugins/ abgelegt werden. Die Anwendung lädt eingebettete Plugins aus app.py und zusätzliche gültige Plugins aus diesem Verzeichnis.
Daten, Backups und Updates
Lokale Daten
StreamDex verwendet eine Kombination aus JSON-Dateien, SQLite-Datenbanken und zur Laufzeit erzeugten HTML-Dateien. Die Anwendung sortiert bekannte Laufzeitdateien automatisch in folgende Ordner:
- data/ – JSON-Konfigurationen und CSV-Daten.
- db/ – SQLite-Datenbanken.
- html/ – generierte Overlay- und HTML-Dateien.
- backups/ – automatische Sicherungen und gegebenenfalls quarantänisierte beschädigte Dateien.
- plugins/ – zusätzliche Plugins.
Automatische Sicherungen
Der integrierte Backup-Dienst unterstützt:
- Sicherung der Datenbank und ausgewählter Konfigurationsdateien.
- Optional die Sicherung von Asset- und Design-Ordnern.
- Automatische Sicherungen beim Start und in einem einstellbaren Intervall.
- Begrenzung der Anzahl aufbewahrter Backups.
- Prüfung von JSON- und SQLite-Daten vor beziehungsweise nach einer Sicherung.
- Wiederherstellung aus dem letzten geeigneten Backup, wenn beschädigte Live-Daten erkannt werden und die automatische Wiederherstellung aktiviert ist.
Die Standardkonfiguration sieht ein Intervall von 60 Minuten, bis zu 20 Backups und ein Backup beim Start vor. Die Werte können in backup_config.json angepasst werden.
GitHub-Updater
Die Anwendung enthält eine Prüfung auf das neueste GitHub-Release. Der automatische EXE-Updater ist für den gebauten/frozen Programmstart vorgesehen; beim direkten Start der .py-Datei wird der EXE-Updatepfad nicht wie bei einer veröffentlichten Anwendung ausgeführt.
Installation aus dem Quellcode
StreamDex 6.0.0 verwendet Python, CustomTkinter als technischen Desktop-Unterbau und pywebview für das moderne Haupt-Web-UI. Die eigentliche sichtbare Steueroberfläche wird in einem eigenen Prozess angezeigt.
Voraussetzungen
- Windows wird durch die Fensterverwaltung und den vorgesehenen EXE-Betrieb besonders berücksichtigt.
- Eine installierte Python-Umgebung.
- Eine funktionierende pywebview-Systemumgebung.
- Eine Internetverbindung für Twitch und aktivierte Online-Dienste.
Pakete installieren
Im aktuellen Upload ist keine separate, versionierte requirements.txt enthalten. Die folgenden Pakete entsprechen den im Quellcode verwendeten Drittbibliotheken:
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install customtkinter pywebview pillow pygame websocket-client websockets
Einige Bibliotheken sind optional und werden im Programm abgefangen, wenn sie fehlen:
Paket	Verwendungszweck
customtkinter	Technischer Desktop-Unterbau und Fensterverwaltung
pywebview	Modernes StreamDex-Web-UI; für den regulären Start erforderlich
Pillow (pillow)	Bildverarbeitung und Bilddarstellung
pygame	Lokale Sound-/Audiofunktionen
websocket-client	WebSocket-Verbindungen, unter anderem für den Discord-Ticket-Bot
websockets	WebSocket-Server für Echtzeit-Overlay-Funktionen


Starten
python app.py
Beim Start öffnet StreamDex den Twitch-Login im Standardbrowser, sofern noch kein gültiges lokales Login-Token gespeichert ist. Danach werden die Hintergrunddienste gestartet und das Web-UI geöffnet.
Ersteinrichtung
1. Twitch verbinden: Melde dich im Browser mit dem Twitch-Konto an und bestätige die angeforderten Berechtigungen.
2. StreamDex einrichten: Folge dem Einrichtungs-Assistenten und wähle Sprache sowie die gewünschten Module.
3. OBS verbinden: Aktiviere in OBS den WebSocket-Server und trage Host, Port und Passwort in StreamDex ein, falls du OBS direkt steuern möchtest.
4. Browser-Quellen einfügen: Öffne in StreamDex den Bereich OBS Tools und übernimm die benötigten lokalen Overlay-URLs als Browser-Quellen in OBS.
5. Discord verbinden: Richte bei Bedarf Webhook und Live-Ankündigung ein. Für private Tickets zusätzlich den Discord-Bot-Token, die Server-ID und Support-Rollen-IDs hinterlegen und den Bot einladen.
6. Panels aktivieren: Mod-Panel und Zuschauer-Panel können separat eingeschaltet und für den lokalen oder externen Zugriff konfiguriert werden.
7. Backups prüfen: Kontrolliere die Backup-Einstellungen und den gewünschten Speicherumfang.
Ports und lokale Dienste
Port	Zweck
8765	Haupt-HTTP-Server für OBS-Browser-Quellen, Overlays und lokale Web-Routen
8766	Race-WebSocket-Server für Echtzeit-Rennen/Overlays
8767	Theme-WebSocket-Server für die Synchronisierung von Theme-/Overlay-CSS
17522	Lokaler Twitch-OAuth-Callback während der Anmeldung


Das Mod-/Zuschauer-Panel verwendet zusätzlich einen konfigurierten lokalen Port. Bei externem Zugriff über Cloudflare, DuckDNS oder einen eigenen Proxy müssen Firewall und Netzwerk entsprechend eingerichtet sein. Öffne Ports nicht unbedacht direkt ins Internet.
Datenschutz und Sicherheit
StreamDex verarbeitet Zugangsdaten und Kontodaten, die für die verbundenen Dienste benötigt werden. Dazu gehören – abhängig von der aktivierten Funktion – Twitch-Tokens, ein optionales Twitch-Bot-Token, Discord-Webhook-Adressen, der Discord-Bot-Token und OBS-WebSocket-Zugangsdaten.

Wichtig für GitHub: Die Laufzeitdaten und persönlichen Konfigurationen gehören nicht in ein öffentliches Repository. Insbesondere niemals veröffentlichen:
- data/twitch_auth.json
- data/twitch_bot_auth.json
- data/twitch_giveaway_settings.json
- data/firebase_client.json
- data/ generell, sofern dort persönliche Konfigurationen oder Tokens liegen
- db/, backups/, Logs und private Overlay-Assets
Die genauen Speicherorte können abhängig davon variieren, ob Dateien bereits in die Ordnerstruktur migriert wurden. Tokens und Webhook-URLs sind wie Passwörter zu behandeln. Vor dem Veröffentlichen von Änderungen sollte das Git-Repository auf versehentlich enthaltene Zugangsdaten geprüft werden.

StreamDex kommuniziert mit Twitch und – je nach aktivierter Funktion – mit Discord, Firebase, Supabase, YouTube, Spotify sowie optionalen Tunnel-/Netzwerkdiensten. Welche Dienste angesprochen werden, hängt von den aktivierten Modulen ab.
Projektstruktur
StreamDex/
├── plugins/               # optionale zusätzliche Plugins
├── data/                  # Konfigurationen, JSON- und CSV-Laufzeitdaten
├── db/                    # SQLite-Datenbanken
├── html/                  # generierte HTML-Overlays und Webdateien
├── backups/               # automatische Backups
├── startup_log.txt        # Startdiagnose
└── console_log.txt        # Konsolen-/Fehlerausgaben, falls benötigt
Die Ordner data/, db/ und html/ werden bei Bedarf automatisch erstellt. Bekannte Dateien aus älteren Installationen können beim ersten Start in die neue Struktur verschoben werden.
Hinweise und Voraussetzungen
- StreamDex ist ein umfangreiches Tool mit vielen voneinander unabhängigen Modulen. Nicht jede optionale Integration ist nach einer frischen Installation automatisch eingeschaltet.
- Twitch-, OBS- und Discord-Funktionen benötigen passende Konten, Berechtigungen und Verbindungsdaten.
- Einige externe Funktionen benötigen eigene API-Schlüssel, beispielsweise die YouTube-Textsuche beim Songrequest.
- Zusätzliche Plugins müssen mit der eingebauten Plugin-API kompatibel sein.
- Die hochgeladene Quellfassung enthält keine separat versionierte requirements.txt, keine vollständige Build-Anleitung und keine ausgewiesene LICENSE-Datei.
- Vor einer Veröffentlichung sollten persönliche Daten, Tokens, private Datenbanken und generierte Dateien aus dem Git-Repository ausgeschlossen werden.
Support und Community
- Discord: StreamDex Community
- GitHub: FreeSchok01/Givewaytool
- Freiwillige Unterstützung: StreamElements – FreeSchok
Fehlerberichte sollten nach Möglichkeit die StreamDex-Version, eine kurze Beschreibung, die Schritte zur Reproduktion und relevante bereinigte Log-Auszüge enthalten. Vor dem Teilen von Logs bitte Tokens, IDs und andere private Angaben entfernen.
Lizenz
StreamDex wird in dieser Version kostenlos bereitgestellt.
