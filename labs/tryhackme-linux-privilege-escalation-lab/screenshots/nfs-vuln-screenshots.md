**01.** `cat /etc/exports` to see NFS config.

<img width="1920" height="922" alt="cat etc exports" src="https://github.com/user-attachments/assets/ff5a3312-cb94-46ba-8e3b-e65de10f7e7a" />


**02.** `nano shell.c` (our script)

<img width="1920" height="922" alt="nano shell c" src="https://github.com/user-attachments/assets/afbe8841-4060-49da-8ef1-81d893122fce" />


**03.** Compile it.


<img width="1920" height="922" alt="gcc compilatedshell" src="https://github.com/user-attachments/assets/dfc11d70-71d1-4677-bd95-76b167bfd68b" />


**04.** Give permission with `chmod +s compilatedshell`

<img width="1920" height="922" alt="chmod +s compilatedshell" src="https://github.com/user-attachments/assets/28cb6803-f11a-4fb9-9c53-3243d906e9a4" />



**05.** Mount the directory on your local machine.

<img width="1920" height="922" alt="mounting nfs" src="https://github.com/user-attachments/assets/ee346ad0-83d4-4287-b6bd-ef64b6d0a3b4" />


**06.** Copy your script to the mounted directory on ur local machine.

<img width="1920" height="922" alt="copying compilatedshell to mnt nfslab" src="https://github.com/user-attachments/assets/924775df-c599-4899-85ea-69c9e6f63b95" />


**07.** Exe your script on the victim's machine and get root!

<img width="1920" height="922" alt="root (1)" src="https://github.com/user-attachments/assets/824d75fa-315d-4f2d-a890-17ae229a3376" />
