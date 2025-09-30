## LOGIN 

<img width="431" height="273" alt="log in epic 1" src="https://github.com/user-attachments/assets/1f4adcfb-2321-4554-9ca9-377df448cedb" />


This diagram shows the process of a student logging in. The client forwards credentials to the server, which checks them against the database. Depending on the result, the system either grants access, prompts for a password reset, or shows an error. 



## REGISTRATION

<img width="417" height="240" alt="registration epic1" src="https://github.com/user-attachments/assets/cf660115-81c8-4767-b260-fbd2afbbcef8" />

This diagram covers account creation. The student submits details, which the server validates against the database. If valid, the new user is saved, and a confirmation email is sent to complete registration.


## EDIT PROFILE 

<img width="377" height="241" alt="edit profile" src="https://github.com/user-attachments/assets/80ba3d51-110d-48a6-9913-889181289956" />

This diagram shows the flow for updating a student’s personal profile. The client sends new profile information, which the server validates. If the data passes checks, it is saved to the database, and the updated profile is displayed to the student. 


## CREATE NOTE

<img width="401" height="228" alt="create note epic 2" src="https://github.com/user-attachments/assets/a04739d5-717e-4234-9d51-257e33d2e28e" />

This shows how students create personal notes. The client sends the note content to the Notes API, which stores it in the database. Once saved, the new note is returned to the user and displayed in their interface.





## EDIT AND DELETE NOTES

<img width="356" height="367" alt="edit and delete note epic2" src="https://github.com/user-attachments/assets/6afc39a8-a52e-41d6-92e8-f9d11be31dd9" />

This diagram represents two key note management actions. For editing, the updated note is validated and stored in the database, then shown back to the user. For deleting, the system removes the note and updates the interface accordingly. 


## JOIN PRIVATE ROOMS

<img width="387" height="271" alt="join private room epic 3" src="https://github.com/user-attachments/assets/c7be30c2-865b-4b1a-83a6-32763d150127" />

 Here we illustrate how a student joins a private study room through an invite link. The system validates the invite token in the database, and if it’s valid, the student is added as a member and redirected into the room. If the token is invalid or expired, an error is shown instead. 

