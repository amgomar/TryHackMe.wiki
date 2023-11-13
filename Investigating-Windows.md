https://tryhackme.com/room/investigatingwindows

## Task 1  Investigating Windows


### Whats the version and year of the windows machine?

1- Click Start > Settings (the gear icon) > System > About

2- Acceder a cmd y ejecutar `systeminfo`

Answer: `windows server 2016`


### Which user logged in last?

EventViewer (Editor de Eventos) es la mejor fuente para ver el historial de acceso de los usuarios. Los inicios de sesión de usuario se incluyen en EventViewer en Registros de Windows > Seguridad (en el menú de la izquierda). Una vez que abra esto, vaya al menú de la derecha, haga clic en "Filtrar registro actual..." y filtre por el ID de evento 4672.

Answer `Administrator`

### When did John log onto the system last?

Answer `03/02/2019 5:48:32 PM`


### What IP does the system connect to when it first starts?

Answer 


### What two accounts had administrative privileges (other than the Administrator user)?

Answer: `Jenny, Guest`

### Whats the name of the scheduled task that is malicous.

Answer format: ***** **** ******

### What file was the task trying to run daily?

Answer format: **.***
### What port did this file listen locally for?

Answer format: ****
### When did Jenny last logon?

Answer format: *****
### At what date did the compromise take place?

Answer format: MM/DD/YYYY

Answer format: **/**/****
### During the compromise, at what time did Windows first assign special privileges to a new logon?

Answer format: MM/DD/YYYY HH:MM:SS AM/PM

Answer format: **/**/**** *:**:** **
What tool was used to get Windows passwords?

Answer format: ********
What was the attackers external control and command servers IP?

Answer format: **.**.**.***
What was the extension name of the shell uploaded via the servers website?

Answer format: .***


### What was the last port the attacker opened?

![image](https://github.com/amgomar/TryHackMe/assets/108897474/218f4c8f-aa16-415c-a262-f005bb2291a0)

Answer format: 1337




Check for DNS poisoning, what site was targeted?

