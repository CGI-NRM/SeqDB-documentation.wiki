# History of this page

| Date          | SeqDB-version           | changes  | name |
| ------------- |:-------------:| -----:| -----:|
| 2020-01-23    | 3.37-SNAPSHOT       | derived from use-case 1| Ingimar E|
|               |               |    ||
|               |               |     || 

***

# Constraints
1. You need to have an Account to be able to use the system.
2. The system can only be used inside the NRM-network.

# Step-by-Step on how to Import to SeqDB
Import is done through 2 Excel-files

## Pre-requirements that have to be met before you import 
You **must** configure the following in SeqDB before you start importing your samples.

### Administration -> People and Account
Adding staff and _linking_ that staff to an account (3 types of Account: 'Admin'/'User' and 'Guest')

1. **People**: Add Users -> mandatory-fields are = 'First Name' & 'Last Name'
2. **Account**: Add Account -> mandatory-fields are = 'Account Name', Password, expiry-date and link-to-User

### Groups
1. Create a group

for instance: the Labb has 'DNA-LAB' and CGI has 'DNA-CGI'

### Storage


1. Import is done via Excel-templates
2. You always need to install 2 excel-files in a specific order
3. First you import the specimen-file
4. Then you import the sample-file