# Active Directory Home Lab

I built this lab to get hands-on practice with the kind of work help desk and desktop support do every day. It's a small company network running on my own PC in VirtualBox.

## What I set up
- DC01: a Windows Server 2022 domain controller that also runs DNS and DHCP
- PC01: a Windows 11 PC joined to my domain, lab.local

<img width="1024" height="768" alt="02-server-name-and-ip" src="https://github.com/user-attachments/assets/d4530d70-c23d-407c-99b8-d3f47a831f21" />  <img width="1024" height="768" alt="04-dhcp-scope" src="https://github.com/user-attachments/assets/309ffb1d-f3f9-4e50-9f16-19252345013f" />  <img width="1024" height="768" alt="06-pc01-joined-domain" src="https://github.com/user-attachments/assets/2585b01c-d5c9-49d7-9642-335505ca3a85" />




## Users and permissions
I made OUs for IT, HR and Sales and added test users. Then I shared a folder that only the HR group can open. The HR user got in and the Sales user got denied, which is what I wanted.

<img width="1024" height="768" alt="08-hr-group" src="https://github.com/user-attachments/assets/802d45e0-505d-4190-96d7-382dc677d384" />
<img width="1024" height="768" alt="09-share-hr-allowed" src="https://github.com/user-attachments/assets/6c4bd01d-5a55-4033-aa9a-e631297d4c1d" />
<img width="1024" height="768" alt="10-share-sales-denied" src="https://github.com/user-attachments/assets/1a4f2c6c-9e10-4344-b551-f214451686f4" />


## Group Policy
I set accounts to lock after 5 wrong passwords. I also made a policy to map a drive for HR and one to block Control Panel for Sales.

<img width="1024" height="768" alt="11-lockout-policy" src="https://github.com/user-attachments/assets/a94d7195-c7bf-413b-9feb-6b36adb4b46a" />
<img width="1024" height="768" alt="12-gpresult" src="https://github.com/user-attachments/assets/a607163e-1038-4a18-90d6-803909362ba9" />


## Help desk tickets I practiced
**Forgot password:** I reset it and set it so the user has to pick a new one at the next login.

<img width="1024" height="768" alt="13-password-reset" src="https://github.com/user-attachments/assets/ce7fcb66-1987-4b25-88d0-b2ef3522c785" />


**Locked out:** I locked an account on purpose with wrong passwords, then unlocked it in Active Directory.

<img width="1024" height="768" alt="14-account-unlock" src="https://github.com/user-attachments/assets/e3b93cb4-7838-427f-b285-94283d9b3734" />


**Can't find the server:** I pointed PC01 at Google's DNS (8.8.8.8) and it couldn't look up my server anymore. Google doesn't know about my private domain, only my server does. I set DNS back to automatic and it worked again.

<img width="1024" height="768" alt="15-dns-break" src="https://github.com/user-attachments/assets/43a7f6c6-f37a-4c93-b516-4dfd34691dec" />
<img width="1024" height="768" alt="16-dns-fix" src="https://github.com/user-attachments/assets/be433bc7-080f-407d-b82a-0c06f3dfaddd" />



## What I learned
- An OU organizes users, but a group is what gives them access to a folder. I mixed up the OU and the shared folder at first.
- If a PC can't find the domain, check DNS early. It's always DNS!
