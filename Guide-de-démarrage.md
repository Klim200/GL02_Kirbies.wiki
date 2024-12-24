# Utilisation :

## Options globales :
* **-h or --help    :**    Display the program help
* **-V, --version   :**    Display version.
* **--no-color      :**    Disable use of colors in output.
* **-v, --verbose   :**    Verbose mode: will also output debug messages.        
* **--quiet         :**    Quiet mode - only displays warn and error messages.   
* **--silent        :**    Silent mode: does not output anything, giving no indication of success or failure other than the exit code.

`$ node caporalCli.js <command> fileToParse [args] [-options]`

## Check if <file> is a valid Cru file 
`<command> : check`

Arguments :
* **file :** The Cru file where you want to check(e.g. "edt.cru")

Options : 
* **-t or --showTokenize :** Display the tokenization result 
* **-d or --showDebug :** Display each step of the analysis

Exemple : 
`node CaporalCli.js check <file>`

## Request the rooms associated with a given course 
`<command> : findCourseRooms`

Arguments :
* **file :** The Cru file where you want to search (e.g. "edt.cru")
* **course :** The course for which you want to know the associated rooms (e.g. "CM02")

Options :
* **-c or --capacity :** Display the capacity of the rooms associated with the given course

Exemple : 
`node CaporalCli.js findCourseRooms <file> <course>`

## Retrieve the maximum seating capacity of a given room

`<command> : findRoomCapacity`

Arguments :
* **file :** The Cru file where you want to search (e.g. "edt.cru")
* **room :** The room for which you want to know the capacity (e.g. "A105")

Exemple : 
`node CaporalCli.js findRoomCapacity <file> <room>`

## Check when a certain room is free during the week
`<command> : freeSlotsForRoom`

Arguments :
* **file :** The Cru file where you want to search (e.g. "edt.cru")
* **room :** The room for which you want to know the capacity (e.g. "A105")

Options :
* **-o or --occupied :** Shows the occupied slots of the room { default : false }
* **-p or --percentage :** Shows the percentage of occupancy of the room boolean

Exemple : 
`node CaporalCli.js freeSlotsForRoom <file> <room>`

## View which rooms will be available for a given time slot during the week
`<command> : findAvailableRooms`

Arguments :
* **file :** The Cru file where you want to search (e.g. "edt.cru")
* **day :** The day when for which you want the available room. Please only give the first lette of the day, in French ("L", "MA", "ME", "J", "V", or "S") 
* **timeSlot :** The time slot for which you want the available rooms. Please write it with the format HH:MM-HH:MM (e.g. "10:00-12:00)

Exemple : 
`node CaporalCli.js findAvailableRooms <file> <day> <timeSlot>`

## Generate an iCalendar file between two given dates for the classes in which a student or a teacher participates
`<command> : generateCalendar`

Arguments :
* **selectedCourses :** Comma-separated list of course codes (e.g.,"CL02,CL07")
* **startDate :** The start date in YYYY-MM-DD format
* **endDate :** The end date in YYYY-MM-DD format

Options :
* **-o or --output <file> :** The output file where you want to save the calendar { default : "calendar.ics" }

Exemple : 
`node CaporalCli.js generateCalendar <file> <selectedCourses> <startDate> <endDate>`

## Verify the quality of the scheduling data, ensuring that a time slot in a room can only be used by one class and without overlapping
`<command> : verifySchedule`

Arguments :
**file :** The Cru file where you want to search (e.g. "edt.cru")

Exemple : 
`node CaporalCli.js verifySchedule <file>`

## Track the occupancy of the rooms
`<command> : utilizedRoom`

Arguments :
* **file :** The Cru file where you want to search (e.g. "edt.cru")

Options :
* **-p or --pieChart :** Shows a graphic representation of the occupancy of the room { default : false }

Exemple : 
`node CaporalCli.js utilizedRoom <file>`