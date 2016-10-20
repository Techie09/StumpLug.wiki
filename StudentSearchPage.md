
Namespace: StumpLugApp.UI  
Assembly: STARS.exe
 
---  
Represents a Student Search Page
##Inheritance Hierarchy
System.Object  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; StumpLugApp.UI.SearchStudentPage 

---
##Syntax
`class SearchStudentPage : SearchPage`

---
##Properties
|Name|Type|Description|
|---|---|---|
| columnFormat | string |  | 

---
##Methods
|Name|Return Type|Description|
|---|---|---|
| public override void OnLoad() | void | override OnLoad to set pageTitle and content | 
| public override void DisplayResults() | void | override Display Results to show students found and to select a specific student to display details |
| public void FoundOneStudent(ViewStudentPage page, Student student) | void | handles displaying one student |
| public void FoundManyStudents(viewStudentPage page, List<Student> students) | void | Handles select one Student from many found |


---