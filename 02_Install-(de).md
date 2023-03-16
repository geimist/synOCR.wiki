auto translate: 
[Čeština](https://git-geimist-eu.translate.goog/geimist/synOCR/wiki/02_Install_de?_x_tr_sl=de&_x_tr_tl=cs&_x_tr_hl=en) | 
[中文简体](https://git-geimist-eu.translate.goog/geimist/synOCR/wiki/02_Install_de?_x_tr_sl=de&_x_tr_tl=zh-CN&_x_tr_hl=en) |
[English](https://git-geimist-eu.translate.goog/geimist/synOCR/wiki/02_Install_de?_x_tr_sl=de&_x_tr_tl=en&_x_tr_hl=en) | 
[Español](https://git-geimist-eu.translate.goog/geimist/synOCR/wiki/02_Install_de?_x_tr_sl=de&_x_tr_tl=es&_x_tr_hl=en) | 
[Français](https://git-geimist-eu.translate.goog/geimist/synOCR/wiki/02_Install_de?_x_tr_sl=de&_x_tr_tl=fr&_x_tr_hl=en) | 
[Italiano](https://git-geimist-eu.translate.goog/geimist/synOCR/wiki/02_Install_de?_x_tr_sl=de&_x_tr_tl=it&_x_tr_hl=en) | 
[한국어](https://git-geimist-eu.translate.goog/geimist/synOCR/wiki/02_Install_de?_x_tr_sl=de&_x_tr_tl=ko&_x_tr_hl=en) | 
[Nederlands](https://git-geimist-eu.translate.goog/geimist/synOCR/wiki/02_Install_de?_x_tr_sl=de&_x_tr_tl=nl&_x_tr_hl=en) | 
[Polski](https://git-geimist-eu.translate.goog/geimist/synOCR/wiki/02_Install_de?_x_tr_sl=de&_x_tr_tl=pl&_x_tr_hl=en) | 
[Русский](https://git-geimist-eu.translate.goog/geimist/synOCR/wiki/02_Install_de?_x_tr_sl=de&_x_tr_tl=ru&_x_tr_hl=en)   
<hr>
   
# [HOME](https://git.geimist.eu/geimist/synOCR/wiki/01_Home) | *<ins>[INSTALLATION](https://git.geimist.eu/geimist/synOCR/wiki/02_Install_de)</ins>* | [YAML-Regeln](https://git.geimist.eu/geimist/synOCR/wiki/03_YAML_de) | [FAQ](https://git.geimist.eu/geimist/synOCR/wiki/04_FAQ_de)


-----
## Schnellstart
1. sicherstellen, dass Docker installiert ist   
(Docker und OCRmyPDF müssen nicht konfiguriert werden / OCRmyPDF wird automatisch von synOCR geladen)
2. synOCR laden uns installieren
3. synOCR starten und Profil konfigurieren
4. Zeitplan im DSM-Aufgabenplaner konfigurieren (unter DSM7 mindestens 1x ausführen, damit die Rechte angepasst werden)

<br>    

## detailierte Installationsbeschreibung
### Downlaod   

Es gibt zwei Möglichkeiten, synOCR zu laden.   
A: von der [Entwicklerseite](https://geimist.eu/synOCR/)    
~~B: über den [Community Package Hub](https://www.cphub.net/?p=synocr)~~ (derzeit nicht erreichbar / currently down)   

~~Idealerweise sollte das Community Package Hub in das Paketzentrum eingebunden werden. So ist sichergestellt, dass man immer über die aktuellest Version informiert wird. Mehr dazu [HIER](https://www.cphub.net/?id=5#tutorial)~~    
   
[❗️derzeit steht keine aktuelle Version auf cphup.net zur Verfügung - es ist zu hoffen, dass das Problem zeitnah behoben wird❗️]

### Installation   
1. **sicherstellen, dass das Paket Docker installiert ist**   
(OCRmyPDF wird automatisch von synOCR geladen und konfiguriert)
2. **synOCR laden und im Paketzentrum installieren**   
3. **Zeitplan im DSM Aufgabenplaner erstellen**   
* öffne dazu im DSM die Systemsteuerung
* Aufgabenplaner
* Schaltfläche `Erstellen`
* geplante Aufgabe
* Benutzerdefiniertes Skript

**Registerkarte "Allgemein":**
* Benutzer root
* ein beliebiger Name unter Vorgang
* Haken bei aktiviert

**Registerkarte "Zeitplan":**
* hier gewünschtes Intervall (z.B. stündlich)
* ab Version 1.3.0 steht eine automatische Ordnerüberwachung zur Verfügung

**Registerkarte "Aufgabeneinstellung":**
* hier den nachstehenden Pfad hineinkopieren:   
`/usr/syno/synoman/webman/3rdparty/synOCR/synOCR-start.sh`   
* für die automatische Ordnerüberwachung (ab Version 1.3.0) muss zusätzlich der Parameter `start` hinzugefügt werden.   
(diese Funktion setzt die installierten [inotify-tools](https://synocommunity.com/package/inotify-tools) voraus)    
`/usr/syno/synoman/webman/3rdparty/synOCR/synOCR-start.sh start`   

4. **öffne synOCR und passe das Profil deinen Wünschen an**   
* um Pfade (z.B. für den Quellordner oder Zielordner) herauszufinden, lohnt es sich, die Ordner mit der FileStation herauszusuchen und sich über die Eigenschaften den Pfad zu kopieren. Das minimiert Fehler bei der Pfadangabe.
* beachte, dass immer absolute Pfade angegeben werden müssen, welche z.B. mit `/volume…` beginnen.
* die wichtigsten Angaben sind die Pfade - ab da sollte synOCR grundsätzlich schon laufen   

