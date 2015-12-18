Unsere Homepage wurde als Paket für das [Content Management System](https://de.wikipedia.org/wiki/Content-Management-System) (CMS) [Neos](https://www.neos.io/) entwickelt. Aus diesem Grund ergeben sich die System Anforderungen und Installationsanweisungen hauptsächlich von diesem System.

## System Anforderungen

- Apache oder Nginx
 - mod_rewrite muss aktiviert sein
- MySQL oder PostgreSQL
- PHP >= 5.5
 - system(), shell_exec(), escapeshellcmd() und escapeshellarg() sollten aktiviert sein.

Eine detailliertere Liste finden Sie auf der [Downloadseite](https://www.neos.io/develop/download.html) des Neos Projektes. 

## Installation

### 1 Neos Download
Sie können Neos, wie auf der [Downloadseite](https://www.neos.io/develop/download.html) beschrieben, auf zwei Arten Installieren.

a) *Via Archiv* Downloaden Sie die letzte verfügbare 2.0.x Version und entpacken Sie sie im Rootverzeichnis ihres Webservers.

b) *Via Composer* Installieren Sie den PHP Paketmanager Composer mit dem folgenden Kommando (Linux):
```
curl -s https://getcomposer.org/installer | php
```
Gehen Sie nun in das Rootverzeichnisses ihres Webservers und installieren Sie Neos inklusive allen Abhängigkeiten.
```
cd /your/htdocs/
php /path/to/composer.phar create-project --no-dev typo3/neos-base-distribution Neos-2.0
```
Wir empfehlen Neos auf einem lokalen System via Composer zu installieren und es danach auf das Produktivsystem zu übertragen.

### 2 Homepage Paket downloaden
- Laden Sie das Paket entweder direkt als [git Repository](https://github.com/drkTettnang/DRKTettnang.Homepage) oder als [zip](https://github.com/drkTettnang/DRKTettnang.Homepage/archive/master.zip) herunter
- Kopieren Sie es nach <code>/your/htdocs/Neos/Packages/Sites/</code>. Der Ordner muss den Namen <code>DRKTettnang.Homepage</code> besitzen

### 3 Neos Setup
- Richten Sie eine Domain mit dem Document Root <code>/your/htdocs/Neos/Web/</code> ein
- Besuchen Sie danach <code>http://IHRE_DOMAIN/setup</code>
- Folgen Sie den Anweisungen auf dem Bildschirm
- Wählen Sie als Vorlage <code>DRKTettnang.Homepage</code> aus

### 4 Konfigurieren
Alle Einstellungen in <code>/your/htdocs/Neos/Configuration/Settings.yaml</code> überschreiben die Einstellungen der einzelnen Pakete. Aus diesem Grund ist es sinnvoll alle Einstellungen dort vorzunehmen, um bei einem etwaigen Paketupdate keine Einstellungen zu verlieren. Für eine Übersicht öffnen Sie die [Settings.yaml](https://github.com/drkTettnang/DRKTettnang.Homepage/blob/master/Configuration/Settings.yaml) des Homepage Pakets. Möchten Sie zum Beispiel den Namen in der Navigation ändern fügen Sie folgendes in die Neos Settings:

```
DRKTettnang:
   Homepage:
      brand: 'OV IHRE_STADT e.V.'
```

Weitere Konfigurationsmöglichkeiten finden Sie bald unter [Konfiguration]().

### 5 Produktivmodus
Nach der Installation befindet sich Neos im Entwicklungsmodus, welcher Änderungen am System sofort anzeigt, aber auch langsamer als der Produktivmodus ist. Sollten Sie mit der initialen Bearbeitung ihrer Seite fertig sein, setzen Sie bitte die PHP Umgebungsvariable <code>FLOW_CONTEXT</code> auf <code>Production</code> durch zum Beispiel diesen Codeausschnitt in ihrer <code>.htaccess</code>:

```
# You can specify a default context by activating this option:
SetEnv FLOW_CONTEXT Production
```
