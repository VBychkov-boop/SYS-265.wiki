



##  Preparing an OU, user and workstation.

Setup a test to deploy the package and move the victoria user and wks into the new OU:

* Creating it: 
`New-ADOrganizationalUnit -Name "Test OU" -Path "DC=victoria,DC=local"`

Remove protection: 
`Set-ADOrganizationalUnit -Identity "OU=Test OU,DC=victoria,DC=local" -ProtectedFromAccidentalDeletion $false`


For whatever the reason AD doesnt work, Click "Change Domain controller and type AD01-VICTORIA


<img width="540" height="364" alt="image" src="https://github.com/user-attachments/assets/fdf12a69-f66f-4cf2-8cd5-8de9553a1ffa" />


Now you're able to see the TEST OU. 

To delete: 

<img width="1010" height="140" alt="image" src="https://github.com/user-attachments/assets/d27f94ca-d8b0-4e16-b8fb-1c3cce9debac" />


## Software OU 


* Import the AD module (If it is not already loaded)

`Import-Module ActiveDirectory`

* Creating the "Software Deploy" OU

`New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=victoria,DC=local"

* Move the WKS01-Victoria computer into the new OU

`Get-ADComputer-Identity "WKS01-VICTORIA" | Move-ADObject -TargetPath "OU=Software Deploy,DC=victoria,DC=local"

* Continue to move the regular user account into the new OU.

`Get-ADUser =Identity "victori" | MoveADObject -TargetPath "OU=Software Deploy,DC=victoria,DC=local"









### GPO Creation

* To add the Group policy Management feature on mgmt01-victoria,

`Install-WindowsFeature -name GPMC"

* Continue to go to to Server Manager and follow the image:


<img width="882" height="363" alt="image" src="https://github.com/user-attachments/assets/0329235d-66be-4cb9-8eae-a6601ff66869" />



### **Create the GPO**



<img width="283" height="120" alt="image" src="https://github.com/user-attachments/assets/b0b20df4-3b49-498f-ae0f-8c3ccceb1218" />

Deploy SQ in software deploy

<img width="535" height="240" alt="image" src="https://github.com/user-attachments/assets/df135d9f-a567-4417-b57b-69f5e36ec42c" />

