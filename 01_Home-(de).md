auto translate: 
[Čeština](https://github.com/geimist/synOCR/wiki/01_Home-(de)?_x_tr_sl=de&_x_tr_tl=cs&_x_tr_hl=en) | 
[中文简体](https://github.com/geimist/synOCR/wiki/01_Home-(de)?_x_tr_sl=de&_x_tr_tl=zh-CN&_x_tr_hl=en) |
[English](https://github.com/geimist/synOCR/wiki/01_Home-(de)?_x_tr_sl=de&_x_tr_tl=en&_x_tr_hl=en) | 
[Español](https://github.com/geimist/synOCR/wiki/01_Home-(de)?_x_tr_sl=de&_x_tr_tl=es&_x_tr_hl=en) | 
[Français](https://github.com/geimist/synOCR/wiki/01_Home-(de)?_x_tr_sl=de&_x_tr_tl=fr&_x_tr_hl=en) | 
[Italiano](https://github.com/geimist/synOCR/wiki/01_Home-(de)?_x_tr_sl=de&_x_tr_tl=it&_x_tr_hl=en) | 
[한국어](https://github.com/geimist/synOCR/wiki/01_Home-(de)?_x_tr_sl=de&_x_tr_tl=ko&_x_tr_hl=en) | 
[Nederlands](https://github.com/geimist/synOCR/wiki/01_Home-(de)?_x_tr_sl=de&_x_tr_tl=nl&_x_tr_hl=en) | 
[Polski](https://github.com/geimist/synOCR/wiki/01_Home-(de)?_x_tr_sl=de&_x_tr_tl=pl&_x_tr_hl=en) | 
[Русский](https://github.com/geimist/synOCR/wiki/01_Home-(de)?_x_tr_sl=de&_x_tr_tl=ru&_x_tr_hl=en)   
<hr>

# Willkommen im synOCR Wiki 
* [Installation](https://git.geimist.eu/geimist/synOCR/wiki/02_Install_de)
* [erweiterte Regeln mit einer YAML-Datei](https://git.geimist.eu/geimist/synOCR/wiki/03_YAML_de)
* [FAQ](https://git.geimist.eu/geimist/synOCR/wiki/04_FAQ_de)

### Was ist synOCR?
synOCR ist eine einfache GUI für den Dockercontainer OCRmyPDF auf NAS Geräten von Synology.

Einfach gesagt: Damit kannst du OCR auf (gescannte) PDF-Dokumente anwenden. synOCR kann anschließend nach Tags und Datum in den Dokumenten suchen, diese nach einem individuellen Muster umbenennen und nach Kategorien in regelbasierte Ordner einsortieren. Durch Verwendung von Hardlinks entsteht kein erhöhter Speicherplatzbedarf, sofern ein Dokument in mehrere Kategorieordner einsortiert werden muss.

### Welche Voraussetzungen müssen erfüllt sein?
* Idealerweise nutzt man seinen Workflow in Verbindung mit einem netzwerkfähigen Dokuementenscanner.   
Es gehen aber natürlich auch Scan-Apps, welche die Dateien auf dem NAS ablegen.
* Zweite Voraussetzung ist ein dockerfähgies NAS, d.h. es muss eine x86_64 CPU (Intel oder AMD) oder einen 64bit ARM-CPU haben (aarch64).
* Docker und OCRmyPDF erfordern in Regel seitens synOCR keinerlei zusätzliche Konfiguration. Um alles Nötige kümmert sich synOCR.

<img src="https://git.geimist.eu/geimist/synOCR/raw/branch/master/wiki/yaml/overview_1.png" width="800" />
<br>    
<img src="https://git.geimist.eu/geimist/synOCR/raw/branch/master/wiki/yaml/overview_2.png" width="800" />
<br> 

-----



### synOCR in den Medien und Blogs    
[[1]](https://stadt-bremerhaven.de/ocr-von-pdf-dokumenten-auf-dem-synology-nas/) [[2]](https://stadt-bremerhaven.de/ocr-durchfuehrung-von-pdf-dokumenten-unter-synology-dsm-7/) [[3]](https://tchgdns.de/synology-diskstation-automatisches-ocr-fuer-pdf-dokumente/)