# Interne Aspekte und Besonderheiten

1. Die aus dem module-service importierten Ressourcen besitzen ein Mapping zu diesen in Form eines Links. Dieser Link ist nicht nach außen hin sichtbar.
2. Die Projektbeschreibung darf nicht mehr als 3000 Zeichen haben.
3. Die Zeitstempel Attribute und das Ersteller Attribut sollen nicht bei einem update der Daten überschrieben werden. Es gibt keine Trigger die dies verhindern würden.
4. Es findet ein automatischer Import von Daten statt beim Start des Servies vom modul-service.

