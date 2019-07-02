# Berechtigungen

Die Authentifizierung findet über einen keycloack Server statt, und es wird ein Bearer Token für Anfragen von Rollen erwartet.

Ressource: **Module** 
Path: /projectModules/
**Erlaubte Berechtigungen**

| Rolle   | Aktion |
| ------- | ------ |
| Alle    | Get    |
| Student | Get    |
| Dozent  | Get    |

Ressource: **StudyCourse**
Path: /projectStudyCourses/
**Erlaubte Berechtigungen**

| Rolle   | Aktion |
| ------- | ------ |
| Alle    | Get    |
| Student | Get    |
| Dozent  | Get    |

Ressource: **Project**
Path: /projects/
**Erlaubte Berechtigungen**

| Rolle   | Aktion                        |
| ------- | ----------------------------- |
| Alle    | Get                           |
| Student | Get                           |
| Dozent  | Get, Post, Put, Delete, Patch |

