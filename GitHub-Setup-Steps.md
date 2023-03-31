### Create a Project
SFDX: Create Project
Project Name


### authorize an organization through VS code.
sfdx force:auth:web:login -a <Your Organization URL>
sfdx force:auth:web:login -a https://kinfolkmedia-d-dev-ed.develop.lightning.force.com/
sfdx org:login:web -a https://kinfolkmedia-d-dev-ed.develop.lightning.force.com/

### View list of connected orgs
sfdx force:org:list

### Set the alias for the org
sf alias set my-scratch-org=test-sadbiytjsupn@example.com
sf alias set JKDevOrg=jkdevorg@kinfolkmedia.com

### Open an Org using Alias
sf org:open -u JKDevOrg

### In VSCode, Set Default Org
Click on Text in bottom corner
SFDX: Set a Default Org
In command, select org from list

# Sync metadata from Org and Set up Git Repository
### Create Package.xml
* SDFX Package.xml Generator
* Select Metadata Types
* Apex class
* Apex component
* Apex page
* Apex Trigger
* Custom object
* Flow 
* Flow category
* FlowDefinition
* Global value set
* ListView
* PermissionSet
* Profile
* Standard Value Set
* Static Resource

## Download metadata from org
Right click on package.xml file
SFDX: Retrieve source in Manifest from org






