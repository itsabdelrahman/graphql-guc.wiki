## REST API

### Authentication

All API calls require [basic authentication](https://en.wikipedia.org/wiki/Basic_access_authentication#Client_side).
Example: if your username is `john.doe` & your password is `12345`, then your HTTP `Authorization` header should look like this: `Basic Z3VjaWFuOjEyMzQ1`.

### REST API Calls

#### Login

<pre><b>GET</b> http://guc-api.herokuapp.com/api/<b><i>login</i></b></pre>

Response:
```javascript
{  
   "error": null,
   "data": {  
      "authorized": true
   }
}
```
or
```javascript
{  
   "error": null,
   "data": {  
      "authorized": false
   }
}
```

***

#### Coursework

<pre><b>GET</b> http://guc-api.herokuapp.com/api/<b><i>coursework</i></b></pre>

Response:
```javascript
{  
   "error": null,
   "data": [  
      {
         "course": "Embedded System Architecture",
         "grades": [  
            {  
               "module": "Assignment 1",
               "point": "9.75",
               "maxPoint": "10"
            },
            ...
         ]
      },
      ...
   ]
}
```

***

#### Midterms

<pre><b>GET</b> http://guc-api.herokuapp.com/api/<b><i>midterms</i></b></pre>

Response:
```javascript
{  
   "error": null,
   "data": [  
      {  
         "course": "Analysis and Design of Algorithms",
         "percentage": "41.25"
      },
      ...
   ]
}
```

***

#### Attendance

<pre><b>GET</b> http://guc-api.herokuapp.com/api/<b><i>attendance</i></b></pre>

Response:
```javascript
{  
   "error": null,
   "data": [  
      {  
         "course": "Computer Graphics",
         "level": "1"
      },
      ...
   ]
}
```

***

#### Exams Schedule

<pre><b>GET</b> http://guc-api.herokuapp.com/api/<b><i>exams</i></b></pre>

Response:
```javascript
{
   "error": null,
   "data": [
      {
         "course": "Analysis and Design of Algorithms",
         "dateTime": "2016-10-24T16:00:00Z",
         "venue": "Exam hall 2",
         "seat": "E6"
      },
      ...
   ]
}
```