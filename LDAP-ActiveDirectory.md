# LDAP for Active Directory

## Active Directory 2012
Here is an example config for Active Directory 2012. You will need to have created a user that RatticDB can bind as to query the directory. You should also create a staff group and modify that setting to include the relevent users.

    # LDAP Settings
    uri = 'ldap://windows01'
    binddn = 'rattic@win.int.tildaslash.com'
    bindpass = 'R4tticP4ss'
    userbase = cn=users,dc=win,dc=int,dc=tildaslash,dc=com
    userfilter = (sAMAccountName=%(user)s)
    groupbase = cn=users,dc=win,dc=int,dc=tildaslash,dc=com
    groupfilter = (objectClass=group)
    grouptype = ActiveDirectoryGroupType
    staff = 'CN=Staff,CN=Users,DC=win,DC=int,DC=tildaslash,DC=com'
    requirecert = False,
