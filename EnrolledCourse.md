
Namespace:StumpLugApp.Bus
Assembly: STARS.exe

---  
Represents a Course a Student is Enrolled in
##Inheritance Hierarchy
System.Object  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; StumpLugApp.Bus.EnrolledCourse

---
##Syntax
`public partial class Enrolled Course`

---
##Properties
|Name|Type|Description|
|---|---|---|
| info | Info | represents the data | 
| courseID | CourseID | represents the course |
| semester | Semester | represents a of the course the student has taken |
| year | Year | represents the year the student took the course |
| grade | Grade | represents the grade earned |

---
##Methods
|Name|Return Type|Description|
|---|---|---|
| public EnrolledCourse(args) | string | initializes the EnrolledCourseArgs data into the EnrolledCourse object| 
| public SemesterType(semesterName) | string | determines which SemesterType base on the semesterName |

---
##Enums
##Name of SemesterType
Description: Represents the different types of semesters

|Name|Description|
|---|---|
| FALL | Fall |
| SPRING | Spring |
| SUMMER | Summer |

---
##Enums
##Name of LetterGrade
Description: Represents different grades that can be earned for a course

|Name|Description|
|---|---|
| A | A |
| B | B |
| C | C |
| D | D |
| F | F |
| I | Incomplete|
| W | Withdraw |
---