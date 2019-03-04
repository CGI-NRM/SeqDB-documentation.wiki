# Introduction
This document is intended for administrators and users of SeqDB.
The purpose of this document is to be able to handle users, accounts and groups.


# People & Accounts

## People
More detail about specific people (First/Last/Middle name). An Account links to a People record (The owner of the Account).

* Log in to the SeqDB-application
* Header-Menu: Choose 'Administration' / 'View People'
* Press the 'Add User'-button
  - Mandatory:
  - Mandatory: 

## Accounts

The users account with account name, API key, account expiration date, last login, etc.
Only admin users can create new Accounts for new users.

* Log in to the SeqDB-application
* Header-Menu: Choose 'Administration' / 'View Accounts'

# AccountsGroups and Groups

## AccountsGroups
aka "User Permissions". These are linking records between Accounts and Groups. Each AccountsGroups record states a user's set of permissions for the linked Group. A user can have separate permissions for read, write, delete, create. A user can be an "admin" of a group, meaning they are allowed to add/remove/edit other users' permissions for that group's data.
Admin status on a group is separate from admin status on the entire application.

## Groups
A group of users who share data. Many of the records in SeqDB link to a Group, meaning that record belongs to that Group. A user must have read permission on a group in order to see the data belonging to that group. Same with write/create/delete permissions, the user must have the correct permission on a Group to perform that operation on a Group's data.
An Account has an "AccountType”, it is either "User" or "Admin", which is the user's role for the entire application. Admin accounts are treated as if they have all permissions on every group, so certain listing pages will show you all records, even from Groups you're not a member of.

#Projects
These are "Project tags". Some records can have project tags linked to them. You can then filter lists using a "Filter by Project" dropdown menu.
The purpose of project tags is to organize records of various types by project, and you can look at a project’s statistics from the “Reporting Dashboard” linked from the main menu.

#An example setup using all the entities mentioned
An instance of SeqDB is created with a default Admin user.
The Admin user creates new Accounts for other users of the application. Each user will automatically be the Group-level admin of a Group named after their Account Name.
Users can give user permissions ( read/write/create/delete ) for their group to other users, including Group-level admin permissions.
Users can decide to submit and read data using a team leader’s Group, or a SeqDB-level admin can make a new group with a more appropriate team name for that group of users to use.
