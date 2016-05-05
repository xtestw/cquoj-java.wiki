##About User
### login
url: /user/login

request param:
|  name    | type   |     |
|----------|--------|-----|
| username | string |     |
| password | string |     |
| cksave   | int    |     |
| login    | string |     |

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

response param:

- code int       1->success/0->failed
- msg  string    "No Such User!"/"Wrong password!"/"Success..." 