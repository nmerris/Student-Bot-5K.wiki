## Master course list
An admin is presented with a list of all currently active courses after logging in.  This summary table allows the admin to easily access important information with a single mouse click:
* Details about each course
* Number of students registered, and each student's details
* Number of student evaluations and a summary table of all evals for each course
* Number of information requests, and their details
* Log a new information request

Note that the student evaluations for each course are anonymous.. not even the database administrator can tie an evaluation back to a particular student.  This is by design, so that students will feel free to be honest when submitting their evaluations.

#### Log information request
If someone contacts the college and wants to know more information about a specific course, an admin can log this.  The log contains contact info about the incoming request, and if the request comes from an existing student, the log can be tied to that student.  Each log can be edited and/or deleted.  A summary table of all logs for a single course is available.

Below: confirmation dialog after logging an info request from an existing student
![](https://res.cloudinary.com/umechan-cloud/image/upload/v1506602447/Screenshot_from_2017-09-28_08-38-28_rs38qi.png)

## Add a new course
An admin can create a new course by specifying a Course Registration Number (CRN), name, and a start and end date.  An existing teacher must be assigned to the course.  The Course can be edited later, or deleted.  Deleted courses stay in the database and are marked with a 'deleted' flag, so a record of all previously active courses can be viewed.  After a teacher is assigned to a course, the course will be appear in that teacher's home page after they log in.

## Copy an existing course
Frequently the same course may be offered on different dates with possibly different teachers.  This system provides a convenient way for an admin to copy an existing course: the name and CRN number is preserved, but the dates and teacher may be changed.  The copied course is treated as a separate record in the database.

## Teacher evaluations, student list, inactive courses
* An admin can view a list of all evaluations for each _teacher_.  Note evaluations can also be viewed for each _course_ from the master course list.
* An admin can also view a list of all students, and view which courses each student is registered in.
* A list of inactive courses is available.