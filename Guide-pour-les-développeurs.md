# I. Description du projet 
**Description :**  The caporalCLI is a command-line tool that allows managing courses and time slots. It enables defining courses with unique codes, specifying time slots with detailed information such as type, capacity, time, day, group ID, and room code. The files are in cru format and should respect the following grammar.

# II. Format de données 
**Course Definition :**  
\<course-def\> = "+" \<course-code\> CRLF *(\<time-slot\>)  
\<course-code\> = 2ALPHA 2DIGIT  

Each course begins with a ‘+’ followed by a unique ‘course-code’. The course code consists
of two letters and two digits.  

**Time Slot :**  
\<time-slot\> = \<slot-id\> "," \<type\> "," \<capacity\> "," \<time\> "," \<group-id\> "," \<room\> "//" CRLF  
\<slot-id\> = DIGIT  
\<type\> = ALPHA 1-2DIGIT   
\<capacity\> = "P=" 1-3DIGIT  
\<time\> = "H=" day WSP \<time-range\>    
\<day\> = 1-2ALPHA  
\<time-range\> = \<time-start\> "-" \<time-end\>  
\<time-start\> = 1-2DIGIT ":" 2DIGIT  
\<time-end\> = 1-2DIGIT ":"2DIGIT  
\<groupe-id\> = "F" 1(DIGIT / ALPHA)   
\<room\> = "S=" \<room-code\>  
\<room-code\> = (1ALPHA 3DIGIT) / (3ALPHA 1DIGIT)  

Each time slot is represented by a unique ‘slot-id’, followed by information such as type, participant capacity, time, day, group ID, and room code.

# III. Organisation 
## 1) Dépendances :
* "jasmine": "^3.6.3"
* "@caporal/core": "^2.0.7",
* "colors": "^1.4.0",
* "ics": "^3.8.1",
* "punycode": "^2.3.1",
* "quickchart-js": "^3.1.3",
* "open": "^8.4.2"

## 2) Organisation du programme :
Le programme utilise le framework CaporalCli.js afin d'utiliser le programme. 

On utilise les fichiers suivant : 
* **CaporalCli.js :** Gère la structure du programme
* **CruParser.js :** Fait le parsing des fichiers .cru pour les rendre exploitable
* **GenerateICS.js :** : Génère les fichier.ics
* **GeneratePieChart.js :** Génère les représentations visuelles
* **Objet.js :** Décrit la structure d'un TimeSlot
* **slotManager.js :** Décrit la structure des durées d'un cours (séparée en 30 min)
* **userManager.js :** Permet de gérer les accès des différents rôles utilisateurs
* **users.json :** base de données qui stockent les différents utilisateurs

La commande `node CaporalCli.js <commande>` donne accès aux commandes suivantes :
* check
* findCourseRooms
* findRoomCapacity
* freeSlotsForRoom
* findAvailableRooms
* generateCalendar
* verifySchedule
* utilizedRoom

## 3) Description des commandes 
### Options globales :

**-h or --help 	   :**	  Display the program help  
**-V, --version    :**    Display version.  
**--no-color       :**    Disable use of colors in output.  
**-v, --verbose    :**    Verbose mode: will also output debug messages.        
**--quiet          :**    Quiet mode - only displays warn and error messages.   
**--silent         :**    Silent mode: does not output anything, giving no indication of success or failure other than the exit code.  

`node caporalCli.js <command> fileToParse [args] [-options]`

### Commandes : 
**\<command\> : check**

Options :
* **-t or --showTokenize :**	Display the tokenization result 
* **-d or --showDebug    :** 	Display each step of the analysis

**\<command\> : findCourseRooms**

Arguments :
* **file		:**  The Cru file where you want to search (e.g. "edt.cru")
* **course	:**  The course for which you want to know the associated rooms (e.g. "CM02")

Options :
* **-c or --capacity :** Display the capacity of the rooms associated with the given course

**\<command\> : findRomCapacity**

Arguments :
* **file		:**   The Cru file where you want to search (e.g. "edt.cru")
* **room		:**   The room for which you want to know the capacity (e.g. "A105")

**\<command\> : freeSlotsForRoom**

Arguments :
* **file    :**   The Cru file where you want to search (e.g. "edt.cru")
* **room	 	:**   The room for which you want to know the capacity (e.g. "A105")

Options :
* **-o or --occupied   :**   Shows the occupied slots of the room { default : false }
* **-p or --percentage :**   Shows the percentage of occupancy of the room boolean


**\<command\> : findAvailableRooms**

Arguments :
* **file		  :**   The Cru file where you want to search (e.g. "edt.cru")
* **day		    :**   The day when for which you want the available room. Please only give the first lette of the day, in French ("L", "MA", "ME", "J", "V", or "S") 
* **timeSlot	:**   The time slot for which you want the available rooms. Please write it with the format HH:MM-HH:MM (e.g. "10:00-12:00)

**\<command\> : generateCalendar**

Arguments : 
* **selectedCourses :**   Comma-separated list of course codes (e.g.,"CL02,CL07")
* **startDate       :**   The start date in YYYY-MM-DD format
* **endDate         :**   The end date in YYYY-MM-DD format

Options : 
* **-o or --output <file>   :**   The output file where you want to save the calendar { default : "calendar.ics" }

**\<command\> : verifySchedule**

Arguments :
* **file		:**   The Cru file where you want to search (e.g. "edt.cru")


**\<command\> : utilizedRoom**

Arguments :
* **file  :**   The Cru file where you want to search (e.g. "edt.cru")

Options :
* **-p or --pieChart   :**   Shows a graphic representation of the occupancy of the room { default : false }


# IV. Amélioration et corrections possibles 
Toutes les améliorations ou corrections possibles sont disponibles dans la rubrique "Issues" de GitHub.

**Problèmes :**
* Certains formats invalides sont acceptés par le logiciel ce qui peut créer des bugs lors de l'utilisation.
* Retirer l'affichage de la liste des disponibilités lorsqu'une salle n'existe pas dans le fichier.
* Le programme ne permet pas de vérifier que deux cours se chevauchent. Des salles peuvent donc être surexploitées.

**Améliorations :**
* Il serait intéressant que l'ouverture des pie charts soit automatique.
* Afin d'accroitre la sécurité du programme, il serait bien de demander l'authentification des utilisateurs pour chaque commande.