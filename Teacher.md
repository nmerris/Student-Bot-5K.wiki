## My classes
After logging in, a teacher is presented with a list of all the courses they are currently teaching.  From this table, the teacher can view all the anonymous student evaluations for each course, and see a summary of all the students registered in each of their courses.  Note that the teacher can view evaluations for courses they have taught in the past, but are no longer active.  This is desirable because a teacher would want to adjust over time, so having a record of all past course evaluations would be useful.

#### Register new students
Project specifications required that students should be able to register themselves for each course.  The idea is that a tablet would be passed around the room on the first day of class, and each student would enter their first and last name, email address, and contact number.  If the student is currently in the system, they will simply be registered in the course.  If they are a new student, they can register for the first time.  All new students are given an automatically generated unique "M-Number", which is basically a student ID.  The timestamp is generated when the student registers for this course for the first time, so that admins and teachers have a record of when each student registered for each class.

Below: confirmation dialog after a new student registers for Java 101
![](https://res.cloudinary.com/umechan-cloud/image/upload/v1506602030/Screenshot_from_2017-09-28_08-33-14_uxlscl.png)

#### Take attendance
A teacher can take attendance for every student for every day for each of their classes.  The 'Present' radio button is checked by default, to make it more convenient for the teacher.

Below: attendance form for teacher Teddy Roosevelt's 4 day Safari Basics course
![](https://res.cloudinary.com/umechan-cloud/image/upload/v1506602984/Screenshot_from_2017-09-28_08-49-06_pm6ckk.png)

#### Send attendance and evaluation details
A teacher can send a summary (in CSV file format) of the attendance and course evaluation details to any admin in the system.  This actually sends a real email with a CSV attachment to the email address of the admin selected.  If you sign up with a new admin account, you will receive this email!  (It will come from my test account: umechan.dcat@gmail.com)