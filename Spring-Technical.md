#### Controllers
The app has three Controllers: TeacherController, AdminController, and MainController.  Teacher and admin controllers handle routes as you would expect them to, and MainController handles all the rest, which is mostly the login, welcome, and student evaluation routes.

#### Security
Basic authentication based security has been implemented, which prevents a student and teacher from accessing administrative routes.  While the database is set up to allow multiple Authorities per user, at this time the app only allows one per user.  So an admin is an admin, a teacher is a teacher, and a student is a student.  There are a LOT of things I would have liked to get done, but time constraints limited my ability to make everything exactly the way I would have liked!

Below: the SecurityConfiguration class
![](https://res.cloudinary.com/umechan-cloud/image/upload/v1506613631/Screenshot_from_2017-09-28_11-46-26_qjvpht.png)

#### Email Service
`it.ozimov.springboot.mail.service.EmailService` is used to send emails from the TeacherController.  Two methods were written to construct email attachements: one to create a CSV file of attendances for a particular class, the other similarly to create a CSV file for evaluations for a given teacher.  Another method sends the email to whatever administrator was selected in the send email HTML form.

Below: the method that creates and returns an `EmailAttachment` containing student attendance data
![](https://res.cloudinary.com/umechan-cloud/image/upload/v1506614186/Screenshot_from_2017-09-28_11-55-42_l48bub.png)

Below: the method that sends the email
![](https://res.cloudinary.com/umechan-cloud/image/upload/v1506614498/Screenshot_from_2017-09-28_12-00-51_axforl.png)
