## Customer Service

### Create user


POST ```http://45.141.103.134:8090/api/v1/customers/create```

```json
{
 "firstName":"servertest",
 "lastName":"servertest", 
 "email":"servertest@test.com", 
 "enabled":"true", 
 "username":"servertest", 
 "password": "servertest"
}
```
**authorization**: none

**response**: CODE 201 CREATED

---

### Test request

GET ```http://45.141.103.134:8090/api/v1/customers/test```

**authorization**: bearer access token 

**response**: CODE 200 OK

**payload**: test data






