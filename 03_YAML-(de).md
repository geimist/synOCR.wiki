> [!IMPORTANT]
> **Der manuelle Weg über eine YAML-Datei wurde durch den Regeleditor in der Oberfläche abgelöst.** Seit Version 2.0 legst du Regeln direkt in synOCR an, ohne YAML zu schreiben: [Regeln im Regeleditor](https://geimist.github.io/synOCR/rules/)
>
> Vorhandene YAML-Dateien funktionieren weiterhin und lassen sich in den Regeleditor importieren.
>
> Diese Wiki-Seite wird nicht mehr aktualisiert. Aktuelle Fassung: [YAML-Referenz](https://geimist.github.io/synOCR/reference/yaml) und [RegEx-Grundlagen](https://geimist.github.io/synOCR/reference/regex)
>
> 🇬🇧 Writing YAML by hand has been replaced by the rule editor: [Rules](https://geimist.github.io/synOCR/en/rules/)

auto translate: 
[![de](https://flagcdn.com/w20/de.png)](https://github.com/geimist/synOCR/wiki/03_YAML-(de))
[![cz](https://flagcdn.com/w20/cz.png)](http://translate.google.com/translate?js=n&sl=auto&tl=cs&u=https://github.com/geimist/synOCR/wiki/03_YAML-(de))
[![zh](https://flagcdn.com/w20/cn.png)](http://translate.google.com/translate?js=n&sl=auto&tl=zh-CN&u=https://github.com/geimist/synOCR/wiki/03_YAML-(de))
[![en](https://flagcdn.com/w20/us.png)](http://translate.google.com/translate?js=n&sl=auto&tl=en&u=https://github.com/geimist/synOCR/wiki/03_YAML-(de))
[![sp](https://flagcdn.com/w20/es.png)](http://translate.google.com/translate?js=n&sl=auto&tl=es&u=https://github.com/geimist/synOCR/wiki/03_YAML-(de))
[![fr](https://flagcdn.com/w20/fr.png)](http://translate.google.com/translate?js=n&sl=auto&tl=fr&u=https://github.com/geimist/synOCR/wiki/03_YAML-(de))
[![it](https://flagcdn.com/w20/it.png)](http://translate.google.com/translate?js=n&sl=auto&tl=it&u=https://github.com/geimist/synOCR/wiki/03_YAML-(de))
[![kor](https://flagcdn.com/w20/kr.png)](http://translate.google.com/translate?js=n&sl=auto&tl=kor&u=https://github.com/geimist/synOCR/wiki/03_YAML-(de))
[![nl](https://flagcdn.com/w20/nl.png)](http://translate.google.com/translate?js=n&sl=auto&tl=nl&u=https://github.com/geimist/synOCR/wiki/03_YAML-(de))
[![pl](https://flagcdn.com/w20/pl.png)](http://translate.google.com/translate?js=n&sl=auto&tl=pl&u=https://github.com/geimist/synOCR/wiki/03_YAML-(de))
[![ru](https://flagcdn.com/w20/ru.png)](http://translate.google.com/translate?js=n&sl=auto&tl=ru&u=https://github.com/geimist/synOCR/wiki/03_YAML-(de))


# synOCR - Aufbau einer YAML Datei - Verwendung Regulärer Ausdrücke

## Vorwort

Es bleibt jedem selbst überlassen, den richtigen Ansatz für die Kategorisierung seiner Dokumente zu finden.
Gerade wenn man viele Dokumente und Scans richtig kategorisieren möchte, sollte man sich im Vorfeld jedoch einige Gedanken zum Aufbau seiner `YAML Datei` und der Regeln machen. Möchte man nur einzelne oder gleichartige Dokumente ablegen, reichen die Möglichkeiten der `synOCR` Benutzeroberfläche sicherlich aus.

Es gibt mehrere Wege der Umsetzung, wobei man die Regeln allgemein oder konkret halten kann. In den Beispielen werden beide gezeigt, und anhand derer verschiedene Varianten, Möglichkeiten und Beschränkungen erläutert.    
Lass dich nicht abschrecken: Die Erstellung einer funktionierenden Regeldatei kann mit erheblichem Aufwand verbunden sein.

Mit dieser Seite wollen wir euch ein wenig Hilfestellung beim Erstellen eurer YAML Datei geben. Unsere Beispiele sind nicht, wie zumeist zu finden, nur abstrakt, sondern sind unserer eigenen funktionierenden YAML Datei entnommen.



## synOCR GUI

Um einfache Suchbegriffe als Tag im Dateinamen hinzuzufügen und entsprechend in Kategorien (Unterordner des Zielordners) einzusortieren, reichen wahrscheinlich die Möglichkeiten in der GUI.    

<u>Aufbau Beispiel:</u>     
`Tagname_1=Unterordner_X;Tagname_2=Unterordner_Y;Tagname_3;Tagna…`    

Kategorien (also Unterordner) sind dabei optional.<br>    

Ist aber ein umfangreicherer Workflow abzubilden, so werden mit einer externen Regeldatei im [YAML-Format](https://de.wikipedia.org/wiki/YAML) bessere Möglichkeiten geboten. Dafür nachfolgend hier die Beschreibung: 


### Allgemeine Hinweise

• Regelnamen (z.B. `rule_01`) bestehen nur aus Buchstaben und Zahlen, dürfen aber nicht mit einer Zahl beginnen   
• die Reihenfolge der gefunden Tags kann man über die alphabetische oder numerische Reihenfolge der Regelnamen steuern   
• damit die erweiterte Regeldatei als solche erkannt wird, muss irgendwo darin die nachstehende Zeile enthalten sein:   
```# synOCR_YAMLRULEFILE```    
• es ist sehr wichtig, die korrekten Einrückungen einzufügen    
• verwende keine Tapstops, sondern nur Leerzeichen!    
• verwende die genaue Anzahl von führenden Leerzeichen, wie in den Beispielen gezeigt.   
• die führenden Rautenzeichen (`#`) der Beispielregel in der automatisch generierten Regeldatei gehören nicht zur Syntax, sondern kennzeichnen die Beispielzeilen lediglich als Kommentar.   
💡 Tipp: Copy-and-paste den Musterblock und passe ihn dann an    
• verwende keine Windows-Zeilenumbrüche!    
💡 Tipp: nutze den DSM eigenen Texteditor.    
• alle gefundenen Tags werden im Platzhalter (Variable) `§tag` in der Rename-Syntax (GUI) bereitgestellt    
 <br>
 
### Wie wird die Regeldatei erstellt?   

Der schnellste Weg geht über den Button in der GUI. Dabei werden auch bereits 'einfache' Tags aus der GUI in das YAML Format konvertiert. Die Regeldatei wird über diesen automatischen Weg im angegebenen Inputordner erstellt. Man kann diese Datei aber auch an einen beliebigen andern Pfad speichern. Der absolute Pfad ist natürlich in der GUI zu hinterlegen.    
Bestehende *einfache* Tags werden ebendort in einer Textdatei als Backup gesichert.    
Die Regeldatei lässt sich in jedem Texteditor (Word ist *KEIN* Texteditor!) und dem [YAML-Editor](https://struppix.com/54862326454/96441310/index.html) bearbeiten.    

💡 Tipp: verwende den DSM Texteditor aus dem Paketzentrum.

<img src="https://raw.githubusercontent.com/geimist/synOCR/master/wiki_resources/button_rule_convert_1.png" width="500" />
<br>    
wird zu <br>   

<img src="https://raw.githubusercontent.com/geimist/synOCR/master/wiki_resources/button_rule_convert_2.png" width="500" />
<br>    

 
### Eine ganz einfache Regel

* enthält der OCR-Text `Apple Inc.`, so soll der Tag `teuer` gesetzt werden:

```
rule_01:
    tagname: teuer
    condition: any
    subrules:
    - searchstring: Apple Inc.
rule_02:
    tagna...
```
     
 
### Mehrere Bedingungen

Es können auch mehrere Bedingungen in Unterregeln definiert werden.   
Müssen alle erfüllt werden, nur eine oder darf gar keine erfüllt sein, damit die Bedingung *wahr* ist?   
Das definiert der Wert `condition:`
* `condition: all`  ➜ alle Unterregeln müssen erfüllt sein
* `condition: any`  ➜ irgendeine Unterregel muss erfüllt sein
* `condition: none` ➜ keine Unterregel darf erfüllt sein     
 
    
Im nachstehenden Beispiel wird der Tag `Obst` gesetzt, wenn irgendein Suchwort (Subrule) gefunden wird:

```
rule_02:
    tagname: Obst
    condition: any
    subrules:
    - searchstring: Apple Inc.
    - searchstring: iPod
    - searchstring: MacBook
rule_03:
    tagna...
```
   
   
### Zielordner per Regel definieren

Bei Erfüllung mehrerer Regeln werden platzsparend Hardlinks für alle PDF-Dateien gesetzt, sofern sich die Pfade auf dem selben Volume befinden.   

Es gibt zwei Möglichkeiten für regelbasierte Zielordner:
1. Unterordner vom Outputordner
2. ein beliebiger absoluter Pfad unabhängig vom Zielordner      
    

Was macht den Unterschied? Die Angabe wird insofern geprüft, ob der Wert mit `/volume` beginnt. Wenn ja, so wird der Wert als absoluter Pfad interpretiert, wenn nicht, als Unterordner des Outputordners. Ggf. wird versucht, einen fehlenden Ordner zu erstellen.   
   
Die gleichen Variablen wie bei der Umbenennungssyntax können auch im Pfad verwendet werden.
Nachstehend wird bei erfüllter Regel die Datei in den Unterordner `.../Versicherung/2022-01/` verschoben:

```
rule_05:
    tagname: Versicherung
    targetfolder: /Versicherung/§yocr4-§mocr/
    condition: any
    subrules:
    - searchstring: Allianz
rule_06:
    tagna...
```
     
  
### RegEx über mehrere Zeilen (ab v1.4.0)

Dazu muss man zunächst wissen, dass die Suche in synOCR mit dem Kommandozeilenprogramm `grep` realisiert wird. Und `grep` wiederum arbeitet grundsätzlich zeilenbasiert. Möchte man aber RegEx-Muster über mehrere Zeilen finden, so kann man für `grep` den Schalter `-z` setzen lassen. Dieser behandelt Ein- und Ausgabedaten als Sequenzen von Zeilen, die jeweils durch ein Null-Byte (das ASCII-Zeichen NUL) anstelle eines Zeilenumbruchs abgeschlossen werden. In der synOCR-YAML lautet dieser Paramter `multilineregex: true`, den man für `tagname_RegEx` oder in den Subrules nutzen kann.   

> ⚠️ **Hinweis:**  <br>
Ggf. kann in diesem Zusammenhang nicht mehr nach Zeilenanfängen (`^`) und -enden (`$`) gesucht werden.
Bitte beachtet die weiteren Erklärungen und Hinweise in den [Tipps und Tricks](https://github.com/geimist/synOCR/wiki/03_YAML-(de)#tipps-und-tricks--allgemeine-erkl%C3%A4rungen-und-weitere-regeln)<br>

     
In der Praxis kann das dann so aussehen (der Parameter ist an beiden Stellen optional):

```
rule_06:
    tagname: Vorgang_k.A.
    tagname_RegEx: (?|(Datum).+)?\n\d*\s*\K(?:\d{2}.\d{2}.(19|20\d{2}))
    multilineregex: true
    targetfolder: /Vorgänge Gewinnmanufaktur/
    condition: all
    subrules:
    - searchstring: (?|(Datum).+)?\n\d*\s*\K(?:\d{2}.\d{2}.(19|20\d{2}))
      searchtyp: contains
      isRegEx: true
      multilineregex: true
    - searchstring: Gewinnmanufaktur
      isRegEx: false
rule_07:
    tagna...
```  
    
 
### Wer es genau wissen will, hier der Aufbau der Regeln
      
```
# synOCR_YAMLRULEFILE

rule_01:
    tagname: I_am_a_tag $tagname_RegEx
    tagname_RegEx: "HUK[[:digit:]]{2}"
    dirname_RegEx: "HUK[[:digit:]]{2}"
    multilineregex: true    
    targetfolder: §dirname_RegEx
    postscript:
    apprise_call:
    apprise_attachment:
    notify_lang:
    condition: any
    subrules:
    - searchstring: FindMe
      searchtyp: contains
      isRegEx: false
      source: content
      casesensitive: false
    - searchstring: (?|(Datum).+)?\n\d*\s*\K(?:\d{2}.\d{2}.(19|20\d{2}))
      searchtyp: contains
      isRegEx: true
      multilineregex: true
      source: content
      casesensitive: false
```
 
  
### Nachstehend eine Beschreibung der Schlüsselwörter  
    
&nbsp;➜ `# synOCR_YAMLRULEFILE`    
&nbsp;&nbsp;&nbsp;&nbsp;• das Schlüsselwort `synOCR_YAMLRULEFILE` in auskommentierter Form   
&nbsp;&nbsp;&nbsp;&nbsp;• dadurch wird die Regeldatei im YAML-Format interpretiert         
&nbsp;&nbsp;&nbsp;&nbsp;• das Schlüsselwort muss irgendwo in der Datei stehen, um erkannt zu werden      

&nbsp;➜ `rule_01:`    
&nbsp;&nbsp;&nbsp;&nbsp;• `rule_01:` ist ein Platzhalter für einen individuellen Namen der Regel    
&nbsp;&nbsp;&nbsp;&nbsp;• er besteht nur aus Buchstaben und Zahlen, darf aber nicht mit einer Zahl beginnen   
&nbsp;&nbsp;&nbsp;&nbsp;• er dient nur zur Unterscheidung des Regelblocks    
&nbsp;&nbsp;&nbsp;&nbsp;• der Name muss eindeutig sein    
&nbsp;&nbsp;&nbsp;&nbsp;• am Ende muss ein Doppelpunkt stehen    
&nbsp;&nbsp;&nbsp;&nbsp;• jeder Block definiert EINEN Tag und EINE Aktion (verschieben), falls definiert    

&nbsp;➜ `tagname:`    
&nbsp;&nbsp;&nbsp;&nbsp;• Syntax: `tagname: VALUE` (ein Leerzeichen zwischen Doppelpunkt & VALUE)    
&nbsp;&nbsp;&nbsp;&nbsp;• VALUE wird als Tag verwendet, wenn die Regel erfüllt ist    
&nbsp;&nbsp;&nbsp;&nbsp;• nur lateinische Buchstaben / keine Sonderzeichen!    
&nbsp;&nbsp;&nbsp;&nbsp;• nur ein Schlüsselwort pro Regel (>`tagname:`<)   

&nbsp;➜ `tagname_RegEx:`    
&nbsp;&nbsp;&nbsp;&nbsp;• optional / wenn nicht definiert, wird `tagname:` verwendet    
&nbsp;&nbsp;&nbsp;&nbsp;• Syntax: `tagname_RegEx: RegEx` (ein Leerzeichen zwischen Doppelpunkt & VALUE)    
&nbsp;&nbsp;&nbsp;&nbsp;• VALUE wird als Tag verwendet, wenn die Regel erfüllt ist    
&nbsp;&nbsp;&nbsp;&nbsp;• wird VALUE nicht gefunden, dient tagname als fallback    
&nbsp;&nbsp;&nbsp;&nbsp;• nur ein Schlüsselwort / Kriterium pro Regel (>`tagname_RegEx:`<)        

&nbsp;➜ `dirname_RegEx:`    
&nbsp;&nbsp;&nbsp;&nbsp;• optional / die Variable §dirname_RegEx kann frei für `targetfolder:` verwendet werden  
&nbsp;&nbsp;&nbsp;&nbsp;• Syntax: `dirname_RegEx: RegEx` (ein Leerzeichen zwischen Doppelpunkt & VALUE)   
&nbsp;&nbsp;&nbsp;&nbsp;• nur ein Schlüsselwort / Kriterium pro Regel (>`dirname_RegEx:`<)     

&nbsp;➜ `multilineregex:`    
&nbsp;&nbsp;&nbsp;&nbsp;• optional     
&nbsp;&nbsp;&nbsp;&nbsp;• Syntax: `multilineregex: <VALUE>` (ein Leerzeichen zwischen Doppelpunkt & VALUE)    
&nbsp;&nbsp;&nbsp;&nbsp;• VALUE ist `true` / `false`    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;wenn der Parameter fehlt, wird der Standardwert verwendet (`false`)       
    
&nbsp;➜ `targetfolder:`    
&nbsp;&nbsp;&nbsp;&nbsp;• optional / wenn nicht definiert, wird das in der GUI definierte Ziel verwendet    
&nbsp;&nbsp;&nbsp;&nbsp;• Syntax: `targetfolder: VALUE` (ein Leerzeichen zwischen Doppelpunkt & VALUE)    
&nbsp;&nbsp;&nbsp;&nbsp;• VALUE ist ein Pfad, wenn die Regel erfüllt ist    
&nbsp;&nbsp;&nbsp;&nbsp;• es kann ein absoluter Pfad sein (`/volume1/...`)    
&nbsp;&nbsp;&nbsp;&nbsp;• wenn es sich nicht um einen absoluten Pfad handelt, wird er    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;relativ zum in der GUI definierte Zielordner erstellt    
&nbsp;&nbsp;&nbsp;&nbsp;• nur ein Pfad pro Regel (>`targetfolder:`<)    

&nbsp;➜ `postscript:`    
&nbsp;&nbsp;&nbsp;&nbsp;• optional     
&nbsp;&nbsp;&nbsp;&nbsp;• Mit `postscript:` kannst du ein Shellkommando beim Erfüllen einer Regel ausführen lassen.    
&nbsp;&nbsp;&nbsp;&nbsp;• Syntax: `postscript: <VALUE>` (ein Leerzeichen zwischen Doppelpunkt & VALUE)    
&nbsp;&nbsp;&nbsp;&nbsp;• VALUE kann ein einzeiliges Skript oder der absolute Pfad zu einem Shellskript sein   
&nbsp;&nbsp;&nbsp;&nbsp;• Der Befehl muss von den limitierten Rechten des Systembenutzers `synOCR` ausgeführt werden können.   

&nbsp;➜ `apprise_call:`    
&nbsp;&nbsp;&nbsp;&nbsp;• optional     
&nbsp;&nbsp;&nbsp;&nbsp;• Mit `apprise_call:` kannst du eine spezielle Benachrichtigung beim Erfüllen einer Regel ausführen lassen.   
&nbsp;&nbsp;&nbsp;&nbsp;• Syntax: `apprise_call: <VALUE>` (ein Leerzeichen zwischen Doppelpunkt & VALUE)    
&nbsp;&nbsp;&nbsp;&nbsp;• VALUE kann ein einzellner Appriseaufruf sein, oder mehrere (dann mit Leerzeichen getrennt)   
&nbsp;&nbsp;&nbsp;&nbsp;• Eine ausgelöste Benachrichtigung erfolgt zusätzlich zu dem in der GUI definierten Appriseaufruf.    

&nbsp;➜ `apprise_attachment:`    
&nbsp;&nbsp;&nbsp;&nbsp;• optional     
&nbsp;&nbsp;&nbsp;&nbsp;• Syntax: `apprise_attachment: <VALUE>` (ein Leerzeichen zwischen Doppelpunkt & VALUE)    
&nbsp;&nbsp;&nbsp;&nbsp;• VALUE ist `true` / `false`    
&nbsp;&nbsp;&nbsp;&nbsp;• Die Ausgabedatei wird mit der Apprise Benachrichtigung beim Erfüllen einer Regel versendet     
&nbsp;&nbsp;&nbsp;&nbsp;• Der Apprise Service muss Dateianhänge unterstützen.   

&nbsp;➜ `notify_lang:`    
&nbsp;&nbsp;&nbsp;&nbsp;• optional     
&nbsp;&nbsp;&nbsp;&nbsp;• Syntax: `notify_lang: <DSM lang code>` (ein Leerzeichen zwischen Doppelpunkt & VALUE)    
&nbsp;&nbsp;&nbsp;&nbsp;• VALUE ist der DSM Sprachcode (chs|cht|csy|dan|enu|fre|ger|hun|ita|jpn|krn|nld|nor|plk|ptb|ptg|rus|spn|sve|tha|trk)    
&nbsp;&nbsp;&nbsp;&nbsp;• Hiermit kann die Sprache der Apprise Benachrichtigung mit dem Erfüllen einer Regel geändert werden.   

&nbsp;➜ `condition:`    
&nbsp;&nbsp;&nbsp;&nbsp;• wie viele Suchregeln erfüllt sein müssen, damit die Regel erfüllt wird    
&nbsp;&nbsp;&nbsp;&nbsp;• Syntax: `condition: VALUE`  (ein Leerzeichen zwischen Doppelpunkt & VALUE)    
&nbsp;&nbsp;&nbsp;&nbsp;• VALUE ist `all` / `any` / `none`    
&nbsp;&nbsp;&nbsp;&nbsp;• nur ein Schlüsselwort pro Regel (>`condition:`<)     

| condition | Beschreibung |
| -------- | -------- |
| `all`     | ➜ alle Suchregeln müssen erfüllt werden <br>Es werden so lange die Subrules geprüft, bis eine <u>NICHT</u> zutrifft. Ist das der Fall, wird die Prüfung der aktuellen Regel vorzeitig beendet. <br>Sind alle Subrules erfüllt, ist damit auch die Hauptregel erfüllt.| 
| `any`     | ➜ irgendeine Suchregel muss erfüllt sein <br>Es werden so lange die Subrules geprüft, bis <u>EINE</u> zutrifft. Ist das der Fall, wird die Prüfung vorzeitig beendet und die Hauptregel ist erfüllt.| 
| `none`     | ➜ keine Suchregel darf erfüllt sein  <br>Es werden so lange die Subrules geprüft, bis <u>EINE</u> erfüllt ist. In diesem Fall wird die Prüfung vorzeitig beendet und die Hauptregel ist damit <u>NICHT</u> erfüllt. <br>Werden alle Subrules <u>NICHT</u> erfüllt, so gilt die Hauptregel wiederum als erfüllt.| 
   

&nbsp;➜ `subrules:`    
&nbsp;&nbsp;&nbsp;&nbsp;• Danach werden die Suchregeln beschrieben (verändere nicht "subrules:")    
&nbsp;&nbsp;&nbsp;&nbsp;• Ein Suchregelblock besteht mindestens aus dem Schlüssel `- searchstring:`    
&nbsp;&nbsp;&nbsp;&nbsp;• eine unbegrenzte Anzahl von Suchregel-Blöcken kann kombiniert werden    

&nbsp;➜ `- searchstring:`    
&nbsp;&nbsp;&nbsp;&nbsp;• Syntax: `- searchstring: VALUE`    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;beginnt mit einem Bindestrich und einem Leerzeichen    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ein Leerzeichen zwischen Doppelpunkt & VALUE    
&nbsp;&nbsp;&nbsp;&nbsp;• VALUE ist eine Zeichenfolge, ein Suchbegriff oder RegEx    
&nbsp;&nbsp;&nbsp;&nbsp;• VALUE darf nicht leer sein    

&nbsp;➜ `searchtyp:`    
&nbsp;&nbsp;&nbsp;&nbsp;• Syntax: `searchtyp: VALUE`  (ein Leerzeichen zwischen Doppelpunkt & VALUE)    
&nbsp;&nbsp;&nbsp;&nbsp;• VALUE kann sein:    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`contains`, `does not contain`,             (irgendwo enthalten)    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`is`, `is not`                              (genaue Zeichenfolge)    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`starts with`, `does not starts with`,    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`ends with`, `does not ends with`,    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;wenn der Parameter fehlt, wird der Standardwert verwendet, (`contains`)    

&nbsp;➜ `isRegEx:`    
&nbsp;&nbsp;&nbsp;&nbsp;• definiert Suchbegriff als Text oder RegEx    
&nbsp;&nbsp;&nbsp;&nbsp;• Syntax: `isRegEx: VALUE`  (ein Leerzeichen zwischen Doppelpunkt & VALUE)    
&nbsp;&nbsp;&nbsp;&nbsp;• VALUE kann sein: `true` / `false`    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;wenn der Parameter fehlt, wird der Standardwert verwendet (`false`)    
     
&nbsp;➜ `multilineregex:`    
&nbsp;&nbsp;&nbsp;&nbsp;• optional      
&nbsp;&nbsp;&nbsp;&nbsp;• Syntax: `multilineregex: <VALUE>` (ein Leerzeichen zwischen Doppelpunkt & VALUE)    
&nbsp;&nbsp;&nbsp;&nbsp;• VALUE ist `true` / `false`     
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;wenn der Parameter fehlt, wird der Standardwert verwendet (`false`) 

&nbsp;➜ `source:`    
&nbsp;&nbsp;&nbsp;&nbsp;• Syntax: `source: VALUE`  (ein Leerzeichen zwischen Doppelpunkt & VALUE)    
&nbsp;&nbsp;&nbsp;&nbsp;• VALUE kann sein: `content` / `filename`    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;wenn der Parameter fehlt, wird der Standardwert verwendet (`content`)    

&nbsp;➜ `casesensitive:`    
&nbsp;&nbsp;&nbsp;&nbsp;• Syntax: `casesensitive: VALUE`  (ein Leerzeichen zwischen Doppelpunkt & VALUE)    
&nbsp;&nbsp;&nbsp;&nbsp;• VALUE kann sein: `true` / `false`    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;wenn der Parameter fehlt, wird der Standardwert verwendet (`false`)   



## Der YAML-Editor

Eine weitere Lösung um seine YAML-Dateien zu erstellen und bearbeiten, ist der `YAML-Editor`. Dieser basiert derzeit auf Excel und bietet neben Im- und Export verschiedenste Kopier- und Verschiebefunktionen, die Fehlereinflüsse durch falsche Formatierungen im Vergleich zur Text basierten Arbeitsweise wie oben beschrieben, ausschließen. Weiterhin können Regeln deaktiviert werden. Es erfolgt eine automatische Nummerierung uvm. Die Bearbeitung unserer YAML-Datei wird damit wesentlich komfortabler und userfreundlicher.

Die aktuellste Version des [YAML-Editor](https://struppix.com/54862326454/96441310/index.html).

<img src="https://raw.githubusercontent.com/geimist/synOCR/master/wiki_resources/2023_08_10_synOCR_wiki_struppix_06.png" width="800" /><br>


### Die Funktionen

Derzeit stehen im YAML-Editor folgende Funktionen zumeist per Menu zur Verfügung:<br>
• Im- und Export in jeweils 2 Varianten<br>
• Kommentarzeile für jede rule und subrule<br>
• rule / subrule hinzufügen, löschen, kopieren, verschieben<br>
• Nummerierung durchgehend, per Default automatisch<br>
• Alle Values per DropDown Menu verfügbar<br>
• Filterfunktion für alle Values<br>
• Regeln bzw. Regelblöcke de- / aktivieren<br>
• Spalten aus- und einblenden<br>



## Aufbau der YAML Datei / Reguläre Ausdrücke

In `synOCR` kann man mittels Regulärer Ausdrücke (kurz: **RegEx**) detaillierte Suchen in Dokumenten durchführen.

Wie bereits erwähnt erfolgt die Suchfunktion mittels `grep`. Dies schränkt den zur Verfügung stehenden Befehls- und den Syntaxumfang etwas ein.
Zum Einen stehen in grep nicht alle RegEx Parameter wie z.B. `\z \Z` zur Verfügung, bzw. werden ignoriert. Zum Zweiten wird mittels `grep` nur Zeilen basiert gesucht.
`grep` behandelt Ein- und Ausgabedaten als Sequenzen von Zeilen, die jeweils durch ein Null-Byte (das ASCII-Zeichen NUL) anstelle eines Zeilenumbruchs abgeschlossen werden. Mittels dem Parameter `grep -z`, der durch den Parameter `multilineregex: true` in der YAML Datei gesetzt wird, kann über mehrere Zeilen im Dokument gesucht werden.
(Leider führt dies manchmal dazu, das in den Logdateien Fehler ausgegeben werden, und dennoch die richtige Ausgabe erfolgt.)
    
<u>Beispiel:</u>   
>Rule is satisfied <br>
➜ search RegEx for tag ➜ warning: ./synOCR.sh: line 716: command substitution: ignored null byte in input
Rechnungsnummer_49464818
 
Eine Überprüfung des Suchergebnisses kann man selbst in der Kommandozeile durchführen und dies ist auch beim Erstellen der Regeln angeraten. Die RegEx Testseiten im Netz helfen bei einer ersten Überprüfung, geben aber oft nicht das exakte Ergebnis wieder, da sie eine andere Programmiersprache und damit Semantik verwenden. Stellt man in der GUI das Loglevel auf `2 (debug mode)`, so wird im Logordner eine Textdatei mit dem OCR-Text abgelegt (nachfolgend `Beispiel.txt` genannt). Zum Testen verwenden wir den Befehl `grep -Pzi "Regex Syntax" "Beispiel.txt"`.

<u>Beispiel:</u>    
`grep -Pzi "(?|(Versicherung\s*\S*))\s*\n*\K(?:\d*\s*\d*\s*\d*)" "Beispiel.txt"`

<span style="color: #5c82d9">   

<u>Erklärung der Parameter:</u>   
`-P` ➜ Perl-RegEx soll verwendet werden (Standard für RegEx in synOCR)   
`-z` ➜ Multiline-RegEx (siehe [oben](https://github.com/geimist/synOCR/wiki/03_YAML-(de)#regex-%C3%BCber-mehrere-zeilen-ab-v140) und [Tipps und Tricks](https://github.com/geimist/synOCR/wiki/03_YAML-(de)#tipps-und-tricks--allgemeine-erkl%C3%A4rungen-und-weitere-regeln))  
`-i` ➜ case-insensitive (Groß- Kleinschreibung wird ignoriert - Standard für RegEx in synOCR)   
    
</span>   

### Kategorisierung

Es wird empfohlen die Kategorien in Blöcke zu unterteilen. Hintergrund ist die `Reihenfolge` der `Suche` und `Benennung` der Dateien.
synOCR durchsucht Dokumente anhand der Regeln von hinten nach vorne. Die Benennung erfolgt von vorne nach hinten.
Deswegen unterteilen wir die Regeln exemplarisch in Blöcke.

> ⚠️ **Hinweis:**  <br>
Bei der Verwendung des YAML-Editors ist die Blockweise Nummerierung wie in der Tabelle gezeigt, nicht mehr notwendig.<br>
Dies wurde lediglich für die Text basierte Arbeitsweise vorgeschlagen, um freie Nummern beim Einfügen zusätzlicher Regeln zu haben,	und das erneute Durchnummerieren der nachfolgenden Regeln zu umgehen.<br>

 Regel
| Nummer      | Kategorie                 | Beispiele                                           |
| ----------- | ------------------------- | --------------------------------------------------- |
| 0-499       | Hauptkategorie            | Finanzamt, Bank XY, Landratsamt usw.                |
| 500-699     | Unterkategorie            | Versicherung usw.                                   |
| 700-799     | Allgemeine                | Leistungsabrechnung, Bescheid, Kontoauszug usw.     |
| 800-899     | Spezielle Abfragen        | Jahr, Auszugsnummer, Rechnungsnummer usw.           |
| 900-999     | Spezielle Einzelfälle     | usw.                                                |


Dadurch stellen wir sicher, dass die richtige Reihenfolge der gewünschten Benennung eingehalten wird.


<u>Beispiel:</u>    
>2023_02_28_Finanzamt_Steuerbescheid_2009<br>
2023_02_28_Deutsche_Bank_Kontoauszug_Mai_2023_Kontonummer_123<br>
2023_02_28_Auto_Mercedes_XX_XX123_Kundennummer_456_Rechnungsnummer_789<br>


Im Folgenden wollen wir mit diesen Schemata anhand einiger konkreter Beispiele den Aufbau erläutern. Dabei sind zum praktischen Bezug bei einigen Regeln Beispiele genannt, wo diese angewendet werden können / zutreffend sind.  <br>


### Einfache Regel - Hauptkategorie

Hier suchen wir nach oben genannten `Hauptschlagwörtern`, die uns die Zuordnung und Sortierung der Dateien ermöglichen.
Eine einfache Regel könnte folgendermaßen aussehen:
```
rule_001:
    tagname: Finanzamt
    targetfolder: /dokumente/Finanzamt
    condition: all
    subrules:
    - searchstring: Finanzamt
      searchtyp: contains
      isRegEx: false
      source: content
      casesensitive: false
```
Die einfache *Wortsuche* in der Haupt- und / oder Unterkategorie führt später mittels `targetfolder:`  zur Verschiebung der Dateien in die gewünschten Ablageordner.  <br>  

> ⚠️ **Hinweis:**  <br>
Bei Verwendung von `condition: any` mit mehreren `subrules` wird nur bis zur ersten Übereinstimmung geprüft.<br>
Bitte beachtet hierzu den Absatz `condition` weiter oben.<br>

```
rule_002:
    tagname: Auto
    condition: any
    subrules:
    - searchstring: Opel
      searchtyp: contains
      isRegEx: false
      source: content
      casesensitive: false
    - searchstring: Mitsubishi
      searchtyp: contains
      isRegEx: false
      source: content
      casesensitive: false
    - searchstring: Mercedes
      searchtyp: contains
      isRegEx: false
      source: content
      casesensitive: false
```


### Einfache Regel - Unterkategorie

In der folgenden Regel werden durch Ein- bzw. Ausschlüsse `searchtyp:` `contains` `is` `is not` Übereinstimmungen zu untergeordneten Regeln geprüft.
Hier steckt mit Sicherheit die größte Hürde und der meiste Aufwand. Umgehen lässt sich das leider nur durch viele spezielle auf den Einzelfall bezogene Regeln, siehe hierzu [Vorwort](https://github.com/geimist/synOCR/wiki/03_YAML-(de)#vorwort) und [Spezielle Abfragen](https://github.com/geimist/synOCR/wiki/03_YAML-(de)#regex-regel---spezielle-abfragen) / [Einzelfälle](https://github.com/geimist/synOCR/wiki/03_YAML-(de)#regex-regel---spezielle-einzelf%C3%A4lle)
.
```
rule_500:
    tagname: Mercedes
    targetfolder: /dokumente/Auto/Mercedes
    condition: all
    subrules:
    - searchstring: Mercedes
      searchtyp: is
      isRegEx: false
      source: content
      casesensitive: true
    - searchstring: Chrysler
      searchtyp: is not
      isRegEx: false
      source: content
      casesensitive: false
```

Die einfache *Wortsuche* führt ja später mittels `targetfolder:` zur Verschiebung der Dateien in die gewünschten Ablageordner. Es zeigt sich, dass die Verschiebung in der Unterkategorie tiefere Strukturen ermöglicht, wie im Beispiel rule_500 zu sehen. Dies kann natürlich in der Tiefe beliebig über weitere Unterkategorien ausgebaut werden.
    
```
rule_600:
    tagname: XX_XX123
    condition: any
    subrules:
    - searchstring: HB-XX123
      searchtyp: contains
      isRegEx: false
      source: content
      casesensitive: true
    - searchstring: HB-XX 123
      searchtyp: contains
      isRegEx: false
      source: content
      casesensitive: true
```
 
> ⚠️ **Hinweis:**  <br>
Man kann die Wortsuche auch mittels RegEx darstellen und ggf. sogar erweitern / verfeinern. Dabei empfehlen wir, den Suchausdruck in Klammern zu setzen, also nicht Suchausdruck, sondern `(Suchausdruck)`. Es wird somit eine `Capturing Group` gebildet. <br>
 
 
### RegEx Regel - Allgemeine Abfragen

💡 Update: 10.08.2023 <br>
```
rule_700:
    tagname: §tagname_RegEx
    tagname_RegEx: (?i)\S*(Konto)\S*
    condition: all
    subrules:
    - searchstring: \S*(Konto)\S*
      searchtyp: contains
      isRegEx: true
      source: content
      casesensitive: false
```
Gesucht wird variabler Kontoname ➜ Teilausdruck davor UND dahinter incl. "*Konto*" bis zum nächsten Leerzeichen

➜ Ausgabe Kontoauszug, Tagesgeldkonto usw.

<u>Beispiel:</u>   
```
(?i)           - InlineOption, setzt / erzwingt "Groß-/Kleinschreibung bei der Suche ignorieren"
(..)           - Suchausdruck
\S             - sucht alle Zeichen bis auf Leerzeichen
*              - kein oder n-mal
```
 
> ⚠️ **Hinweis:** Ob die Groß- und Kleinschreibung beachtet werden soll oder nicht, wird durch `casesensitive: true / false` definiert. Standard ist `false`, falls der Wert nicht gesetzt ist.<br>
Bei der Hauptregel muss die InlineOption (?i) gesetzt werden, wenn man `casesensitive: false` haben möchte, und weggelassen werden, wenn man `casesensitive: true` braucht. Siehe hierzu [InlineOptionen](https://github.com/geimist/synOCR/wiki/03_YAML-(de)#inlineoptionen) weiter unten.<br>
 
💡 Update: 10.08.2023 <br>
```
rule_710:
    tagname: §tagname_RegEx
    tagname_RegEx: (?i)\S*(Konto|Bescheid|Gebühr|usw)\S*
    condition: all
    subrules:
    - searchstring: \S*(Konto|Bescheid|Gebühr|usw)\S*
      searchtyp: contains
      isRegEx: true
      source: content
      casesensitive: false
```
Gesucht wird variabler XnameX ➜ Teilausdruck davor UND dahinter incl. "*name*" bis zum nächsten Leerzeichen

➜ Ausgabe Bescheid, Gebührenbescheid usw.

<u>Aufbau Beispiel:</u>    
```
(?i)           - InlineOption, setzt / erzwingt "Groß-/Kleinschreibung bei der Suche ignorieren"
(..|..|..)     - Suchausdrücke
|              - alternativ Zeichen / String
\S             - sucht alle Zeichen bis auf Leerzeichen
*              - kein oder n-mal
```
 
> ⚠️ **Hinweis:** <br>
Durch die Verwendung *variabler Suchausdrücke* dauert die Suche im Dokument länger. 
Weiterhin wird der Ein- bzw. Ausschluss ungewünschter Überschneidungen mit anderen Regeln komplexer.
Deshalb kann es durchaus sinnvoll sein, den Aufbau wie in rule_700 zu duplizieren.
Allerdings können unbekannte Teilausdrücke wie bspw. "*Gebühren*"bescheid sonst nicht automatisch ausgelesen werden.    
Somit hat die Form der Regel eine wichtige Bedeutung.<br>


### RegEx Regel - Spezielle Abfragen

💡 Update: 10.04.2023 <br>
```
rule_800:
    tagname: §tagname_RegEx
    tagname_RegEx: (?i)(?<=Rechnung|Auszug|bersicht).+\K(?:Januar|Februar|März|April|Mai|Juni|Juli|August|September|Oktober|November|Dezember)
    condition: all
    subrules:
    - searchstring: (?<=Rechnung|Auszug|bersicht).+\K(?:Januar|Februar|März|April|Mai|Juni|Juli|August|September|Oktober|November|Dezember)
      searchtyp: contains
      isRegEx: true
      source: content
      casesensitive: false
```
Gesucht wird Monat XYZ nach ...Rechnung|Auszug|Übersicht...

➜ Ausgabe Januar usw.

<u>Aufbau Beispiel:</u>    
```
(?i)           - InlineOption, setzt / erzwingt "Groß-/Kleinschreibung bei der Suche ignorieren"
(..|..|..)     - Suchausdrücke
?<=            - positive lookbehind, prüft Übereinstimmung und Position am Ende des Ausdrucks, Verwendung von Quantifiern nicht möglich
|              - alternativ Zeichen / String
.              - beliebiges Zeichen
+              - ein oder n-mal
\K             - Löschung bisherige Treffer
?:             - non capturing group, Verwendung von Quantifiern möglich, aber ohne ID
```
➜ Zutreffend bei: Banken (bspw. Barclays, Hypo), Povidern (bspw. Telekom, Freenet, Vodafone)


```
rule_801:
    tagname: §tagname_RegEx
    tagname_RegEx: (?i)(?<=Rechnung|Auszug|bersicht|Bescheid).+\K((?:19|20)\d{2})
    condition: all
    subrules:
    - searchstring: (?<=Rechnung|Auszug|ersicht|Bescheid).+\K((?:19|20)\d{2})
      searchtyp: contains
      isRegEx: true
      source: content
      casesensitive: false
```
Gesucht wird Jahr nach ...Rechnung|Auszug|Übersicht|Bescheid...

➜ Ausgabe 2009

<u>Aufbau Beispiel:</u>    
```
(?i)           - InlineOption, setzt / erzwingt "Groß-/Kleinschreibung bei der Suche ignorieren"
(..|..|..)     - Suchausdrücke
?<=            - positive lookbehind, prüft Übereinstimmung und Position am Ende des Ausdrucks, Verwendung von Quantifiern nicht möglich
.              - beliebiges Zeichen
+              - ein oder n-mal
\K             - Löschung bisherige Treffer
?:             - non capturing group, Verwendung von Quantifiern möglich, aber ohne ID
\d             - Zahl
{}             - Quantifier, bsp. {2} =2x, {0,5} =kein bis 5x
```
➜ Zutreffend bei: Banken (bspw. Barclays, Hypo), Providern (bspw. Telekom, Freenet, Vodafone), Ämtern, Behörden (bspw. Finanzamt), Energieversorgern (bspw. E.on, Stadtwerken)


💡 Update: 10.08.2023 <br>
```
rule_802:
    tagname: Rechnungsnummer_§tagname_RegEx
    tagname_RegEx: (?i)(?|(Rechnung\D*([N|n]um\S+|Nr[\.\-\:\;\/\|\ ]*)|(RE[\.\-\:\;\/\|\ ]*NR)\S*)\s+?\K(\S*[\.\-\:\;\/\|\ ]*\d)+)+\b
    multilineregex: true
    condition: all
    subrules:
    - searchstring: (?|(Rechnung\D*([N|n]um\S+|Nr[\.\-\:\;\/\|\ ]*)|(RE[\.\-\:\;\/\|\ ]*NR)\S*)\s+?\K(\S*[\.\-\:\;\/\|\ ]*\d)+)+\b
      searchtyp: contains
      isRegEx: true
      multilineregex: true
      source: content
      casesensitive: false
```
Gesucht wird 12345 nach ...Rechnungsnummer...

➜ Ausgabe bspw. Rechnungsnummer_D65465 564654

<u>Aufbau Beispiel:</u>    
```
(?i)           - InlineOption, setzt / erzwingt "Groß-/Kleinschreibung bei der Suche ignorieren"
(..|..|..)     - Suchausdrücke
[\.\...]       - Zeichen, Klassenschreibweise
|              - alternativ Zeichen / String
\S             - sucht alle Zeichen bis auf Leerzeichen
*              - kein oder n-mal
?              - so wenige wie möglich
.              - beliebiges Zeichen
+              - ein oder n-mal
\K             = Löschung bisherige Treffer
\b             - Wortgrenze
```
 
> ⚠️ **Hinweis:** <br>
Suchreihenfolge stoppt hinter letzter Zahl an nächsten unbekannten Buchstaben / Wort / Zeilenumbruch und ignoriert dahinter stehendes Leerzeichen, springt aber zur nächsten nachfolgenden Nummer / Zahl wenn folgend, da Suchmuster nicht bekannt.<br>
 
```
(?i)                = InlineOption "Groß-/Kleinschreibung bei der Suche ignorieren"
(Rechnungsnummer)   = Suchausdruck
\D*                 = beliebiges Zeichen außer Zahl, keinmal oder beliebig oft vorhanden
\S+                 = beliebiges Zeichen außer Leerzeichen, einmal oder beliebig oft vorhanden
[\.\-\:\;\/\|\ ]    = genau dieses Zeichen .-:;/| und Leerzeichen, Klassenschreibweise
\S*                 = beliebiges Zeichen außer Leerzeichen, keinmal oder beliebig oft vorhanden
\s+?                = Leerzeichen einmal oder beliebig oft vorhanden, jedoch so wenige wie möglich
\K                  = Löschung bisheriger Treffer
\s*?                = Leerzeichen egal ob vorhanden oder nicht, jedoch so wenige wie möglich
\d+                 = Zahl ein oder n-mal
(..)+               = Wiederholung des Ausdrucks in der Klammer, ein oder n-mal
\b                  = Wortgrenze
```
➜ Zutreffend überall
 
> ⚠️ **Hinweis:** <br>
Dieser Aufwand im Suchstring wurde hier betrieben, um nicht gewünschte Suchergebnisse wie zB. Rechnungsdatum, Rechnungsperiode oder Rechnungszeitraum auszuschließen, auch wenn dadurch das Durchsuchen der Dokumente länger dauert.<br>
 
 
```
rule_803:
    tagname: Kundennummer_§tagname_RegEx
    tagname_RegEx: (?i)(?|(Kunden(\D*[N|n]um\S+|[\.\-\:\;\s]*Nr))\S*)\s+?\K(\S*\s*?(\d+\S*))+\b
    condition: all
    subrules:
    - searchstring: (?|(Kunden(\D*[N|n]um\S+|[\.\-\:\;\s]*Nr))\S*)\s+?\K(\S*\s*?(\d+\S*))+\b
      searchtyp: contains
      isRegEx: true
      source: content
      casesensitive: false
```
> analog zu rule_802

Gesucht wird 12345 nach ...Kundennummer...

➜ Ausgabe bspw. Kundennummer_X 204 885 55 22

➜ Zutreffend bei: Banken (bspw. Barclays, Hypo), Povidern (bspw. Telekom, Freenet, Vodafone), Händlern, Verkäufern, Dienstleistern, Handwerkern


```
rule_804:
    tagname: Kontonummer_§tagname_RegEx
    tagname_RegEx: (?i)(?|(Konto(\D*[N|n]um\S+|[\.\-\:\;\s]*Nr))\S*)\s+?\K(\S*\s*?(\d+\S*))+\b
    condition: all
    subrules:
    - searchstring: (?|(Konto(\D*[N|n]um\S+|[\.\-\:\;\s]*Nr))\S*)\s+?\K(\S*\s*?(\d+\S*))+\b
      searchtyp: contains
      isRegEx: true
      source: content
      casesensitive: false
```
> analog zu rule_802

Gesucht wird 12345 nach ...Kontonummer...

➜ Ausgabe bspw. Kontonummer_DE35 1220 1220 1220 11

➜ Zutreffend überall
 
> ⚠️ **Hinweis:** <br>
Es werden natürlich leider auch alle Kontonummern am Ende der Seiten gefunden, wenn nicht im Text "*Kontonummer*" gefunden wird. Diese können dann nur mit z.B. `searchtyp: is not` siehe Bsp. Rule_500 ausgeschlossen werden.<br>
 

```
rule_805:
    tagname: Versicherungsnummer_§tagname_RegEx
    tagname_RegEx: (?i)(?|(Versicherung(\D*[N|n]um\S+|[\.\-\:\;\s]*Nr))\S*)\s+?\K(\S*\s*?(\d+\S*))+\b
    condition: all
    subrules:
    - searchstring: (?|(Versicherung(\D*[N|n]um\S+|[\.\-\:\;\s]*Nr))\S*)\s+?\K(\S*\s*?(\d+\S*))+\b
      searchtyp: contains
      isRegEx: true
      source: content
      casesensitive: false
```
> analog zu rule_802

Gesucht wird 12345 nach ...Versicherungsnummer...

➜ Ausgabe zum bspw. Versicherungsnummer_45531 453 W

➜ Zutreffend überall


💡 Update: 18.04.2023 <br>
```
rule_806:
    tagname: Kontoauszug_§tagname_RegEx
    tagname_RegEx: (?i)(?|(.*?((Auszug\S{0,2})|(Finanzreport\S{0,2}))\s*(([N|n]um\S*|Nr[\.\-\:\;\/\|\s]{0,3})|(RE[\.\-\:\;\/\|\s]NR)\S*)*)\s+?)\K(?:\d{2})\b(?=\s)
    condition: all
    subrules:
    - searchstring: (?|(.*?((Auszug\S{0,2})|(Finanzreport\S{0,2}))\s*(([N|n]um\S*|Nr[\.\-\:\;\/\|\s]{0,3})|(RE[\.\-\:\;\/\|\s]NR)\S*)*)\s+?)\K(?:\d{2})\b(?=\s)
      searchtyp: contains
      isRegEx: true
      source: content
      casesensitive: false
```
Gesucht wird 12 nach ...Kontoauszug... zweistellige Variante

➜ Ausgabe bspw. Kontoauszug_12

<u>Aufbau Beispiel:</u>    
```
(?i)           - InlineOption, setzt / erzwingt "Groß-/Kleinschreibung bei der Suche ignorieren"
(..)           - Suchausdruck
?<=            - positive lookbehind, prüft Übereinstimmung und Position am Ende des Ausdrucks, Verwendung von Quantifiern nicht möglich
\D             - Zeichen alle ausser Zahlen
{}             - Quantifier, {1,} entspricht +, einmal bis n-mal
\K             - Löschung bisheriger Treffer
?:             - non capturing group, Verwendung von Quantifiern möglich, aber ohne ID
\d             - Zahl
{2}            - Quantifier, genau 2-mal
\b             - Wortgrenze
```
➜ Zutreffend bei: Banken (bspw. Barclays, Hypo)
 
> ⚠️ **Hinweis:**  <br>
Möchtet Ihr zur gleichen Formatierung die einstellige Variante darstellen, erfolgt dies durch `0§tagname_RegEx` und `\d{1}`.<br>
 

### RegEx Regel - Spezielle Einzelfälle

Da spezielle Regeln zumeist Fälle erfassen sollen, die mit den zuvor genannten Regeln nicht identifiziert werden können, bleibt in diesen Fällen nur der Weg, sich ganz eindeutige Suchbegriffe heraus zu filtern.
Letztlich sind diese Regeln nicht oder nur sehr selten für andere Suchen einsetzbar, sodass wir es hier bei einem vielleicht wieder verwertbaren Beispiel belassen wollen.

💡 Update: 10.08.2023 <br>
```
rule_901:
    tagname: Versicherungsnummer_§tagname_RegEx
    tagname_RegEx: (?i)(\d{3}\s*\/\s*\d{5,7}\s*\S*\s*(U|X|Y|V|W)(\s*\S*\s*\d{2})?)
    condition: all
    subrules:
    - searchstring: (\d{3}\s*\/\s*\d{5,7}\s*\S*\s*(U|X|Y|V|W)(\s*\S*\s*\d{2})?)
      searchtyp: contains
      isRegEx: true
    - searchstring: www.HUK24.de
      searchtyp: contains
      isRegEx: false
      source: content
      casesensitive: false
    - searchstring: HUK24
      searchtyp: contains
      isRegEx: false
      source: content
      casesensitive: false
```
Gesucht wird 760/012345-Y-99

➜ Ausgabe Versicherungsnummer_760 012345-Y-99

➜ Zutreffend HUK24



## Tipps und Tricks – allgemeine Erklärungen und weitere Regeln

Für alle die sich mit dem Thema weiter auseinandersetzen wollen, sei **[diese Seite empfohlen](https://learn.microsoft.com/de-de/dotnet/standard/base-types/regular-expression-language-quick-reference)**.

Hier wird das Thema sehr verständlich erklärt, wobei auch hier die Beispiele oft zu abstrakt sind. Weiterhin ist immer zu beachten, dass nicht alle Variablen / Ausdrücke mit `grep -P` verfügbar sind und der Syntax manchmal nicht gleich ist, wie zuvor bereits erwähnt.


### Allgemeine Erklärungen zu RegEx

Im Grundsatz dienen Reguläre Ausdrücke zum Identifizieren / Suchen von Zeichenmustern in Textdateien.
Da das Thema als solches sehr komplex ist, sei hierzu auf die vielen Übersichten und Erläuterungen im Netz verwiesen.

Wir wollen nur kurz auf ein paar grundsätzliche, unserer Meinung nach wichtige Themen eingehen.


### Gruppierungskonstrukte

Gruppierungskonstrukte dienen der Erfassung von Zeichenketten und deren Ausgabe, Verwendung und Lokalisierung im Dokument.
Die einfachste Gruppe wird so dargestellt (...). Der hierin enthaltene Suchausdruck wird ausgegeben und erhält eine Gruppennummer. Eine Benennung per Gruppenname ist ebenfalls möglich.

Weitere Gruppierungskonstrukte sind ua.<br>
positive Lookahead-Assertion (?=<br>
negative Lookahead-Assertion (?!<br>
positive Lookbehind-Assterion (?<=<br>
negative Lookbehind-Assertion (?<!<br>

Damit ist es möglich zB. `vor, hinter, ab, bis` der Position der Übereinstimmung zu suchen. Aber auch `bis auf` und `nur mit` ist natürlich möglich.

<u> Beispiel:</u>
Anhand von `cats, dogs and some mice` einem viel verwendeten Beispiel lässt sich das schön verdeutlichen.

| Syntax                   |                       | Ausgabe                           |
| ------------------------ | --------------------- | --------------------------------- |
| `\b\w+\b(?!.+and.+)`     | ergibt                | `some` `mice`                     |
| `\b\w+\b(?=.+and.+)`     | ergibt                | `cats` `dogs`                     |
| `\b\w+\b(?:.+and.+)`     | ergibt                | `cats, dogs and some mice`        |
| `\b\w+\b(?!and)`         | ergibt hingegen       | `cats` `dogs` `and` `some` `mice` |
| `\b\w+\b(?<=and)`        | ergibt hingegen       | `and`                             |
| `(?=and)\b\w+\b`         | ergibt hingegen       | `and`                             |

Die Ergebnisse ohne Treffer wurden nicht aufgeführt.
Das soll eigentlich nur zeigen, dass das Ergebnis einer Suche nach einem unbekannten Suchmuster stark abhängig vom Gruppenkonstrukt und dem Suchmuster / Suchausdruck ist.

<u> Hier ein praktisches Beispiel:</u>
In einer Rechnung von eprimo sollen Kundennummer und Rechnungsnummer gesucht werden. Der Suchausdruck und das Suchmuster sehen derart aus und sind bekannt.
```
Kundennummer:
12345678 bei Rückfragen bitte angeben
Rechnungsnummer:
123456789123 bei Rückfragen bitte angeben
```
Mittels<br>
`((?:\d{8})+)(?!bei Rückfragen bitte angeben)` und<br>
`((?:\d{12})+)(?!bei Rückfragen bitte angeben)`<br>
wird vor dem bekannten Suchausdruck das Suchmuster explizit mit `\d{8}` bzw. `\d{12}` angegeben.<br>
Die Ausgabe ist wie zu erwarten `12345678` bzw. `123456789123`<br>

Verwenden wir nun aber unsere allgemeinen RegEX aus den Beispielen rule_802 und rule_803<br>
`(?|(Kunden(\D*[N|n]um\S+|[\.\-\:\;\s]*Nr))\S*)\s+?\K(\S*\s*?(\d+\S*))+\b`<br>
`(?i)(?|(Rechnung\D*([N|n]um\S+|Nr[\.\-\:\;\/\|\ ]*)|(RE[\.\-\:\;\/\|\ ]*NR)\S*)\s+?\K(\S*[\.\-\:\;\/\|\ ]*\d)+)+\b`<br>
wird die gleiche und korrekte Ausgabe erzielt.<br>

Man kann also sehen, dass bei richtigem Einsatz, allgemeine RegEx bzw. spezielle Abfragen die speziellen Einzelfall Regeln zumeist ersetzen können und unnötig machen.


### Alternierungskonstrukte - Ja - Nein Bedingungen

Im diesem Absatz möchten wir uns einem besonderen Fall widmen, Eure Regeln durch beliebige Varianten von "Kann" Bedingungen noch komplexer zu gestalten, und in einer Regel mehrere Abfragen einzubauen, wie letztlich bereits per einfachem Suchbegriff oben schon erläutert.
 
> ⚠️ **Hinweis:**  <br>
Bitte beachtet, die Hinweise oben zur Erfüllung der `conditions`. <br>
Bei der Prüfung einer Regel werden alle `subrules` geprüft. Bei Erfüllung der ersten subrule wird die nächste subrule überprüft usw.. Erfüllt eine subrule die Bedingung nicht, ist die Regel nicht erfüllt. <br>
 
Da mittels `searchstring:` in der subrule die eigentliche Überprüfung der Regel stattfindet, und sich mit dem `tagname:` letztlich beliebige Namen für die Benennung Euere Dokumente vergeben lassen, kann man aber mit `tagname_RegEx:` auch differierende Ergebnisse zum `searchstring:` einbauen.

<u>Hier ein Beispiel:</u>
```
rule_950:
    tagname: §tagname_RegEx
    tagname_RegEx: (?i)(?<Vorgangsnummer>\D\d{4}\s\d{4})
    condition: all
    subrules:
    - searchstring: (?:\w+\s(?<Name>(Meier|Lehmann|Heinz|Kunz)))
      searchtyp: is
      isRegEx: true
    - searchstring: \b(?<VAR_A>(20[2-9]{1}[2-9]{1}|20[3-9]{1}[0-9]{1}))|(?<VAR_B>(19\d{2}|20\d[0-1]))\b(?=(\g<VAR_A>))
      searchtyp: is
      isRegEx: true
```
Grundsätzlich gilt bei diesem Beispiel für den Namen. Es gilt immer der erste Treffer wenn übereinstimmend.
Wir suchen also erst nach dem Namen und dann überprüfen wir, ob das Dokument aus dem Jahr 2022-2023 stammt. Dokumente vor 2022 werden mit nein ausgewertet, weil nur VAR_A  mittels `(\g<VAR_A>)` ausgewertet wird.

<u>Hier das LOG auszugsweise:</u>
```
                  ➜ RegEx for tag:    (?i)(?<Vorgangsnummer>\D{1}\d{4}\s\d{4})
                      [Subrule]:
                      >>> search for:      (?:\w+\s(?<Name>(Meier|Lehmann|Heinz|Kunz)))
                          ➜ Subrule matched
                      >>> search for:      \b(?<VAR_A>(20[2-9]{1}[2-9]{1}|20[3-9]{1}[0-9]{1}))|(?<VAR_B>(19\d{2}|20\d[0-1]))\b(?=(\g<VAR_A>))
                          ➜ Subrule matched
                          >>> Rule is satisfied
                              ➜ search RegEx for tag ➜ D1234 1234

                rename tag is: "_D1234 1234"
```
Mit dieser Variante können verschiedene unbekannte und alternierende Suchkonzepte verwirklicht werden. Leider ist es derzeit nicht möglich, mehrere verschiedene Ergebnisse in die Benennung einfließen lassen zu können.

Nur VAR_B abzufragen ist zB. mit
```
\b(?=(?<VAR_A>(20[2-9]{1}[2-9]{1}|20[3-9]{1}[0-9]{1}))|(?<VAR_B>(19\d{2}|20\d[0-1])))((\k<VAR_B>))
```
möglich.


Ein weiteres Beispiel zeigt, dass man aber auch in einfache Regeln alternative Suchbegriffe integrieren kann, um so recht einfach die Anzahl der Regeln zu reduzieren.

<u>Hier ein Beispiel:</u>
```
rule_330:
    tagname: Cortal_Consorsbank_§tagname_RegEx
    targetfolder: /volume1/Cortal_Consors
    tagname_RegEx: (?i)(Tagesgeldkonto|Verrechnungskonto|Jahressteuerbescheinigung|Information|Monatsreport|Wertpapierdepotauszug|Jahresdepotauszug|Quartalsdepotauszug|Gesamtkostenübersicht)
    condition: all
    subrules:
    - searchstring: (Tagesgeldkonto|Verrechnungskonto|Jahressteuerbescheinigung|Information|Monatsreport|Wertpapierdepotauszug|Jahresdepotauszug|Quartalsdepotauszug|Gesamtkostenübersicht)
      searchtyp: contains
      isRegEx: true
      multilineregex: false
    - searchstring: Consors
      searchtyp: contains
      isRegEx: false
      source: content
      casesensitive: false
```
Hier werden verschiedene Suchbegriffe direkt verwendet, um letztendlich in einer Regel einen vollständigen tag zu generieren. Dabei werden alle nötigen Suchwörter der zugehörigen Dokumente in einer Regel zusammengefasst. Wichtig ist die Reihenfolge, da immer der erste gefundene Treffer ausgegeben wird.


### Absender mittels Adresse identifizieren / Suchausschluß von Begriffen

Dieser Absatz befasst sich mit der Suche der Absenderadresse. Die Verwendung einer solchen Regel ist äußerst flexibel einsetzbar.
In unserem Fall wird zusätzlich die eigene Adresse, also um genau zu sein, der eigene Name mit abgefragt, um die eigene Adresse auszuschließen bzw. nicht zu erfassen.


💡 Update: 10.08.2023 <br>
> ⚠️ **Hinweis:**  <br>
Die Regel funktioniert seit neuestem Stand nicht mehr als MultilineRegEx auf der SYN mittels grep. Als normale RegEx hingegen schon. Damit ist sie aber nur auf die Suche der kompletten Adresse in einer Zeile begrenzt. Bitte beachten.<br>


💡 Update: 17.04.2023 <br>
<u>Hier erst einmal die Regel selbst:</u> 
```
rule_951:
    tagname: §tagname_RegEx
    tagname_RegEx: (?i)(?=^([^1]*(1([^2]|$)|12([^3]|$)|123([^4]|$)|1234([^5]|$)|12345([^6]|$)(123456([^L])|$))?)*$)^(?>(^([a-z0-9\-\p{L}]+?[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[a-z0-9\-\p{L}]+?[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[a-z0-9\-\p{L}]*[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[a-z0-9\-\p{L}]+)))\b\N*?\b(?=\W{1,}[a-z\p{L}]*[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,2}[a-z0-9\p{L}]*[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,2}[a-z\p{L}]+[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{1,3}\d{0,4}[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}\d{0,4}[a-z\p{L}]{0,2}\b\R*\b[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[a-z\p{L}]{0,2}[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}\d{5}[\.\,\-\:\;\•\|\&\/*\!\ ]{0,3}[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[a-z\p{L}]*[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[a-z\p{L}]+)\b
    condition: all
    subrules:
    - searchstring: (?=^([^1]*(1([^2]|$)|12([^3]|$)|123([^4]|$)|1234([^5]|$)|12345([^6]|$)(123456([^L])|$))?)*$)^(?>(^([a-z0-9\-\p{L}]+?[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[a-z0-9\-\p{L}]+?[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[a-z0-9\-\p{L}]*[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[a-z0-9\-\p{L}]+)))\b\N*?\b(?=\W{1,}[a-z\p{L}]*[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,2}[a-z0-9\p{L}]*[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,2}[a-z\p{L}]+[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{1,3}\d{0,4}[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}\d{0,4}[a-z\p{L}]{0,2}\b\R*\b[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[a-z\p{L}]{0,2}[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}\d{5}[\.\,\-\:\;\•\|\&\/*\!\ ]{0,3}[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[a-z\p{L}]*[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[a-z\p{L}]+)\b
      searchtyp: is
      isRegEx: true
```
Gesucht wird Name / Absender
 
➜ Ausgabe Name / Absender

➜ Zutreffend überall
 
Nicht gleich erschrecken, denn sie ist zugegeben etwas länger geworden aber dennoch ein Highlight. 
 
<u>Wonach suchen wir:</u><br>
Gesucht werden alle deutschen Adressen nach dem Schema `Absender Straße Nummer Postleitzahl Wohnort`. Dabei werden diverse Trenn- Sonderzeichen, Adresszusätze, Postfach, einzeilig oder mehrzeilig usw. erkannt.
  
<u>Hier einige Beispiele:</u>
```
Firma GmbH
Postfach 123456
D 66740 Saarlouis

Helmut Lottes
Lange-Bonner-Strasse 203H
DE 40000 Düsseldorf

Gerhard Müller • Am Teich 11 • 12345 • Hohen • Eichen

Genial AG Postfach 1460 05872 Bonn

Total Versicherung AG * 14329 Berlin
```
 
<u>Was mag / kann die Regel nicht:</u><br>
Adressen über mehr als 3 Zeilen außer Leerzeilen.<br>
 
> ⚠️ **Hinweis:**  <br>
Die Regel muss einem der oben genannten Schemata entsprechen. Dabei ist die Position der Adresse auf dem Dokument allerdings egal. Weiterhin muss das Schema zusammenhängend auf dem Dokument zu finden sein. <br>
 
<u>Aufbau Beispiel:</u>    
Wir suchen ausgehend von rechts nach links<br>
Wohnort inclusive Postleitzahl und ggf. Länderkennung<br>
`\b[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[a-z\p{L}]{0,2}[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}\d{5}[\.\,\-\:\;\•\|\&\/*\!\ ]{0,3}[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[a-z\p{L}]*[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[a-z\p{L}]+)\b`<br>
Hausnummer / Postfachnummer / Adresszusatz<br>
`[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{1,3}\d{0,4}[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}\d{0,4}[a-z\p{L}]{0,2}\b`<br>
Straßenname<br>
`\b(?=\W{1,}[a-z\p{L}]*[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,2}[a-z0-9\p{L}]*[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,2}[a-z\p{L}]+`<br>
Name / Absender<br>
`^(?>(^([a-z0-9\-\p{L}]+?[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[a-z0-9\-\p{L}]+?[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[a-z0-9\-\p{L}]*[\.\,\-\:\;\•\|\&\/*\!\(\)\ ]{0,3}[a-z0-9\-\p{L}]+)))\b`<br>
Ausschluss der eigenen oder frei gewählter Adressen, wird nicht gesucht / übersprungen, wenn der entsprechende Name beinhaltet ist<br>
`(?=^([^1]*(1([^2]|$)|12([^3]|$)|123([^4]|$)|1234([^5]|$)|12345([^6]|$)(123456([^L])|$))?)*$)`<br>
 
> ⚠️ **Hinweis:**  <br>
Bitte beachten, dass die einzelnen Abschnitte oben nur "wie oben zusammengesetzt" eine definierte Regel ergeben. <br>
 
<u>Zum Ausfüllen des eigenen Namens in der Regel:</u><br>
Bitte tragt den Nachnamen wie folgt ein <br>
`^([^1]*(1([^2]|$)|12([^3]|$)|123([^4]|$)|1234([^5]|$)|12345([^6]|$)(123456([^L])|$))?)*$`<br>
Buchstabe 1 des Nachnamens usw.. "L" ist der letzte Buchstabe. <br>
Braucht Ihr mehr Buchstaben dann immer diesen Block <br>
`|12345([^6]|$)`<br>
wieder hinzukopieren und entsprechend ändern. <br>
Beispiel: <br>
`^([^1]*(1([^2]|$)|12([^3]|$)|123([^4]|$)|1234([^5]|$)|12345([^6]|$)|123456([^7]|$)|1234567([^8]|$)(12345678([^L])|$))?)*$`<br>
Damit stellen wir sicher, das unser eigener Name bei der Suche ignoriert wird.<br>
  
Normalerweise ist per Programmvoreinstellung die `Abarbeitung` der `RegEx` von `links nach rechts` vorgesehen. Außerdem erfolgt die Abarbeitung der Regel dabei idealerweise einem linearen Muster.<br>
In unserer RegEx aus diesem Beispiel handelt es sich allerdings um ein "Rückverfolgungskonstrukt", welches nicht linear abgearbeitet werden kann.<br>
Dadurch können derarte Konstrukte, welche die Übereinstimmung quasi "rückwärts" und nicht linear prüfen können, meist sehr System lastig sein.<br>  
> ⚠️ **Hinweis:**  <br>
Hierzu sei auf den weiter unten folgenden Absätze zu [Quantifier](https://github.com/geimist/synOCR/wiki/03_YAML-(de)#quantifier) und [Performance](https://github.com/geimist/synOCR/wiki/03_YAML-(de)#performance--einflussm%C3%B6glichkeiten) verwiesen. <br>
 
 
### Quantifier 
 
Quantifier dienen dazu anzugeben, wie oft das Vorkommen eines Zeichens, Gruppe oder Zeichenklasse überprüft werden soll.
Letztlich sind sie der Schlüssel zur einer funktionierenden "Regelkette", die genau das Ergebnis sucht, oder eben auch verschiedene Varianten des Ergebnisses zulässt.
 
Auf die verschiedenen Quantifier soll hier nicht eingegangen werden. Jedoch erwähnenswert erscheinen zwei Punkte bei deren Verwendung.
 
<u>greedy - gierig /// lazy - faul</u> <br>
Grundsätzlich sind alle Quantifier gierig, und versuchen so viele Übereinstimmungen wie möglich zu finden.
Durch ein zusätzliches ? hinter dem Quantifier wird bewirkt, dass die Engine so wenige Übereinstimmungen wie möglich sucht.
 
<u>Verschachtelungen von Quantifiern</u> <br>
Verschachtelungen wie zB. (\d+)* erlauben es uns erst komplexe RegEx zu erstellen, erhöhen aber auch die Vergleiche der Engine bei der Suche nach Übereinstimmungen.
 
> ⚠️ **Hinweis:**  <br>
Hierzu sei auf die folgenden Absatz zu [Performance](https://github.com/geimist/synOCR/wiki/03_YAML-(de)#performance--einflussm%C3%B6glichkeiten) verwiesen. <br>
 
 
### Performance / Einflussmöglichkeiten
 
Grundsätzlich sei unterstellt, dass umso mehr Regeln zum Einsatz kommen und umso komplexer die RegEx sind, unser System stärker belastet wird.
Beim Erstellen von RegEx sollte man deshalb immer die Performance unser DS im Auge behalten.
 
Bei Erstellung und Probe der Funktionsweise unter https://regex101.com/ <br> zur Suche nach Übereinstimmungen, bekommt man abhängig vom zu durchsuchenden Text die Anzahl der erforderlichen Schritte angezeigt.
 

In diesem Bild zu sehen, sind die Schritte und Zeit, die bei Regel 951 siehe oben mit 10 Suchmustern an einem Kontrolltext benötigt werden. Diese Werte sind natürlich abhängig vom zu durchsuchenden Text und schwanken deutlich.
Jedoch lässt sich so die RegEx optimieren, und die Belastung der DS reduzieren. <br>

<img src="https://raw.githubusercontent.com/geimist/synOCR/master/wiki_resources/2023_03_14_synOCR_wiki_struppix_01.png" width="200" /> <br>
<img src="https://raw.githubusercontent.com/geimist/synOCR/master/wiki_resources/2023_03_14_synOCR_wiki_struppix_03.png" width="700" /> <br>

Mit dem Debugger kann man sich jeden Treffer mit dem Player anschauen, um bspw. den nicht linearen Ablauf zu verstehen und zu optimieren.<br>
<br> 
 
<u>Folgende Elemente und Konstrukte verschlechtern die Performance bspw.:</u> <br>
* Rückverfolgungskonstrukte<br>
* verschachtelte Quantifier<br>
 
<u>Diese Elemente und Konstrukte verbessern die Performance bspw.:</u> <br>
* Alternierungskonstrukte `|`<br>
* Atomische Gruppen `?>`<br>
* Lookahead `?=`, `?!`<br>
* Loockbehind `?<`, `?<!`<br>
* Begrenzungen, wie Wortgrenzen `\b`, Zeilenanfang `^`,`\A`, Zeilenende `\Z`, und natürlich sinnvolle Gruppierungen.<br>
 
Die letzten Bilder zeigen wieder Regel 951 nach diversen Optimierungen mit sogar 30 Suchmustern im Kontrolltext.
 
<img src="https://raw.githubusercontent.com/geimist/synOCR/master/wiki_resources/2023_04_17_synOCR_wiki_struppix_05.png" width="180" /><br>
<img src="https://raw.githubusercontent.com/geimist/synOCR/master/wiki_resources/2023_04_17_synOCR_wiki_struppix_04.png" width="700" /><br>
 

 
### MultiRegEx unter synOCR
 
Bei synOCR ab Version 1.4.0 ist MultiRegEx am Start. Hierzu bedarf es einiger Erklärungen.
 
MultiRegEx bedeutet nicht, dass heute die Suche und die Ausgabe der Treffer nicht im gesamten Dokument möglich ist. Bisher werden bei `RegEx` alle Treffer gesucht, aber nur der `erste Treffer ausgegeben`. Bei `MultiRegEx` können `alle Treffer ausgegeben` werden.
  
Setzt man nun den Schalter `multilineregex: true` in der `Hauptregel`, werden `alle Treffer ausgegeben`.
 
> ⚠️ **Hinweis:**  <br>
Die Ausgabe der Treffer ist oft nicht vollständig und logisch. Bitte prüft vor dem Einsatz Eure RegEx in der Konsole, wie oben beschrieben. <br> 
 
 
### InlineOptionen
 
Es gibt zwei Arten um die Ausführung die  von Regulären Ausdrücken zu steuern.
Im Normalfall wird die Steuerung durch Parameter beim Programmaufruf definiert. Man kann aber zusätzlich durch sogenannte `InlineOptionen` die Steuerung direkt in der Befehlszeile von regex durchführen.
 
<u>Die RegEx in der Perl-Syntax zur Verfügung stehenden InlineOptionen sind:</u><br>
* `i` - IgnoreCase <br>
* `m` - Multiline <br>
* `s` - Singleline <br>
* `x` - IgnorePatternWhitespace <br>
 
> ⚠️ **Hinweis:**  <br>
`IgnoreCase` muss in der Hauptregel gesetzt werden, wenn man es verwenden will. Hierzu bietet synOCR derzeit noch keinen "Schalter" wie in subrules. <br>
`Singleline` bewirkt, dass die Eingabezeichenfolge als eine einzige Zeile behandelt wird. Diese Option ist bei synOCR derzeit noch nicht verfügbar. <br>
`IgnorePatternWhitespace` bewirkt lediglich das Ignorieren der Leerzeichen im Syntax der RegEx, jedoch nicht in der Eingabezeichenfolge selbst. <br>
 
Das Setzen der Option erfolgt mit `(?imnsx)`, das Deaktivieren mittels `(?-imnsx)`.



## Schlusswort

Dieser kleine Abriss ist natürlich nur ein Bruchteil dessen, was die Regulären Ausdrücke an Möglichkeiten bieten, und soll immer weiter erweitert werden.

Bitte besucht deshalb auch die Foren Beiträge im [www.synology-forum.de](https://www.synology-forum.de/) und unseren [![YouTube Kanal](https://www.struppix.com/564646646/syn_forum_signatur/Synology_Forum_Signatur_synOCR_YT_96_32.png)](https://www.youtube.com/channel/UCGvUyVaALmUbiKI28e4Zxpg)
 Kanal <br>

**[synOCR - GUI für OCRmyPDF](https://www.synology-forum.de/threads/synocr-gui-fuer-ocrmypdf.99647/unread)**  <br>
**[synOCR - Aufbau einer YAML Datei - Verwendung Regulärer Ausdrücke](https://www.synology-forum.de/threads/synocr-aufbau-einer-yaml-datei-verwendung-regulaerer-ausdruecke.126045/)** <br>


Da wir keine Experten (eher sogar Neulinge) auf diesem Gebiet sind, würden wir uns über Kritiken, Verbesserungsvorschläge und Korrekturen freuen.

Abschließend möchten wir Euch folgende Seiten zum Testen Eurer RegEx empfehlen.

<u>RegEx Tester:</u> <br>
https://regex101.com/ <br>
https://regexr.com/ <br>
https://www.regextester.com/ <br>