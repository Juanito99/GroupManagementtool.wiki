## Setup

### Requirement:
- Active Directory
- Windows Server 2008 R2 or higher
- IIS 7.5 or higher
- .net Framework 4.5.1
- less than 10 MB disk space



### DNS 
Define a name under which this service should be found and create A or Alias for the IP of the IIS that will host the page. - As example http://adgmt.
![DNS-Alias](https://cloud.githubusercontent.com/assets/11002556/7530710/3001c52a-f580-11e4-9402-f1b8b626ab40.png)



### Configure Service Principal Name
This is required as Kerberos will be used for authentication, trusting for delegation is needed as the changes on the groups will be made as the logged on user's permission.
![spn1](https://cloud.githubusercontent.com/assets/11002556/7530714/452dc674-f580-11e4-8568-c22c0c2c778e.png)
![spn2](https://cloud.githubusercontent.com/assets/11002556/7530720/45422c90-f580-11e4-803d-23863cfad7ea.png)

![kerbtrust](https://cloud.githubusercontent.com/assets/11002556/7530716/453aefb6-f580-11e4-95f4-c945bf29c819.png)



### IIS

**Copy the entire website to your hard disk**,
e.g. D:\GroupManagementTool.


**Open IIS Management and add it as a new website**
![iis-add](https://cloud.githubusercontent.com/assets/11002556/7530719/453fdbfc-f580-11e4-8fe6-66e0de17441b.png)


**Verify that ASP.Net 4 is allowed**
![iis-asp1](https://cloud.githubusercontent.com/assets/11002556/7530718/453fb26c-f580-11e4-9be2-01a554539dc3.png)
![iis-asp2](https://cloud.githubusercontent.com/assets/11002556/7530717/453b3c28-f580-11e4-83e5-261506491afb.png)


**On site level, configure Authentication**
![iis-auth](https://cloud.githubusercontent.com/assets/11002556/7530722/455ea438-f580-11e4-8b73-b46975727353.png)


**Enable ONLY Windows Authentication and ASP.NET Impersonation**
![iis-auth2](https://cloud.githubusercontent.com/assets/11002556/7530721/455e7a30-f580-11e4-999b-a7b11c7cfc9a.png)


**Configure Advanced Settings for Windows Authentication**
![iis-auth3](https://cloud.githubusercontent.com/assets/11002556/7530725/45b14c24-f580-11e4-93d8-b02154a6364c.png)


**Choose Only Kerberos as Provider**
![iis-auth4](https://cloud.githubusercontent.com/assets/11002556/7530724/45ab14c6-f580-11e4-998b-a093c18d687e.png)


**Set 'ReadOnly' Permissions for the resource Pool User**
![NTFS2](https://cloud.githubusercontent.com/assets/11002556/7530726/45ddf13e-f580-11e4-9eb5-194fda817cfb.png)


**Change the other NTFS permissions according to the screenshot**
![NTFS3](https://cloud.githubusercontent.com/assets/11002556/7530715/452f893c-f580-11e4-968b-2ab69149bf0f.png)
_Keep unchanged: System FC, Administrators FC, Users RO_


### Scheduled Tasks

**User-Export.ps1**
This script exports all the users which can be added to groups. Customize the script to avoid 'admin' or 'generic' accounts and to save the output text file to App_Data folder. 

Example output file (without bullet points):

* Abuseta, Khaled; AbuKha
* Bartel, Karina; BarKa
* Chang, David; ChaDa
* Erdogan, Cahit; ErdCa
* Gu, Peter; GuPet


**Group-Export.ps1**
This script exports all groups which have 'managedBy' attribute plus 'Manager can update membership lists' checked. Customize it to avoid generic Groups and to save the output text file to App_Data folder.

Example output file (without bullet points):

* CN=TM-Plant Managers,OU=Groups,OU=CNSOU,DC=adswork,DC=loc#ErdCa
* CN=Brazil Opex TIM 001,OU=Distribution Lists,OU=BRCWB,DC=adswork,DC=loc#BarKa
* CN=Service-Locations_Nopper,OU=Distribution Lists,OU=DEESS,DC=adswork,DC=loc#IT-Assistant
