<h1>Overview: Lab 7 Security Groups, Mapped Drives, Personal Drives</h1>

This lab we will focus on managing **Security Groups**, **Mapped Drives**, and **Personal Drives** in a domain environment. 

<h2>Objectives</h2>

We will demonstrates how to create and configure security groups for managing permissions, set up mapped drives for network access, and configure personal drives for user-specific storage. 

<h2>Documentation</h2>

Let’s start by opening **Server Manager** on our **Windows Server 2022**. Then, select **File and Storage Services** on the left-hand side, followed by **Shares**. Right-click and select **New Share**.


 1. <p align="center">
   <img src="media-lab7/1.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Click Next until you reach the Specify Share Name screen. Name the share HR, then continue selecting Next until you reach the Create button. Click Create to finish setting up the shared folder.

 2. <p align="center">
   <img src="media-lab7/2.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Repeat the process, but this time name the share Personal. Select Next, then click Create to complete the setup for the second shared folder.

 3. <p align="center">
   <img src="media-lab7/3.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Now that we have our shared folders, open File Explorer → This PC → Local C Drive → Shares to access the shared folders.

 4. <p align="center">
   <img src="media-lab7/4.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Now, go to Active Directory Users and Computers → right-click on Users → select New → then click Group to create a new security group.

 5. <p align="center">
   <img src="media-lab7/5.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Name the group name “HR”.

 6. <p align="center">
   <img src="media-lab7/6.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Now lets double click on “HR” → select “Managed By” → “Change” then enter “Helpdesk”.

 7. <p align="center">
   <img src="media-lab7/7.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

We will create another group the same way and call it “Personal” and have it managed by Helpdesk as well.

 8. <p align="center">
   <img src="media-lab7/8.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Now, go back to the shared folders. Right-click on Personal → select Properties, then navigate to the Sharing tab. Highlight the path \SERVER2022\Personal, right-click, and select Copy. Then, paste this path into the Description field of the Personal properties in Active Directory Users and Computers.

 9. <p align="center">
   <img src="media-lab7/9.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>
 10. <p align="center">
   <img src="media-lab7/10.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Repeat the process for the HR share folder. Once that’s done, open the HR group in Active Directory Users and Computers and click on the Members tab. Select Add, then search for and add Bob to the group.

 11. <p align="center">
   <img src="media-lab7/11.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Repeat the process for the Personal share folder. Open the Personal group in Active Directory Users and Computers, click on the Members tab, select Add, and then add Bob to the group.

To verify, select the HR organizational unit in the domain, then double-click on Bob. Next, go to the Member Of tab to confirm that Bob is a member of the HR group.

 12. <p align="center">
   <img src="media-lab7/12.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Now, we will focus on configuring the correct permissions. To do this, navigate to the Personal share folder, right-click on it, and select Properties. In the Security tab, click on Advanced, then select Disable Inheritance.

 13. <p align="center">
   <img src="media-lab7/13.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Select the first option “Covert inherited permissions…”

 14. <p align="center">
   <img src="media-lab7/14.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Now remove both “Users”. This removes any users who do not have access to this personal folder.


 15. <p align="center">
   <img src="media-lab7/15.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Click Add, then select Select a principal. Add the Helpdesk group and assign the Modify permission under the basic permissions section.

 16. <p align="center">
   <img src="media-lab7/16.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Repeat the process and add the Personal group, ensuring the Modify permission is enabled under the basic permissions section.

 17. <p align="center">
   <img src="media-lab7/17.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Repeat the process and add the Personal group, ensuring the Modify permission is enabled under the basic permissions section.

 18. <p align="center">
   <img src="media-lab7/18.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Now, in the Personal folder properties, navigate to the Sharing tab → select Share... → right-click on Personal → choose Read/Write, then click Share.
Now, repeat the process on the HR folder:

 20. <p align="center">
   <img src="media-lab7/20.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


To check Bob's access to the HR folder on Desktop2:
- Log in as Bob on the Desktop01 account.
- Open File Explorer.
- In the File Explorer search bar, paste the following network path:\\MTL-DC-01\HR
- Press Enter to navigate to the HR shared folder.

 22. <p align="center">
   <img src="media-lab7/22.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Copy the network path for the HR folder: \\MTL-DC-01\HR
- Right-click on This PC in File Explorer and select Map this Network drive.
- In the Map Network Drive window:
- Drive letter: Choose a drive letter, such as Z:
- Folder: Paste the network path \\MTL-DC-01\HR into the folder field.
- Check the box for Reconnect at sign-in if you want the drive to be remapped automatically on login.
- Click Finish.

 25. <p align="center">
   <img src="media-lab7/25.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

 26. <p align="center">
   <img src="media-lab7/26.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Another method to map a personal drive is by accessing your Windows Server 2022 account, copying the network path from the "Personal Properties" section in the shared folders.

Next, open Active Directory Users and Computers, search for "Bob," right-click on his name, and select "Properties." Then, go to the "Profile" tab and under "Home Folder," choose "Connect" and set the drive letter to P:. Paste the network path for the drive: \\MTL-DC-01\Personal (make sure to include "%username%"). Finally, click "Apply." This will create a personal folder within Bob's directory.

 27. <p align="center">
   <img src="media-lab7/27.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Once we log into Desktop01 as Bob, we will see that both the Personal and HR drives are mapped.
 
 28. <p align="center">
   <img src="media-lab7/28.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Congratulations we have successfully configured on how to implement Security Groups, Map Drives, Personal Drives and Map Letter.
[Next Lab 8 : Windows 10 Remote Access: Remote Desktop, Remote Registry]()

