# Reflexion
Was war der größte "Aha!"-Effekt für dich, als du die
Anwendung mit nur einem Befehl gestartet hast?
Antwort: Der Aha Moment war, wie easy es ist, mit nur docker-compose up die ganze App mit mehreren Containern zu starten – ohne jeden Container einzeln zu bauen oder zu starten.

Service-Kommunikation: Wie hat dein app-Container den redis-Container gefunden?
Antwort: Der app-Container findet den redis-Container über den Namen redis als Host. Das steht in der docker-compose.yml und Docker Compose sorgt dafür, dass die Container sich im Netzwerk finden.
Welcher Teil der Konfiguration war dafür entscheidend?
Antwort: Der entscheidende Part ist in index.js der Hostname redis bei der Redis-Verbindung:const client = redis.createClient({ host: 'redis', port: 6379 });und natürlich die Service-Definition von redis in der Compose-Datei.

Datenverlust: Was ist mit dem Zählerstand passiert, nachdem du docker-compose down
und danach wieder docker-compose up ausgeführt hast?
Antwort: Wenn ich docker-compose down mache, werden die Container gelöscht und Redis verliert die Daten, weil kein Volume eingerichtet ist. Deshalb startet der Zähler beim nächsten Start wieder bei 0.