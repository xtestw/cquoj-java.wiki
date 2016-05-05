##About User
### login
- url: /user/login

- request param:

| name          | type          | explain      |
| ------------- |:-------------:| -----:|
| username      | string        |       |
| password      | string        |       |
| cksave        | int           |       |
| login         | string        |       |

- response param:


| name          | type          |  explain     |
| ------------- |:-------------:|:-----:|
|  code         | int           |  1->success/0->failed|
| msg           | string        |"No Such User!"/"Wrong password!"/"Success..." |
