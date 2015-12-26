# Erstellung eines Backup #

## 1. Erstellung des Backup ##
<br>Die Sicherung der mysql-Datenbank erfolgt mit mysqldumb, wobei hap.sql die Zieldatei ist:<br>
<pre><code>sudo mysqldump --databases hap -u root -p &gt; hap.sql<br>
</code></pre>
Sofern noch die hochgeladenen Bilder gesichert werden sollen, können diese so auf einem Datenträger gespeichert werden.<br>
<pre><code>sudo cp /opt/hap/var/static/images/*.* /media/.../images<br>
</code></pre>
<h2>2. Re-Import eines Backup</h2>
Die gesicherte Datei hap.sql kann so mit mysql wieder auf dem neuen System importiert werden.<br>
<pre><code> mysql &lt; hap.sql -u root -p<br>
</code></pre>
Wichtige Daten neben der Datenbank selber verteilen sich noch in den Unterordnern von /opt/hap. Am einfachsten ist daher neben der Datenbank, auch den gesamten Ordner hap zu sichern. 

* Firmware evtl. manuell modifiziert
* Bilder
* Macros
* Scripts
* ....

Bspw. die gespeicherten Bilder oder andere Order können parallel zum Datenbank re-import dann direkt kopiert werden werden.<br>
<pre><code>sudo cp /media/.../images/*.* /opt/hap/var/static/images/<br>
sudo chown -R hap:hap /opt/hap <br>
</code></pre>

! Bei den Macros & Scripts gehen manchmal die Ausführungsrechte verloren (chmod u+x ...)

Browser Cache solle noch geleert werden, um alle Neuerungen in Bildern korrekt darzustellen.