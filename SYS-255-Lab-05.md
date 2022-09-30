Creation of OUs, Users, and Groups
In the Active Directory Users and Computers panel opened up from the Server Manager, one organizational unit was added directly under the domain, by the name of "SYS255". Sub-OUs were then added by the names of "Accounts", "Computers", and "Groups". The lists below give a basic overview of the users, groups, and computers added to each organizational unit. Note that some of the objects were created, and others moved from previous locations, specified below.

Accounts Three new users were added to the accounts OU, each with the name listed below.

User alice
User bob
User charlie
Computers Only one computer was added to the computers OU. This device was the Workstation from previous labs and was moved from the domain computers folder to this OU.

WKS01-James
Group One group was created and added to the groups OU. The purpose of this group was to hold users that could then have settings applied to them regarding their desktop display. Two of the three new users, alice and bob, were added to this group.

custom-desktop
Group Policy configuration
To add actual settings, called in sum a "policy", the Group Policy Management panel was opened from Server Manager. A group policy object was then added to the SYS255 OU and set to contain only the new custom-desktop group and domain computers (authenticated users was removed). The last step before actual policy addition was to deny domain users from applying the group policy.

User policy - recycle bin removal
As practice, a single policy was added to the user configuration using the Group Policy Management Editor opened via right click on the desired OU). Under the desktop settings, the option for "Remove Recyle Bin icon from Desktop" was enabled. This made it so that when the users from the "custom-desktop" group login to a system, the Recycle Bin icon normally found in the top left hand corner was no longer present.

Computer policy - last login data removal
As practice a single policy was added to the computer configuration using the Group Policy Management Editor. Under the security options, the setting for "Interactive logon: Don't display last signed-in" was set to enabled. This prevents the last signed-in user from being shown on the login screen, which is both less annoying and is more secure since a new user will not know who was there before them.

