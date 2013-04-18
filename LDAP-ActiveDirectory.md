# LDAP for Active Directory

## Active Directory 2012
Here is an example config for Active Directory 2012. You will need to have created a user that RatticDB can bind as to query the directory. You should also create a staff group and modify that setting to include the relevent users.

    # LDAP Settings
    AUTH_LDAP_SERVER_URI = 'ldap://windows01'
    AUTH_LDAP_BIND_DN = 'rattic@win.int.tildaslash.com'
    AUTH_LDAP_BIND_PASSWORD = 'R4tticP4ss'
    AUTH_LDAP_USER_SEARCH = LDAPSearch('cn=users,dc=win,dc=int,dc=tildaslash,dc=com', ldap.SCOPE_SUBTREE, '(sAMAccountName=%(user)s)',)
    AUTH_LDAP_GROUP_SEARCH = LDAPSearch('cn=users,dc=win,dc=int,dc=tildaslash,dc=com', ldap.SCOPE_SUBTREE, '(objectClass=group)')
    AUTH_LDAP_GROUP_TYPE = ActiveDirectoryGroupType()
    AUTH_LDAP_STAFF_GROUP = 'CN=Staff,CN=Users,DC=win,DC=int,DC=tildaslash,DC=com'
    
    AUTH_LDAP_GLOBAL_OPTIONS = {
        ldap.OPT_X_TLS_REQUIRE_CERT: False,
        ldap.OPT_REFERRALS: False,
    }
