
Namespace: StumpLugApp.Bus  
Assembly: STARS.exe

---  
Represents a Student within the application
##Inheritance Hierarchy
System.Object  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; StumpLugApp.Bus.Student

---
##Syntax
`public partial class Student`

---
##Properties
|Name|Type|Description|
|---|---|---|
| id | ID | a string representing the unique student identification |
| firstName | FirstName | a string representing the student's first name |
| lastName | LastName | a string representing the students last name |
| courses | Courses | represents a List of Course the student has taken |
| id | IdFormatted | represents a formatted Student.ID |

---
##Methods
|Name|Return Type|Description|
|---|---|---|
| public Student(StudentArgs data) | string | Copies the deserialized json data into a student | 

---
##Search Methods
|Name|Return Type|Description|
|---|---|---|
| public static Student | string | Returns student with specific matching id| 

---
##Syntax
`public class Student`

---
##Properties
|Name|Type|Description|
|---|---|---|
| students | Student | represents a List of Student objects|

---
##Methods
|Name|Return Type|Description|
|---|---|---|
| public Students() | List | initializes a List of StudentArgs into Students.students  | 

---
##Search Methods
|Name|Return Type|Description|
|---|---|---|
| public static List<Student> SearchStudentsGeneral(search) | string | Takes a list of students and returns a list in which all students have a first name, last name, or id that contains the search string | 

---
