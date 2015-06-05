## Server setup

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

[kerbtrust](https://cloud.githubusercontent.com/assets/11002556/7530716/453aefb6-f580-11e4-95f4-c945bf29c819.png)


### IIS
Copy the entire website to your hard disk, e.g. D:\GroupManagementTool.

#### Open IIS Management and add it as a new website

![iis1](https://cloud.githubusercontent.com/assets/11002556/7530716/453aefb6-f580-11e4-95f4-c945bf29c819.png)

#### Verify that ASP.Net 4 is allowed

![iis-asp1](https://cloud.githubusercontent.com/assets/11002556/7530718/453fb26c-f580-11e4-9be2-01a554539dc3.png)
![iis-asp2](https://cloud.githubusercontent.com/assets/11002556/7530717/453b3c28-f580-11e4-83e5-261506491afb.png)

