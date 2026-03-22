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
