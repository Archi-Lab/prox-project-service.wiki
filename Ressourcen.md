# Bereitgestellte Ressourcen

Dieser Service stellt Daten der Typen: Project, Module, StudyCourse bereit. Diese können per REST Schnittstelle abgefragt werden. Hierbei wird der HAL Standart eingehalten.





### Ressource: Module

Pfad: /projectModules/  

```json
{
      "id" : UUID,
      "name" : Name,
      "_links" : {
        "self" : {
          "href" : "https://gpdev.archi-lab.io/modules/UUID"
        },
        "module" : {
          "href" : "https://gpdev.archi-lab.io/modules/UUID"
        }
      }
    }
```

### Beschreibung

Diese Ressource ist eine Kopie der Ressource "Module" aus dem Service "module-service".
"Module" sind Module, also alle Veranstaltungen, Pflichtveranstaltungen, oder weitere allgemein definierte Sachen, die Credit Points haben (Dies beinhaltet z.B. Fächer und Abschlussarbeiten). Ein Modul ist exakt einem Studiengang zugeordnet.

| Felder | Type | Beschreibung         |
| ------ | ---- | -------------------- |
| id     | UUID | Die ID des Elementes |
| name   | Text | Der Name des Modules |



| Links  | Beschreibung                        |
| ------ | ----------------------------------- |
| self   | Self Link der Ressource             |
| module | Link, der auf diese Ressoruce zeigt |

Link zu profile: "https://api.prox.archi-lab.io/profile/projectModules"  
Link zu search: "https://api.prox.archi-lab.io/projectModules/search"

**Search Links:**

findByExternalModuleID:   
`https://api.prox.archi-lab.io/projectModules/search/findByExternalModuleID{?externalModuleID}`

### Ressource: StudyCourse 

Pfad: /projectStudyCourses/  

```json
{
      "id" : UUID,
      "name" : Name,
      "academicDegree" : Abschlussart (Bachelor / Master),
      "_links" : {
        "self" : {
          "href" : "https://gpdev.archi-lab.io/studyCourses/UUID"
        },
        "studyCourse" : {
          "href" : "https://gpdev.archi-lab.io/studyCourses/UUID"
        },
        "modules" : {
          "href" : "https://gpdev.archi-lab.io/studyCourses/UUID/modules"
        },
        "studyDirections" : {
          "href" : "https://gpdev.archi-lab.io/studyCourses/UUID/studyDirections"
        },
        "parentStudyCourse" : {
          "href" : "https://gpdev.archi-lab.io/studyCourses/UUID/parentStudyCourse"
        }
      }
    }
```

### Beschreibung


Diese Ressource ist eine Kopie der Ressource "StudyCourse" aus dem Service "module-service".
"StudyCourses" sind Studiengänge, also Sachen, für die man sich bewerben kann bei der Hochschule, um diese zu Studieren und eingetragener Student zu werden.

| Feld           | Type | Beschreibung                                            |
| -------------- | ---- | ------------------------------------------------------- |
| id             | UUID | Die ID des Elementes                                    |
| name           | Text | Der Name des Studienganges                              |
| academicDegree | Text | Die Abschlussart mit den Werten "Bachelor" und "Master" |



| Links       | Beschreibung                        |
| ----------- | ----------------------------------- |
| self        | Self Link der Ressource             |
| studyCourse | Link, der auf diese Ressource zeigt |
| modules     | Liste Module dieses Studienganges   |

Link zu profile: "https://api.prox.archi-lab.io/profile/projectStudyCourses"  
Link zu search: "https://api.prox.archi-lab.io/projectStudyCourses/search"

**Search Links:**

findByExternalStudyCourseID:   
`https://api.prox.archi-lab.io/projectStudyCourses/search/findByExternalStudyCourseID{?externalStudyCourseID}`

findByAcademicDegree:  
`https://api.prox.archi-lab.io/projectStudyCourses/search/findByAcademicDegree{?academicDegree}`

### Ressource: Project

Pfad: /projects/  

```json
{
      "id" : UUID,
      "name" : Name,
      "academicDegree" : Abschlussart (Bachelor / Master),
      "_links" : {
        "self" : {
          "href" : "https://gpdev.archi-lab.io/studyCourses/UUID"
        },
        "studyCourse" : {
          "href" : "https://gpdev.archi-lab.io/studyCourses/UUID"
        },
        "modules" : {
          "href" : "https://gpdev.archi-lab.io/studyCourses/UUID/modules"
        },
        "studyDirections" : {
          "href" : "https://gpdev.archi-lab.io/studyCourses/UUID/studyDirections"
        },
        "parentStudyCourse" : {
          "href" : "https://gpdev.archi-lab.io/studyCourses/UUID/parentStudyCourse"
        }
      }
    }
```

### Beschreibung

"StudyCourses" sind Studiengänge, also Sachen, für die man sich bewerben kann bei der Hochschule, um diese zu Studieren und eingetragener Student zu werden.

| Feld           | Type      | Beschreibung                                 |
| -------------- | --------- | -------------------------------------------- |
| id             | UUID      | Die ID des Elementes                         |
| name           | Text      | Der Name des Projektes                       |
| description    | Text      | Beschreibung des Projektes                   |
| status         | Enum/Text | Status eines Projektes.                      |
| creatorID      | UUID      | ID des Erstellers des Projektes              |
| creatorName    | Text      | Name des Erstellers                          |
| supervisorName | Text      | Name des Verantwortlichen                    |
| created        | Date      | Zeitstempel, wann das Projekt erzeugt wurde  |
| modified       | Date      | Zeitstempel, wann das Projekt geändert wurde |

Der Status eines Projektes kann die Werte VERFÜGBAR, LAUFEND, ABGESCHLOSSEN annehmen.
Der Supervisor ist derjenige, der für das Projekt verantwortlich ist.

| Links   | Beschreibung                                    |
| ------- | ----------------------------------------------- |
| self    | Self Link der Ressource                         |
| project | Link, der auf diese Ressource zeigt             |
| modules | Liste Module die mit dem Projekt verbunden sind |

Es besteht eine many to many Beziehung von Modulen und  Projekten. Der Grund liegt darin, dass z.b. bei dem Modul Bachelor, auch das Modul Kolloquium zur Bachelorarbeit existiert, und diese zusammen gehören, aber als getrennte Module existieren.

Link zu profile: "https://api.prox.archi-lab.io/profile/projects"  
Link zu search: "https://api.prox.archi-lab.io/projects/search"    

**Search Links:**

findByStatus:  
`https://api.prox.archi-lab.io/projects/search/findByStatus{?status}`

findBySupervisorName_SupervisorNameContaining:  
`https://api.prox.archi-lab.io/projects/search/findBySupervisorName_SupervisorNameContaining{?supervisorName}`

