
**Namespace:** StumpLugApp.Bus

**Assembly:** STARS.exe

---  
Represents a Course that can be taken
##Inheritance Hierarchy
System.Object  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   StumpLugApp.Bus.Course

---
##Syntax
`public partial class Course`

---
##Properties
|Name|Type|Description|
|---|---|---|
| id | ID | representing the unique course Identity | 
| number | Number | representing the course level within a department |
| name | Name | representing the course name |
| credits | Credits | representing how many hours the course is worth |
| courseType | CourseType | representing the type of course |


---
##Methods
|Name|Return Type|Description|
|---|---|---|
| public Course() |  | Initializes a Course using the CourseArgs Method" | 
| public Deserializer(CourseArgs data) | void | Copies CourseArgs data into a Course Object |
| public override ToString() | string | Returns the Course |
---
##Search Methods
|Name|Return Type|Description|
|---|---|---|
|public static Course() GetCourseById(string idFind)| string | Returns Course with specific matching id |
---
##Syntax
`public class Courses`


---
##Methods
|Name|Return Type|Description|
|---|---|---|
|public Courses(list<CourseArgs>args)| List | Initializes courses using a list of courseargs objects |
|public override string ToString() | string | returns string "Courses" |

---
##Search Methods
|Name|Return Type|Description|
|---|---|---|
|public static SearchCourseGeneral()| string | Takes a list of courses and returns a list in which all courses have a name, id, or number that contains the search string.|

##Enums
##CourseType
Description: Descibes the course types available

|Name|Description|
|---|---|
| Core | Core |
| Gen_ED | General Education |
| ELECTIVE | Elective |