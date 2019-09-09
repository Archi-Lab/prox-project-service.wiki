# Tag System

Der Project-Service sollte im Rahmen des GP-WS2019 um Tags (MVP) erweitert werden. Im folgenden wird der für den Project Service spezifische Teil eräutert.    
   
Beim Erstellen von Projekten sollen Tags vergeben werden können, welche anschließend in der Projektübersicht und Projektansicht angezeigt werden. Zusätzlich sollen Tags vorgeschlagen werden können, aufgrund der Häufigkeit, in der sie bereits gemeinsam verwendet wurden. Dazu wurde folgendes Konzept erarbeitet und umgesetzt.   
   
## Konzept

Die folgende Grafik zeigt eine Erweiterung der Datenbankansicht des Projects um Tags. 

![Project Tag Diagram](images/Prox_DB_Project_Tags.PNG)

Ein Tag ist immer nur ein Name (String), welcher mit einer UUID (ID) versehen wird, um doppelte Einträge zu verhindern und diese leichter zählen zu können. Jedem Projekt können beliebig viele Tags zugeordnet werden. Diese Zuordnung wird mittels der Tabelle Project_Tags abgebildet.   
   
In der Tabelle Tag_Counter werden die Tag Kombinationen gezählt. Also wie oft ein Tag in Kombination mit einem anderen Tag verwendet wurde, um Vorschläge für weitere Tags beim Bearbeiten von Projekten unterbreiten zu können. Bei jedem Speichern von Projekten wird diese Zählung aktualisiert.   

## Implementierung

Die Klasse ProjectTag wurde erstellt und Projekte können eine Liste von Tags haben.   
![Project Tag Diagram](images/Prox_Project_Tags.PNG)

   