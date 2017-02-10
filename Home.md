Welcome to the oauth2_proxy wiki!

To Do:

Azure Group Membership

We should be able to use the following API endpoints to
https://graph.microsoft.io/en-us/docs/api-reference/v1.0/api/user_getmembergroups
https://graph.microsoft.io/en-us/docs/api-reference/v1.0/api/user_checkmembergroups

List of Groups (Transitive)
POST
Body: { security: true }
```
POST https://graph.microsoft.com/v1.0/me/getMemberGroups
Content-type: application/json
Content-length: 33

{
  "securityEnabledOnly": true
}
```

Check Membership (Transitive)
```
POST https://graph.microsoft.com/v1.0/me/checkMemberGroups
Content-type: application/json
Content-length: 44
```
{
  "groupIds": [
    "groupIds-value"
  ]
}
```