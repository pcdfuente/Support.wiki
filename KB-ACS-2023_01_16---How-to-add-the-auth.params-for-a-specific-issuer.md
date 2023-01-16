This is a the Knowledge Base Article for our ACS tickets.
It includes guidelines and procedures on how to facilitate request in ACS admin and other support request in our ACS.

**Reference RT:** https://rt.modirum.com/Ticket/Display.html?id=253640

**Instruction: **

Here is how you add the auth.params for a specific issuer, the faster way.

Step 1: Go to the Issuer profile, scroll down until you go to ACS Authentication Parameters. 

Step 2: Click Add New ACS Auth Parameter

![image](https://user-images.githubusercontent.com/73020336/212651392-9ebe55f4-0ad8-4767-aa2c-4bddb550fff3.png)

Step 3: Add the necessary values, and make sure to add it on the correct auth.method; in this case, it is 228. 

Step 4: auth.param can either be: Issuer-wide or Card Range specific in this process. Please make sure you choose Any if you want to make it Issuer-wide; meaning, all Card Ranges are affected. 

`ACS ID is always 0`
`Parameter is the auth.param`
`Value is the value for the auth.param to work`

![image](https://user-images.githubusercontent.com/73020336/212651477-9c8a0015-af56-4207-a448-329bd59f2990.png)

Step 5: Once you added the param correctly, double check if you see the tool-tip on adding it successfully. Also, make sure to refresh the page and double check if the param is already on the list.

![image](https://user-images.githubusercontent.com/73020336/212651566-8adf9ae3-cf08-4f84-9a4d-181e7f719d85.png)

