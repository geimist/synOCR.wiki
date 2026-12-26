> [!IMPORTANT]
> **Die aktuelle Anleitung findest du auf der [synOCR-Seite](https://geimist.github.io/synOCR/).** Dieses Wiki wird nicht mehr aktualisiert.
>
> Regeln legst du seit Version 2.0 direkt in der Oberfläche an. Der manuelle Weg über eine YAML-Datei ist dafür nicht mehr nötig: [Regeln im Regeleditor](https://geimist.github.io/synOCR/rules/)
>
> 🇬🇧 The current guide is on the [synOCR website](https://geimist.github.io/synOCR/en/).

auto translate: 
[![de](https://flagcdn.com/w20/de.png)](https://github.com/geimist/synOCR/wiki/01_Home-(de))
[![cz](https://flagcdn.com/w20/cz.png)](http://translate.google.com/translate?js=n&sl=auto&tl=cs&u=https://github.com/geimist/synOCR/wiki/01_Home-(de))
[![zh](https://flagcdn.com/w20/cn.png)](http://translate.google.com/translate?js=n&sl=auto&tl=zh-CN&u=https://github.com/geimist/synOCR/wiki/01_Home-(de))
[![en](https://flagcdn.com/w20/us.png)](http://translate.google.com/translate?js=n&sl=auto&tl=en&u=https://github.com/geimist/synOCR/wiki/01_Home-(de))
[![sp](https://flagcdn.com/w20/es.png)](http://translate.google.com/translate?js=n&sl=auto&tl=es&u=https://github.com/geimist/synOCR/wiki/01_Home-(de))
[![fr](https://flagcdn.com/w20/fr.png)](http://translate.google.com/translate?js=n&sl=auto&tl=fr&u=https://github.com/geimist/synOCR/wiki/01_Home-(de))
[![it](https://flagcdn.com/w20/it.png)](http://translate.google.com/translate?js=n&sl=auto&tl=it&u=https://github.com/geimist/synOCR/wiki/01_Home-(de))
[![kor](https://flagcdn.com/w20/kr.png)](http://translate.google.com/translate?js=n&sl=auto&tl=kor&u=https://github.com/geimist/synOCR/wiki/01_Home-(de))
[![nl](https://flagcdn.com/w20/nl.png)](http://translate.google.com/translate?js=n&sl=auto&tl=nl&u=https://github.com/geimist/synOCR/wiki/01_Home-(de))
[![pl](https://flagcdn.com/w20/pl.png)](http://translate.google.com/translate?js=n&sl=auto&tl=pl&u=https://github.com/geimist/synOCR/wiki/01_Home-(de))
[![ru](https://flagcdn.com/w20/ru.png)](http://translate.google.com/translate?js=n&sl=auto&tl=ru&u=https://github.com/geimist/synOCR/wiki/01_Home-(de))

<hr>

# Willkommen im synOCR Wiki 
* [Installation](https://github.com/geimist/synOCR/wiki/02_Install-(de))
* [erweiterte Regeln mit einer YAML-Datei](https://github.com/geimist/synOCR/wiki/03_YAML-(de)) (abgelöst durch den Regeleditor)
* [FAQ](https://github.com/geimist/synOCR/wiki/04_FAQ-(de))
* [Hier geht's zum Youtube Dokukanal von synOCR](https://www.youtube.com/channel/UCGvUyVaALmUbiKI28e4Zxpg)

### Was ist synOCR?
synOCR ist eine einfache GUI für den Dockercontainer OCRmyPDF auf NAS Geräten von Synology.

Einfach gesagt: Damit kannst du OCR auf (gescannte) PDF-Dokumente anwenden. synOCR kann anschließend nach Tags und Datum in den Dokumenten suchen, diese nach einem individuellen Muster umbenennen und nach Kategorien in regelbasierte Ordner einsortieren. Durch Verwendung von Hardlinks entsteht kein erhöhter Speicherplatzbedarf, sofern ein[] Dokument in mehrere Kategorieordner einsortiert werden muss.

### Welche Voraussetzungen müssen erfüllt sein?
* Idealerweise nutzt man seinen Workflow in Verbindung mit einem netzwerkfähigen Dokuementenscanner.   
Es gehen aber natürlich auch Scan-Apps, welche die Dateien auf dem NAS ablegen.
* Zweite Voraussetzung ist ein dockerfähgies NAS, d.h. es muss eine x86_64 CPU (Intel oder AMD) oder einen 64bit ARM-CPU haben (aarch64).
* Docker und OCRmyPDF erfordern in Regel seitens synOCR keinerlei zusätzliche Konfiguration. Um alles Nötige kümmert sich synOCR.

<img src="https://github.com/geimist/synOCR/raw/master/wiki_resources/overview_1.png" width="800" />
<br>    
<img src="https://github.com/geimist/synOCR/raw/master/wiki_resources/overview_2.png" width="800" />
<br> 

-----



### synOCR in den Medien und Blogs    
[[1]](https://stadt-bremerhaven.de/ocr-von-pdf-dokumenten-auf-dem-synology-nas/) [[2]](https://stadt-bremerhaven.de/ocr-durchfuehrung-von-pdf-dokumenten-unter-synology-dsm-7/) [[3]](https://tchgdns.de/synology-diskstation-automatisches-ocr-fuer-pdf-dokumente/)