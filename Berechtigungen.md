# Berechtigungen

Die Authentifizierung findet über einen Keycloack Server statt, und es wird ein Bearer Token für Anfragen von Rollen erwartet.

Ressource: **Module**   
Pfad: /projectModules/  
**Erlaubte Berechtigungen **  

| Rolle     | Aktion |
| --------- | ------ |
| Alle      | Get    |
| Student   | Get    |
| professor | Get    |

Ressource: **StudyCourse**  
Pfad: /projectStudyCourses/  
**Erlaubte Berechtigungen ** 

| Rolle     | Aktion |
| --------- | ------ |
| Alle      | Get    |
| Student   | Get    |
| professor | Get    |

Ressource: **Project**  
Pfad: /projects/  
**Erlaubte Berechtigungen ** 

| Rolle     | Aktion                        |
| --------- | ----------------------------- |
| Alle      | Get                           |
| Student   | Get                           |
| professor | Get, Post, Put, Delete, Patch |

Ressource: **Tag**  
Pfad: /tags/  
**Erlaubte Berechtigungen ** 

| Rolle     | Aktion                        |
| --------- | ----------------------------- |
| Alle      | Get                           |
| Student   | Get                           |
| professor | Get, Post, Put, Delete, Patch |



