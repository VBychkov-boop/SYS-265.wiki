### Installing AD Cert Services via Server Manager

* Open server manager

* Manage -> Add roles and features. Continue through the wizard until you reach server roles.


Check out Active Directory Certificate Server and click next until the confirmation page, then install.
<img width="504" height="354" alt="image" src="https://github.com/user-attachments/assets/6f2a05eb-0247-46c7-9941-c685fc2bc1ec" />




### Configuring the Enterprise Root CA

After installation, a flag will open to configure the CA. Click on the configuration to continue.

Once in the regular menu, follow these steps:

* Confirm your regular credentials, and click Next.

* Under Role services, check Certification Authority and click Next.

* Setup type -> Select Enterprise CA -> CLick net

* CA Type -> Select Root CA (Because this is the first CA I am making) and click next.

* Private key -> Select create a new private key and continue to click next. 

* Cryptography settings (According to the assignment(

 - Provider: RSA#Microsoft Key Storage provider
 - Key length: 4069
 - Hash Algorithm: SHA512
Continue to click next

* CA Name -< Enter common name so you are able to identifyt it and click next.

* Change validity period to 7 years and continue

* Leave the path as default, click next

Now, it should give you a summary of all of your information regarding the CA. Click configure and close

<img width="410" height="349" alt="image" src="https://github.com/user-attachments/assets/0aef2e6c-ed36-4bf8-9252-871f7f6bdaa9" />

In case of any errors, just look for typos and misconfiguration. It will likely be in the bit key length.


If you need to redo it, run 

`Uninstall-AdcsCertificationAuthority -Force` 

In the AD Server. 






<img width="552" height="299" alt="image" src="https://github.com/user-attachments/assets/b932114c-e3ee-443a-bcb1-a1699373991f" />





Select DER encoded binary

<img width="467" height="419" alt="image" src="https://github.com/user-attachments/assets/9bedc6b5-ed79-4f9e-8f4f-ed91e4ca0730" />


<img width="503" height="327" alt="image" src="https://github.com/user-attachments/assets/792b9906-1e12-4a63-9724-d8ca3fdf7ce6" />

## 

### Installing a sub ordinate CA


<img width="237" height="187" alt="image" src="https://github.com/user-attachments/assets/986963e8-c0b1-44f0-99ab-d5b09c09b782" />




<img width="598" height="431" alt="image" src="https://github.com/user-attachments/assets/12f1cca1-5358-4d52-aa3f-748b7e241b72" />



* check off ca and ca web enrollment and continue with enterprise CA

<img width="576" height="406" alt="image" src="https://github.com/user-attachments/assets/07b46c85-c147-4843-b08c-776fad0b2863" />



Click off a certificate request 

<img width="591" height="407" alt="image" src="https://github.com/user-attachments/assets/b05bfccc-6767-4b3a-99c2-a9b41e7fc0f8" />


You should get a similar verification that the sub CA was created

<img width="562" height="396" alt="image" src="https://github.com/user-attachments/assets/b4466aad-9025-449e-9433-ad5955c9b708" />



Duplicaing templates

In the Cert Templates, find user and right click -> Duplicate template

<img width="433" height="412" alt="image" src="https://github.com/user-attachments/assets/7a73401b-0e82-4c08-b949-86848717df00" />


Go into "General" On the console and change the template display name top "Champ User Lab"

<img width="371" height="458" alt="image" src="https://github.com/user-attachments/assets/114cd2f1-9788-4a16-98d3-214099334293" />


Go into the "extentions" menu

<img width="333" height="412" alt="image" src="https://github.com/user-attachments/assets/03b43198-2c78-428e-abb6-528ddee8b66d" />

Check off all needed

Issue New cert Template

* Go back into the console

* In the left panel, right click to certificate templates again

* New -> Cert template to issue

* Find champ lab user

* Click on it to selectr and click okay

<img width="575" height="385" alt="image" src="https://github.com/user-attachments/assets/d1912e2e-c3bd-42bc-b5c7-61114e3bbaa0" />

To verify, you should see it in the panel with things like smart card logon, client authentication




<img width="505" height="309" alt="image" src="https://github.com/user-attachments/assets/2f649fc4-aeef-4252-9deb-a97b1d84f107" />



Go into GPMC,

* Drop down from Forest:victoria.local
* expand domains and expand victoria.local -> "Create a gpo in this domain and in link it here"

Name it Champ Lab users and click okay



<img width="569" height="326" alt="image" src="https://github.com/user-attachments/assets/bf96ac81-8ab5-48fe-8464-ea24c3399273" />



<img width="768" height="520" alt="image" src="https://github.com/user-attachments/assets/87d419c5-7404-4336-a47e-07c96cff5485" />





