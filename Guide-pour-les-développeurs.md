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
##1) Dépendances :
* "jasmine": "^3.6.3"
* "@caporal/core": "^2.0.7",
* "colors": "^1.4.0",
* "ics": "^3.8.1",
* "punycode": "^2.3.1",
* "quickchart-js": "^3.1.3"

##2) Organisation du programme :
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

##3) Description des commandes 

# IV. Amélioration et corrections possibles 
