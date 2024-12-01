## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Unauthorized"
    }
    ```

### Get the Current User (Teacher)

Returns the information about the current teacher user that is logged in.

* Require Authentication: false
* Request
  * Method: GET
  * Route path: /api/auth
  * Body: none

* Successful Response when there is a logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "user": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith",
            "email": "john.smith@gmail.com",
            "username": "JohnSmith",
            "type": "teacher",
            "teacher": {
                "id": 1,
                "user_id": 1,
                "primary_grade": 6,
                "primary_subject": "Math"
            }
        }
    }
    ```

### Get the Current User (Student)

Returns the information about the current student user that is logged in.

* Require Authentication: false
* Request
  * Method: GET
  * Route path: /api/auth
  * Body: none

* Successful Response when there is a logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 2,
        "firstName": "Jane",
        "lastName": "Smith",
        "email": "jane.smith@gmail.com",
        "username": "JaneSmith",
        "type": "student",
        "student": {
            "id": 1,
            "grade": 6
        }
      }
    }
    ```

### Log In a User (Teacher)

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * Route path: /api/auth/login
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "credential": "john.smith@gmail.com",
        "password": "secret password",
        "type": "teacher",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith",
        "type": "teacher",
        "teacher": {
            "id": 1,
            "user_id": 1,
            "primary_grade": 6,
            "primary_subject": "Math"
        }
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request", 
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Log In a User (Student)

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * Route path: /api/auth/login
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "credential": "jane.smith@gmail.com",
        "password": "secret password",
        "type": "student",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 2,
        "firstName": "Jane",
        "lastName": "Smith",
        "email": "jane.smith@gmail.com",
        "username": "JaneSmith",
        "type": "student",
        "student": {
            "id": 1,
            "grade": 6
        }
      }
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User (Teacher)

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * Route path: /api/auth/signup
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith",
        "password": "secret password",
        "type": "teacher",
        "primary_grade": 6,
        "primary_subject": "Math"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith",
        "type": "teacher",
        "teacher": {
            "id": 1,
            "user_id": 1,
            "primary_grade": 6,
            "primary_subject": "Math"
        }
    }
    ```

* Error response: User already exists with the specified email or username
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists",
        "username": "User with that username already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

### Sign Up a User (Student)

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * Route path: /api/auth/signup
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "firstName": "Jane",
        "lastName": "Smith",
        "email": "jane.smith@gmail.com",
        "username": "JaneSmith",
        "password": "secret password",
        "type": "student",
        "grade": 6
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 2,
        "firstName": "Jane",
        "lastName": "Smith",
        "email": "jane.smith@gmail.com",
        "username": "JaneSmith",
        "type": "student",
        "student": {
            "id": 1,
            "grade": 6
        }
      }
    }
    ```

* Error response: User already exists with the specified email or username
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists",
        "username": "User with that username already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request", 
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

## CLASSES

### Get all User Classes (Teacher) - Dashboard Page

Returns all teacher classes.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: /api/classes
  * Body: None

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "Classes": [
            {
                "id": 1,
                "teacher_id": 1,
                "name": "6th Grade Math - 1st Period",
                "subject": "Math",
                "grade": 6,
                "period": 1,
                "room": 103,
                "numStudents": 24
            },
            {
                "id": 2,
                "teacher_id": 1,
                "name": "6th Grade Math - 2nd Period",
                "subject": "Math",
                "grade": 6,
                "period": 2,
                "room": 103,
                "numStudents": 26
            },
            {
                "id": 3,
                "teacher_id": 1,
                "name": "6th Grade Math - 3rd Period",
                "subject": "Math",
                "grade": 6,
                "period": 3,
                "room": 103,
                "numStudents": 22
            },
        ]
    }
    ```

### Get all User Classes (Student) - Dashboard Page

Returns all student classes.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: /api/classes
  * Body: None

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "Classes": [
            {
                "id": 1,
                "teacher_id": 1,
                "teacher": "Mr Smith",
                "name": "Math - 1st Period",
                "subject": "Math",
                "grade": 6,
                "period": 1,
                "room": 103,
                "current_grade": 95
            },
            {
                "id": 4,
                "teacher_id": 2,
                "teacher": "Ms Garcia",
                "name": "English - 2nd Period",
                "subject": "English",
                "grade": 6,
                "period": 2,
                "room": 204,
                "current_grade": 81
            },
            {
                "id": 5,
                "teacher_id": 3,
                "teacher": "Mrs. Henry",
                "name": "Science - 3rd Period",
                "subject": "Science",
                "grade": 6,
                "period": 3,
                "room": 301,
                "current_grade": 87
            },
            
        ]
    }
    ```

### Get Class by ID (Teacher) - Grade Book Page

Returns teacher's class by ID with all the information needed for the grade book page.

* Require Authentication: true (teacher only)
* Request
  * Method: GET
  * Route path: /api/classes/:classId
  * Body: None

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "class": {
            "id": 1,
            "teacher_id": 1,
            "name": "6th Grade Math - 1st Period",
            "subject": "Math",
            "grade": 6,
            "period": 1,
            "room": 103,
            "students": [
                {
                    "id": 1,
                    "firstName": "Jane",
                    "lastName": "Smith"
                },
                {
                    "id": 2,
                    "firstName": "Harry",
                    "lastName": "Potter"
                },
                {
                    "id": 3,
                    "firstName": "Hermione",
                    "lastName": "Granger"
                },
                {
                    "id": 4,
                    "firstName": "Ronald",
                    "lastName": "Weasly"
                },
                {
                    "id": 5,
                    "firstName": "Nevile",
                    "lastName": "Longbottom"
                },
            ],
            "assignments": [
                {
                    "id": 1,
                    "class_id": 1,
                    "name": "Multiplication CW 1",
                    "type": "W",
                    "quarter": 1,
                    "due_date": "2021-11-19",
                    "grades": [
                        {
                            "id": 1,
                            "assignment_id": 1,
                            "student_id": 1,
                            "grade": 100
                        },
                        {
                            "id": 2,
                            "assignment_id": 1,
                            "student_id": 2,
                            "grade": 90
                        },
                        {
                            "id": 3,
                            "assignment_id": 1,
                            "student_id": 3,
                            "grade": 100
                        },
                        {
                            "id": 4,
                            "assignment_id": 1,
                            "student_id": 4,
                            "grade": 70
                        },
                        {
                            "id": 5,
                            "assignment_id": 1,
                            "student_id": 5,
                            "grade": 75
                        },
                    ]
                },
                {
                    "id": 2,
                    "class_id": 1,
                    "name": "Multiplication HW 1",
                    "type": "W",
                    "quarter": 1,
                    "due_date": "2021-11-19",
                    "grades": [
                        {
                            "id": 6,
                            "assignment_id": 2,
                            "student_id": 1,
                            "grade": 80
                        },
                        {
                            "id": 7,
                            "assignment_id": 2,
                            "student_id": 2,
                            "grade": 0
                        },
                        {
                            "id": 8,
                            "assignment_id": 2,
                            "student_id": 3,
                            "grade": 100
                        },
                        {
                            "id": 9,
                            "assignment_id": 2,
                            "student_id": 4,
                            "grade": 0
                        },
                        {
                            "id": 10,
                            "assignment_id": 2,
                            "student_id": 5,
                            "grade": 80
                        },
                    ]
                },
            ]
        }
    }
    ```

### Get Class by ID (Student) - Grade Page

Returns student's class by ID with all information for the grade page.

* Require Authentication: true 
* Request
  * Method: GET
  * Route path: /api/classes/:classId
  * Body: None

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "class": {
            "id": 1,
            "teacher_id": 1,
            "teacher": "Mr Smith",
            "name": "Math - 1st Period",
            "subject": "Math",
            "grade": 6,
            "period": 1,
            "room": 103,
            "current_grade": 95,
            "assignments": [
                {
                    "id": 1,
                    "class_id": 1,
                    "name": "Multiplication CW 1",
                    "type": "W",
                    "quarter": 1,
                    "due_date": "2021-11-19",
                    "grade": 100
                },
                {
                    "id": 2,
                    "class_id": 1,
                    "name": "Multiplication HW 1",
                    "type": "W",
                    "quarter": 1,
                    "due_date": "2021-11-19",
                    "grade": 80
                }
            ]
        }
    }
    ```

### Create Class

Creates new class.

* Require Authentication: true (teacher only)
* Request
  * Method: POST
  * Route path: /api/classes
  * Body: 

    ```json
    {
        "teacher_id": 1,
        "name": "Math - 4th Period",
        "subject": "Math",
        "grade": 6,
        "period": 4,
        "room": 103
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "class": {
            "id": 7,
            "teacher_id": 1,
            "name": "Math - 4th Period",
            "subject": "Math",
            "grade": 6,
            "period": 4,
            "room": 103,
            "numStudents": 0
        },
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "name": "Name address is required",
        "subject": "Subject is required",
        "grade": "Grade is required",
        "period": "Period is required",
        "room": "Room is required"
      }
    }
    ```

### Edit Class

Edits class by ID.

* Require Authentication: true (teacher only)
* Request
  * Method: GET
  * Route path: /api/classes/:classId
  * Body: 

    ```json
    {
        "teacher_id": 1,
        "name": "Math - 5th Period",
        "subject": "Math",
        "grade": 6,
        "room": 103,
        "period": 4,
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "class": {
            "id": 7,
            "teacher_id": 1,
            "name": "Math - 5th Period",
            "subject": "Math",
            "grade": 6,
            "period": 5,
            "room": 103,
            "numStudents": 0
        },
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "name": "Name address is required",
        "subject": "Subject is required",
        "grade": "Grade is required",
        "period": "Period is required",
        "room": "Room is required"
      }
    }
    ```

* Error response: Couldn't find a Spot with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Class couldn't be found"
    }
    ```

### Delete Class

Deletes class by ID.

* Require Authentication: true (teacher only)
* Request
  * Method: GET
  * Route path: /api/classes/:classId
  * Body: None

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Delete Successful"
    }
    ```

* Error response: Couldn't find a Spot with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Class couldn't be found"
    }
    ```

## ASSIGNMENTS

### Create Assignment

Creates class assignment.

* Require Authentication: true (teacher only)
* Request
  * Method: POST
  * Route path: /api/classes/:classId/assignments
  * Body: 

    ```json
    {
        "name": "Multiplication Quiz",
        "type": "Q",
        "quarter": 1,
        "due_date": "2021-11-19",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "assignment": {
        "id": 8,
        "classId": 1,
        "name": "Multiplication Quiz",
        "type": "Q",
        "quarter": 1,
        "due_date": "2021-11-19",
      }
    }
    ```

* Error response: Couldn't find a class with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Class couldn't be found"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "name": "Name is required",
        "type": "Type is required",
        "quarter": "Quarter is required",
        "due_date": "Due date is required",
      }
    }
    ```

### Edit Assignment

Edits class assignment by ID.

* Require Authentication: true (teacher only)
* Request
  * Method: PUT
  * Route path: /api/assignments/:assignmentId
  * Body: 

    ```json
    {
        "name": "Multiplication Test",
        "type": "T",
        "quarter": 1,
        "due_date": "2021-11-19",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "assignment": {
        "id": 8,
        "classId": 1,
        "name": "Multiplication Test",
        "type": "T",
        "quarter": 1,
        "due_date": "2021-11-19",
      }
    }
    ```

* Error response: Couldn't find a assignment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Assignment couldn't be found"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "name": "Name is required",
        "type": "Type is required",
        "quarter": "Quarter is required",
        "due_date": "Due date is required",
      }
    }
    ```

### Delete Assignment

Deletes class assignment by ID.

* Require Authentication: true (teacher only)
* Request
  * Method: DELETE
  * Route path: /api/assignments/:assignmentId
  * Body: None

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Delete Successful"
    }
    ```

* Error response: Couldn't find a assignment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Assignment couldn't be found"
    }
    ```

## GRADES

### Create Grade

Creates new grade.

* Require Authentication: true (teacher only)
* Request
  * Method: POST
  * Route path: /api/assignments/:assignmentId
  * Body: 

    ```json
    {
      "student_id": 6,
      "grade": 90
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "grade": {
            "id": 9,
            "assignment_id": 1,
            "student_id": 6,
            "grade": 90
        }
    }
    ```

* Error response: Couldn't find a assignment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Assignment couldn't be found"
    }
    ```

* Error response: Couldn't find a student with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Student couldn't be found"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "grade": "Grade is required"
      }
    }
    ```

### Edit Grade

Edits grade by ID.

* Require Authentication: true (teacher only)
* Request
  * Method: PUT
  * Route path: /api/grades/:gradeId
  * Body: 

    ```json
    {
        "grade": 85
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "grade": {
            "id": 9,
            "assignment_id": 1,
            "student_id": 6,
            "grade": 90
        }
    }
    ```

* Error response: Couldn't find a grade with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Grade couldn't be found"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
        "grade": "Grade is required"
      }
    }
    ```

### Delete Grade

Deletes grade by ID.

* Require Authentication: true (teacher only)
* Request
  * Method: GET
  * Route path: /api/grades:gradeId
  * Body: None

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Delete Successful"
    }
    ```

* Error response: Couldn't find a grade with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Grade couldn't be found"
    }
    ```