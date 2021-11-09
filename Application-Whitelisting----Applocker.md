## Prep Work
### Domain Controller
* MGMT01, Open server manager
* create a new Domain Controller
  * Go to roles and features and Active Directory Domain Services AND DNS Server
  * After the install is complete, make MGMT the DC
    * New forest
    * Set the root domain to sec350.local
    * default options
* Set up DNS environment under sec350.local
* create a named admin and regular account
  * add admin as Domain Admin
  * add wks01 to domain

## Applocker
### Rule Types
* File Hash
* Path
* Publisher

### Installation
* Download PuTTy, keep it downloads for now
* Create a new OU named AppLocker
* Move the regular user account and wks01 to this OU
* In this OU, create a GPO named AppLocker
  * Edit
  * Computer Configuration” → Policies → Windows Settings → Security Settings → Application Control Policies → Applocker
  * Right click Executable Rules
  * Click Create Default Rules
  *  Create a custom rule
    * Deny Everyone
    * publisher
    * Allow Putty
    * We need an executable to be used as an exception to this reference, therefore let us use the Microsoft Internet Explorer 
    * Name Block EXEs
    * Go back to AppLocker in the left pane, then on the right make sure you “Configure Rule Enforcement”.
    * Check the Configured box under Executable Rules. Then click OK
* Enforce this GPO in GP Management (make sure it is in the AppLocker OU)
* open Services.msc in both the DC and wks01
  * Start application identity

### WKs01
* download notepad++
* try to install it, should fail
