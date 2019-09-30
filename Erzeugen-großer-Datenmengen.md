# Erzeugen großer Datenmengen

Das System muss in der Lage sein, mit sehr großen Datenmegen umgehen zu können. Das Frontend soll hierbei keine Performance Verluste haben.

Dazu gibt es eine Funktionalität, womit große Testdatenmengen erzeugt werden können.

Hierzu muss im project-service das Profil "local-test-big-data" (Wird benutzt, wenn der Service zusätzlich mit dem Profil local gestartet werdne soll) oder "test-big-data" ausgewählt werden.

Der tag-service muss mit dem Profil "local-test-big-data" oder "test-big-data" gestartet werden.  
Dabei wird die security deaktiviert, damit der project-service im tag-service Daten anlegen und verändern kann.  
Der service-discovery-service muss gestartet sein.

Die Testdatenmenge kann in den config-yml Dateien durch den key "testAmount" angepasst werden.

