Care was taken to validate form input as necessary.  Most inputs are validated using `javax.validation.constraints` and/or `org.hibernate.validator.constraints`.  As necessary, manual validation was done.  As such, the database contains clean data throughout.  A messages.properties file was used to specify custom validation messages.

Below: admin attempts to enter a course with a start date that is after it's end date
![](https://res.cloudinary.com/umechan-cloud/image/upload/v1506683518/Screenshot_from_2017-09-29_07-11-20_zxcndw.png)