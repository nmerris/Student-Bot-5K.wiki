#### Database Map
![](https://res.cloudinary.com/umechan-cloud/image/upload/v1506608388/Screenshot_from_2017-09-28_10-18-59_j4qwjx.png)

All data is stored in the above tables.  With a solid database design, my team was able to adapt to changing project requirements with little additional effort.  As you can see from the map, course and person are the stars of the show, with various other tables having one to many relationships to both of them.  Two many to many relationships were used: person-authority and course-person.  We used Spring's CrudRepository interface to access the data.

Below: the CrudRepository implementation for the course table
![](https://res.cloudinary.com/umechan-cloud/image/upload/v1506611580/Screenshot_from_2017-09-28_11-09-30_xuuem0.png)