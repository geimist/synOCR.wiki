> [!IMPORTANT]
> **Diese Seite wird nicht mehr aktualisiert.** Die aktuelle Anleitung findest du hier: [Installation](https://geimist.github.io/synOCR/guide/installation)
>
> 🇬🇧 Current guide: [Installation](https://geimist.github.io/synOCR/en/guide/installation)

auto translate: 
[![de](https://flagcdn.com/w20/de.png)](https://github.com/geimist/synOCR/wiki/02_Install-(de))
[![cz](https://flagcdn.com/w20/cz.png)](http://translate.google.com/translate?js=n&sl=auto&tl=cs&u=https://github.com/geimist/synOCR/wiki/02_Install-(de))
[![zh](https://flagcdn.com/w20/cn.png)](http://translate.google.com/translate?js=n&sl=auto&tl=zh-CN&u=https://github.com/geimist/synOCR/wiki/02_Install-(de))
[![en](https://flagcdn.com/w20/us.png)](http://translate.google.com/translate?js=n&sl=auto&tl=en&u=https://github.com/geimist/synOCR/wiki/02_Install-(de))
[![sp](https://flagcdn.com/w20/es.png)](http://translate.google.com/translate?js=n&sl=auto&tl=es&u=https://github.com/geimist/synOCR/wiki/02_Install-(de))
[![fr](https://flagcdn.com/w20/fr.png)](http://translate.google.com/translate?js=n&sl=auto&tl=fr&u=https://github.com/geimist/synOCR/wiki/02_Install-(de))
[![it](https://flagcdn.com/w20/it.png)](http://translate.google.com/translate?js=n&sl=auto&tl=it&u=https://github.com/geimist/synOCR/wiki/02_Install-(de))
[![kor](https://flagcdn.com/w20/kr.png)](http://translate.google.com/translate?js=n&sl=auto&tl=kor&u=https://github.com/geimist/synOCR/wiki/02_Install-(de))
[![nl](https://flagcdn.com/w20/nl.png)](http://translate.google.com/translate?js=n&sl=auto&tl=nl&u=https://github.com/geimist/synOCR/wiki/02_Install-(de))
[![pl](https://flagcdn.com/w20/pl.png)](http://translate.google.com/translate?js=n&sl=auto&tl=pl&u=https://github.com/geimist/synOCR/wiki/02_Install-(de))
[![ru](https://flagcdn.com/w20/ru.png)](http://translate.google.com/translate?js=n&sl=auto&tl=ru&u=https://github.com/geimist/synOCR/wiki/02_Install-(de))

-----
## Schnellstart
1. sicherstellen, dass Docker / Container Manager installiert ist   
(Docker und OCRmyPDF müssen nicht konfiguriert werden / OCRmyPDF wird automatisch von synOCR geladen)
2. synOCR laden uns installieren
3. synOCR starten und Profil konfigurieren

<br>    

## detailierte Installationsbeschreibung
### Downlaod   

Es gibt mehrere Möglichkeiten, synOCR zu laden.   
A: von der [Entwicklerseite](https://geimist.eu/synOCR/)  
B: von der [GitHub](https://github.com/geimist/synOCR/releases)  
C: über das [synology-forum.de](https://www.synology-forum.de/resources/synocr.12/)  
D: über die [Paktequelle von 007daver](https://spkrepo.007daver.workers.dev)  
💡 Idealerweise sollte die Paktequelle von 007daver in das Paketzentrum eingebunden werden (`https://spkrepo.007daver.workers.dev/
`).   
So ist sichergestellt, dass man immer über die aktuelleste Version informiert wird.   

<img src="https://github.com/geimist/synOCR/raw/master/wiki_resources/spkrepo.007daver.workers.dev.png" width="800" />

~~E: über den [Community Package Hub](https://www.cphub.net/?p=synocr)~~ (derzeit nicht erreichbar / currently down)      
[❗️derzeit steht keine aktuelle Version auf cphup.net zur Verfügung❗️]     


### Installation   
1. **sicherstellen, dass das Paket Docker / Container Manager installiert ist**   
(OCRmyPDF wird automatisch von synOCR geladen und konfiguriert)
2. **synOCR laden und im Paketzentrum installieren**   
3. **Zeitplan im DSM Aufgabenplaner erstellen** [⚠️ Punkt 3 ist nur in DSM 6 / synOCR <= v2.1.0 nötig]   
* öffne dazu im DSM die Systemsteuerung
* Aufgabenplaner
* Schaltfläche `Erstellen`
* geplante Aufgabe
* Benutzerdefiniertes Skript

**Registerkarte "Allgemein":**
* Benutzer root
* ein beliebiger Name unter Vorgang
* Haken bei aktiviert (sofern du die Ordnerüberwachung _nicht_ nutzt)

**Registerkarte "Zeitplan":**
* hier gewünschtes Intervall (z.B. stündlich)
💡 alternativ zu einem regelmäßigen Zeitplan:
* ab [Version 1.3.0](https://geimist.eu/synOCR/) steht eine automatische Ordnerüberwachung zur Verfügung. Ein aktiver Zeitplan sollte dann nicht konfiguriert sein, da die Ordnerüberwachung mit dem Paket gestartet wird. (Die Ordnerüberwachung setzt die installierten [inotify-tools](https://synocommunity.com/package/inotify-tools) voraus.)   

**Registerkarte "Aufgabeneinstellung":**
* hier den nachstehenden Pfad hineinkopieren:   
`/usr/syno/synoman/webman/3rdparty/synOCR/synOCR-start.sh`   

4. **öffne synOCR und passe das Profil deinen Wünschen an**   
* um Pfade (z.B. für den Quellordner oder Zielordner) herauszufinden, lohnt es sich, die Ordner mit der FileStation herauszusuchen und sich über die Eigenschaften den Pfad zu kopieren. Das minimiert Fehler bei der Pfadangabe.
* beachte, dass immer absolute Pfade angegeben werden müssen, welche z.B. mit `/volume…` beginnen.
* die wichtigsten Angaben sind die Pfade - ab da sollte synOCR grundsätzlich schon laufen   

