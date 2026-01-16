# Lab Steps


1. Access the AWS Academy Cloud Foundations – (On LMS Canvas):
2. Go to modules and scroll down till you see Sandbox Environment
3. Click on the Sandbox Environment
4. Start Lab (top menu) and submit screenshots of the following:

 **Deliverable-1:** Screenshot of output from " aws sts get-caller-identity" from terminal

<img width="601" height="136" alt="number1" src="https://github.com/user-attachments/assets/ee802ab3-66ba-4e2f-9520-566c9747a2fb" />

Zoomed out this is what the entire page looks like:

<img width="614" height="474" alt="number2" src="https://github.com/user-attachments/assets/2113cbf5-61e2-44ca-a8a5-a7ddda05560c" />

 **Deliverable-2:** Screenshot of AWS Console Home from Sandbox (it will open after clicking AWS button at right top corner)

<img width="620" height="479" alt="image" src="https://github.com/user-attachments/assets/612b3579-ace6-4b94-be53-9915929655cc" />

Next Steps:

Goal: From within the AWS Console Home - Launch an EC2 Instance
1. Search EC2 at top
2. Go to EC2 Dashboard
3. Click on Instances from the side menu
4. "Launch instances" button will take you to "Launch an Instance" page
5. Use your name for the Name field under Name and tags
6. Other Settings: Amazon Linux, t3.micro free tier, Default key pair (vockey)
7. Create new Security group that allows Inbound SSH for anywhere
8. Launch instance
It will take a few minutes to initialize

**Deliverable-3:** Screenshot of AWS console showing instance running

<img width="619" height="475" alt="number4" src="https://github.com/user-attachments/assets/cff734f3-e0e3-41ca-aea3-b043ca8f1298" />

Goal: SSH to Instance

Tips before doing these steps (The details button is right next to the AWS button in the top right corner. There is a screenshot above that shows this. Also for the IP address make sure you are using the one from your instance. Do not do Ipconfig and use the actual machines one)

1. Review the Accessing EC2 Instance steps in the Sandbox Environment lab (At the left side of initial terminal secreen)
2. Access and download the key file as a .pem (not .ppk as the Windows section instructs- that works with Putty) as instructed on the page
3. Start PowerShell on your host computer and navigate to directory where you have downloaded .pem file
4. Follow the "Linux - Using SSH Connect" section as a guide (even though you are on Windows).  => You do NOT need to chmod in Windows.
5. Submit Screenshot of successful SSH access through PowerShell

**Deliverable-4:** Screenshot of successful SSH access through PowerShell

<img width="614" height="193" alt="number5" src="https://github.com/user-attachments/assets/9c59f5c6-da47-4e08-8449-68d46f519f3f" />

Overall this lab is not difficult at all. Just make sure you read the steps carefully and it will be a simple and straightforward lab.
