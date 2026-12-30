# Application-Deployment-and-Configuration-Policies
For this lab I will demonstrate the process for deploying applications to Intune joined devices. This is a significant feature that allows organizations to take greater control of their software and hardware. The first method will install the Adobe Acrobat Reader app directly to a user's desktop. The second method will allow the user to install the Claude app via the Company portal app. 
In addition, I've also included app configurations for Microsoft Edge, to demonstrate how dynamic the application can be set up.

Part 1 (deploying app to desktop):
The first step would be to click on apps then Windows then create. 

<img width="1218" height="987" alt="Screenshot 2026-12-10 114954" src="https://github.com/user-attachments/assets/04e6fb2e-2f48-46fe-af6b-86fd3a491fe7" />

<img width="1097" height="843" alt="Screenshot 2026-12-11 105656" src="https://github.com/user-attachments/assets/afcd0c46-785a-4786-8244-0ed8c0c470aa" />

For the app type I will be using the Microsoft store, but some other applications will require other app types.

<img width="1047" height="260" alt="Screenshot 2026-12-10 115519" src="https://github.com/user-attachments/assets/98921c9b-6e7f-4b2b-aaff-001a5fce3ad7" />

It's important to make sure that the user's device is a part of the group which is included for the app deployment. The app must also be "required" for the group in order for it to installed without the user's interaction, rather than available for the group's devices. 

<img width="1622" height="995" alt="Screenshot 2026-12-11 102440" src="https://github.com/user-attachments/assets/d369f9a0-0f1e-4191-895f-80018d00dd3b" />

After a few minutes, the app should deploy onto the devices which are in the acrobat group. Within Intune’s device install status, the admin should see a successful install.

<img width="1167" height="752" alt="Screenshot 2026-12-11 100825" src="https://github.com/user-attachments/assets/256a54f1-226c-4d7f-ad8f-6419f3a57b31" />

<img width="1131" height="672" alt="Screenshot 2026-12-11 102222" src="https://github.com/user-attachments/assets/c3003d25-0f76-4a17-a6c9-ff5f73978901" />

Part 2 (Installing via the company portal):

The company portal was also installed so that users could manually install allowed apps (installed using the same process as above). The main difference is that the app within company portal should be available for enrolled devices, rather than required. This will allow the app to display in the company portal. 

<img width="1586" height="966" alt="Screenshot 2026-12-16 171946" src="https://github.com/user-attachments/assets/b717b019-0338-4dde-98bd-1bb9543b2db7" />

The app will then show up in the company portal.

<img width="787" height="682" alt="Screenshot 2026-12-16 170154" src="https://github.com/user-attachments/assets/3c2f3a36-b0c4-41e2-9f10-9b88696c52bd" />

If there is any trouble with installing the app then a sync may need to be initiated from Intune for the device. 

<img width="1630" height="647" alt="Screenshot 2026-12-16 171711" src="https://github.com/user-attachments/assets/8b6a9d8d-a160-40fe-94cf-20fd44608283" />

<img width="1112" height="682" alt="Screenshot 2026-12-16 172618" src="https://github.com/user-attachments/assets/f4745c78-03b1-4481-93cc-6b4b7b6f9eee" />

App configuration (Edge – Homepage and startup page):

The first step will be to go to apps then Windows then click configuration. This is where a new config will be created.

<img width="1365" height="782" alt="Screenshot 2026-12-11 105721" src="https://github.com/user-attachments/assets/9267f4fd-ae8c-4aaa-9df2-905d865b94c7" />

<img width="1028" height="405" alt="Screenshot 2026-12-10 115244" src="https://github.com/user-attachments/assets/45410217-1776-4ac5-91b0-9af2ba085820" />

<img width="1047" height="260" alt="Screenshot 2026-12-10 115519" src="https://github.com/user-attachments/assets/a577c40d-d65d-4f12-b755-937c5ab8c269" />



