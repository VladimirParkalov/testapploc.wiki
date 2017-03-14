Welcome to the testapploc wiki!

It is just test application.

# How to install.

* You should have working web server:
1. php7 or higher (enable mcrypt)
2. Mysql or MariaDB : mysqlnd 5.0.12-dev - 20150407
3. Apache Version: Apache/2.4.25 (Win32) OpenSSL/1.0.2j PHP/7.1.1
4. CakePHP 3.4 (you can install framework using composer: this manual - [CakePhp install](https://book.cakephp.org/3.0/en/quickstart.html))
5. You should create the database for example 'testapp' and extract archive 'testapp.sql'.
6. You should write your pass and name database in app\config\app.php (default: user root, pass is empty)
7. You should create a virtual host in your server for example(localhost on windows): 
 
> <VirtualHost *:80>  
>
   >ServerAdmin webmaster@testapp.loc
>
   >DocumentRoot "C:/xampp/htdocs/testapploc/"
>
   >ServerName testapp.loc
>
   >ServerAlias www.testapp.loc
>
   >ErrorLog "logs/testapploc.com-error.log"
>
   >CustomLog "logs/testapploc-access.log" common
>
>  </VirtualHost>  


# How to using.
## Web interface:
1. testapp.loc/ - Looking students by the number of the course.
   You should type number of course in the field 'Course ID' and press button "Get Students" 
2. testapp.loc/courses
   You can view a list of courses, create the unique course, edit course and view the course.
3. testapp.loc/students
   You can view a list of students, create the unique student, edit student and view the student.
4. testapp.loc/teachers
   You can view a list of teachers, create the unique teacher, edit teacher and view the teacher.

## API:
1. testapp.loc/api/courses - you get JSON format all courses and related students.

>

    {
    "course": [
        {
            "id": 3,
            "name": "It support",
            "start_date": "2014-06-09T04:04:00+00:00",
            "students": [
                {
                    "id": 19,
                    "first_name": "test 6",
                    "last_name": "test1"
                },
                {
                    "id": 20,
                    "first_name": "test 1",
                    "last_name": "test1"
                }
            ]
        },
        {
            "id": 4,
            "name": "marketing",
            "start_date": "2018-04-03T03:03:00+00:00",
            "students": [
                {
                    "id": 19,
                    "first_name": "test 6",
                    "last_name": "test1"
                },
                {
                    "id": 21,
                    "first_name": "test 1",
                    "last_name": "test1"
                }
            ]
        },

    ...............

2. testapp.loc/api/courses/3 - you get JSON format course number 4 and all related students

>
    {
    "course": [
        {
            "id": 3,
            "name": "It support",
            "start_date": "2014-06-09T04:04:00+00:00",
            "students": [
                {
                    "id": 19,
                    "first_name": "test 6",
                    "last_name": "test1"
                },
                {
                    "id": 20,
                    "first_name": "test 1",
                    "last_name": "test1"
                }
            ]
        }
      ]
   }

