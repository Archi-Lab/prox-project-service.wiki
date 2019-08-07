# Berechtigungen

Die Authentifizierung findet über einen keycloack Server statt, und es wird ein Bearer Token für Anfragen von Rollen erwartet.

Ressource: **Module**   
Pfad: /projectModules/  
**Erlaubte Berechtigungen **  

| Rolle   | Aktion |
| ------- | ------ |
| Alle    | Get    |
| Student | Get    |
| Dozent  | Get    |

Ressource: **StudyCourse**  
Pfad: /projectStudyCourses/  
**Erlaubte Berechtigungen ** 

| Rolle   | Aktion |
| ------- | ------ |
| Alle    | Get    |
| Student | Get    |
| Dozent  | Get    |

Ressource: **Project**  
Pfad: /projects/  
**Erlaubte Berechtigungen ** 

| Rolle   | Aktion                        |
| ------- | ----------------------------- |
| Alle    | Get                           |
| Student | Get                           |
| Dozent  | Get, Post, Put, Delete, Patch |

