# Stars #

## Type StumpLugApp.Bus.Course

 Represents a Course that can be taken 

 https://github.com/Techie09/StumpLug/wiki/Course 

---
#### Field StumpLugApp.Bus.Course.ID

 represents the [[|T:System.String]] "ID" 



---
#### Property StumpLugApp.Bus.Course.id

 a [[|T:System.String]] representing the unique course Identity Formatted as (Department)-([[|P:StumpLugApp.Bus.Course.number]])





---
#### Field StumpLugApp.Bus.Course.Number

 represents the [[|T:System.String]] "Number" 



---
#### Property StumpLugApp.Bus.Course.number

 a [[|T:System.String]] representing the course level within a department 



---
#### Field StumpLugApp.Bus.Course.Name

 represents the [[|T:System.String]] "Name" 



---
#### Property StumpLugApp.Bus.Course.name

 a [[|T:System.String]] representing the course name 



---
#### Field StumpLugApp.Bus.Course.Credits

 represents the [[|T:System.String]] "Credits" 



---
#### Property StumpLugApp.Bus.Course.credits

 a [[|T:System.String]] representing how many hours the course is worth 



---
#### Field StumpLugApp.Bus.Course.CourseType

 represents the [[|T:System.String]] "Course Type" 



---
#### Property StumpLugApp.Bus.Course.courseType

 a [[|T:System.String]] representing the type of course. 

[[|T:StumpLugApp.Bus.CourseTypes]]

---
#### Method StumpLugApp.Bus.Course.#ctor(StumpLugApp.Data.CourseArgs)

 Initializes a [[|T:StumpLugApp.Bus.Course]] using the [[|M:StumpLugApp.Bus.Course.Deserializer(StumpLugApp.Data.CourseArgs)]] Method 

|Name | Description |
|-----|------|
|args: |represents data needed to populate a [[|T:StumpLugApp.Bus.Course]]|
[[|T:StumpLugApp.Data.CourseArgs]]

---
#### Method StumpLugApp.Bus.Course.Deserializer(StumpLugApp.Data.CourseArgs)

 Copies [[|T:StumpLugApp.Data.CourseArgs]] data into a [[|T:StumpLugApp.Bus.Course]] Object 

|Name | Description |
|-----|------|
|data: |represents data needed to populate a [[|T:StumpLugApp.Bus.Course]]|
[[|T:StumpLugApp.Data.CourseArgs]]

---
#### Method StumpLugApp.Bus.Course.ToString

 Returns the [[|T:System.String]] "Course" 

**Returns**: "Course"



---
#### Method StumpLugApp.Bus.Course.GetCourseById(System.String)

 Returns Course with specific matching id. 

|Name | Description |
|-----|------|
|idFind: |a string value to search against strings|
**Returns**: 



---
## Type StumpLugApp.Bus.Courses

 Represents a collection of [[|T:StumpLugApp.Bus.Course]] objects 



---
#### Property StumpLugApp.Bus.Courses.courses

 Represents a [[|T:System.Collections.Generic.List`1]] of [[|T:StumpLugApp.Bus.Course]] objects 



---
#### Method StumpLugApp.Bus.Courses.#ctor(System.Collections.Generic.List{StumpLugApp.Data.CourseArgs})

 Initializes [[|P:StumpLugApp.Bus.Courses.courses]] using a [[|T:System.Collections.Generic.List`1]] of [[|T:StumpLugApp.Data.CourseArgs]] objects 

|Name | Description |
|-----|------|
|args: |represents data needed to populate a [[|T:System.Collections.Generic.List`1]] of [[|T:StumpLugApp.Bus.Course]] objects|
[[|P:StumpLugApp.Bus.Courses.courses]]

---
#### Method StumpLugApp.Bus.Courses.ToString

 Returns the [[|T:System.String]] "Courses" 

**Returns**: 



---
#### Method StumpLugApp.Bus.Courses.SearchCoursesGeneral(System.String)

 Takes a list of courses and returns a list in which all courses have a name, id, or number that contains the search string. 

|Name | Description |
|-----|------|
|search: ||
**Returns**: 



---
## Type StumpLugApp.Bus.CourseTypes

 Describes the course types available 

[[|P:StumpLugApp.Bus.Course.courseType]]

---
#### Field StumpLugApp.Bus.CourseTypes.CORE

 represents Core type of courses 



---
#### Field StumpLugApp.Bus.CourseTypes.GEN_ED

 represents General education type of courses 



---
#### Field StumpLugApp.Bus.CourseTypes.ELECTIVE

 represents Elective type of courses 



---
## Type StumpLugApp.Bus.EnrolledCourse

 Represents a [[|T:StumpLugApp.Bus.Course]] a [[|T:StumpLugApp.Bus.Student]] is Enrolled in. 

 https://github.com/Techie09/StumpLug/wiki/EnrolledCourse 

---
#### Field StumpLugApp.Bus.EnrolledCourse.Info

 represents the [[|T:System.String]] "Info" 



---
#### Property StumpLugApp.Bus.EnrolledCourse.info

 represents the [[|T:StumpLugApp.Bus.Course]] data 



---
#### Field StumpLugApp.Bus.EnrolledCourse.CourseID

 represents the [[|T:System.String]] "Course ID" 



---
#### Property StumpLugApp.Bus.EnrolledCourse.courseID

 represents the course 



---
#### Field StumpLugApp.Bus.EnrolledCourse.Semester

 represents the [[|T:System.String]] "Semester" 



---
#### Property StumpLugApp.Bus.EnrolledCourse.semester

 represents a [[|P:StumpLugApp.Bus.EnrolledCourse.semester]] of the course the student has taken. 

[[|T:StumpLugApp.Bus.SemesterType]]

---
#### Field StumpLugApp.Bus.EnrolledCourse.Year

 represents the [[|T:System.String]] "Year" 



---
#### Property StumpLugApp.Bus.EnrolledCourse.year

 represents the [[|P:StumpLugApp.Bus.EnrolledCourse.year]] the student took the course. 



---
#### Field StumpLugApp.Bus.EnrolledCourse.Grade

 represents the [[|T:System.String]] "Grade" 



---
#### Property StumpLugApp.Bus.EnrolledCourse.grade

 represents the [[|T:StumpLugApp.Bus.LetterGrade]] earned 



---
#### Method StumpLugApp.Bus.EnrolledCourse.#ctor(StumpLugApp.Data.EnrolledCourseArgs)

 Initializes the [[|T:StumpLugApp.Data.EnrolledCourseArgs]] data into the [[|T:StumpLugApp.Bus.EnrolledCourse]] object 

|Name | Description |
|-----|------|
|args: ||


---
#### Method StumpLugApp.Bus.EnrolledCourse.ParseSemester(System.String)

 determines which [[|T:StumpLugApp.Bus.SemesterType]] base on the semesterName 

|Name | Description |
|-----|------|
|semesterName: |only valid options: Fall(default), Spring, Summer |
**Returns**: returns SemesterType based on semesterName. defaults to Fall



>needs finished



---
## Type StumpLugApp.Bus.SemesterType

 Represents the different types of semesters 



---
#### Field StumpLugApp.Bus.SemesterType.FALL

 represents fall semester 



---
#### Field StumpLugApp.Bus.SemesterType.SPRING

 represents spring(winter) semester 



---
#### Field StumpLugApp.Bus.SemesterType.SUMMER

 represents summer semester 



---
## Type StumpLugApp.Bus.LetterGrade

 Represents different grades that can be earned for a course 



---
#### Field StumpLugApp.Bus.LetterGrade.A

 represents letter grade A 



---
#### Field StumpLugApp.Bus.LetterGrade.B

 represents letter grade B 



---
#### Field StumpLugApp.Bus.LetterGrade.C

 represents letter grade C 



---
#### Field StumpLugApp.Bus.LetterGrade.D

 represents letter grade D 



---
#### Field StumpLugApp.Bus.LetterGrade.F

 represents letter grade F 



---
#### Field StumpLugApp.Bus.LetterGrade.I

 represents incomplete 



---
#### Field StumpLugApp.Bus.LetterGrade.W

 represents withdrown 



---
## Type StumpLugApp.Bus.Student

 Represents a [[|T:StumpLugApp.Bus.Student]] within the application. 

 https://github.com/Techie09/StumpLug/wiki/Student 

---
#### Field StumpLugApp.Bus.Student.ID

 represents the [[|T:System.String]] "ID" 



---
#### Property StumpLugApp.Bus.Student.id

 a [[|T:System.String]] representing the unique student identification 



---
#### Field StumpLugApp.Bus.Student.FirstName

 represents the [[|T:System.String]] "First Name" 



---
#### Property StumpLugApp.Bus.Student.firstName

 a [[|T:System.String]] representing the student's first name 



---
#### Field StumpLugApp.Bus.Student.LastName

 represents the [[|T:System.String]] "Last Name" 



---
#### Property StumpLugApp.Bus.Student.lastName

 a [[|T:System.String]] representing the student's last name 



---
#### Field StumpLugApp.Bus.Student.Courses

 represents the [[|T:System.String]] "Courses" 



---
#### Property StumpLugApp.Bus.Student.courses

 represents a [[|T:System.Collections.Generic.List`1]] of [[|T:StumpLugApp.Bus.Course]] the student has taken 



---
#### Property StumpLugApp.Bus.Student.IdFormatted

 Represents a formatted [[|F:StumpLugApp.Bus.Student.ID]] #-##-#### 



---
#### Method StumpLugApp.Bus.Student.#ctor(StumpLugApp.Data.StudentArgs)

 Initializes [[|T:StumpLugApp.Bus.Student]] with [[|T:StumpLugApp.Data.StudentArgs]] using [[|M:StumpLugApp.Bus.Student.Deserialize(StumpLugApp.Data.StudentArgs)]]

|Name | Description |
|-----|------|
|args: |Student data needed to fully populate a student|
[[|T:StumpLugApp.Data.StudentArgs]]

---
#### Method StumpLugApp.Bus.Student.Deserialize(StumpLugApp.Data.StudentArgs)

 Copies the Deserialized Json data into a Student 

|Name | Description |
|-----|------|
|data: |raw data object for json-deserialized student|


---
#### Method StumpLugApp.Bus.Student.GetStudentById(System.String)

 Returns student with specific matching id. 

|Name | Description |
|-----|------|
|idFind: ||
**Returns**: 



---
## Type StumpLugApp.Bus.Students

 represents a collection of students 

 https://github.com/Techie09/StumpLug/wiki/Students 

---
#### Property StumpLugApp.Bus.Students.students

 represents a [[|T:System.Collections.Generic.List`1]] of [[|T:StumpLugApp.Bus.Student]] objects 



---
#### Method StumpLugApp.Bus.Students.#ctor(System.Collections.Generic.List{StumpLugApp.Data.StudentArgs})

 Initializes a [[|T:System.Collections.Generic.List`1]] of [[|T:StumpLugApp.Data.StudentArgs]] into [[|P:StumpLugApp.Bus.Students.students]]

|Name | Description |
|-----|------|
|studentsArgsList: |data needed to fully populate a [[|T:System.Collections.Generic.List`1]] of [[|T:StumpLugApp.Bus.Students]]|
[[|T:StumpLugApp.Data.StudentArgs]]

---
#### Method StumpLugApp.Bus.Students.ToString

 Returns the [[|T:System.String]] "Students" 

**Returns**: 



---
#### Method StumpLugApp.Bus.Students.SearchStudentsGeneral(System.String)

 Takes a list of students and returns a list in which all students have a first name, last name, or id that contains the search string. 

|Name | Description |
|-----|------|
|search: |data needed to filter search results|
**Returns**: 



---
## Type StumpLugApp.Data.CourseArgs

 represents course data retreived from file 

 https://github.com/Techie09/StumpLug/wiki/CourseArgs 

---
#### Property StumpLugApp.Data.CourseArgs.DepartmentName

 represents the name of a department 



---
#### Property StumpLugApp.Data.CourseArgs.CourseDescription

 represents the description of a course 



---
#### Property StumpLugApp.Data.CourseArgs.CourseType

 represents the type of course 



---
#### Property StumpLugApp.Data.CourseArgs.CourseNumber

 represents the course level within a department 



---
#### Property StumpLugApp.Data.CourseArgs.CreditHours

 represents the number of hours earned for completing the course 



---
## Type StumpLugApp.Data.EnrolledCourseArgs

 represents enrolled course data retreived from file 

 https://github.com/Techie09/StumpLug/wiki/EnrolledCourseArgs 

---
#### Property StumpLugApp.Data.EnrolledCourseArgs.CourseID

 represents the Unique Identification of a Course 



---
#### Property StumpLugApp.Data.EnrolledCourseArgs.Semester

 represents the Semester the course was taken 



---
#### Property StumpLugApp.Data.EnrolledCourseArgs.Year

 represents the year the course was taken 



---
#### Property StumpLugApp.Data.EnrolledCourseArgs.Grade

 represents the grade earned from taking the course 



---
## Type StumpLugApp.Data.ObjectCache

 represents Data Connectors implemented in their most basic form 

 https://github.com/Techie09/StumpLug/wiki/ObjectCache 

---
#### Property StumpLugApp.Data.ObjectCache.CourseRootList

 Returns an unfiltered [[|T:System.Collections.Generic.List`1]] of [[|T:StumpLugApp.Data.CourseArgs]] from file 



>need to call safely



---
#### Property StumpLugApp.Data.ObjectCache.StudentRootList

 Returns an unfiltered [[|T:System.Collections.Generic.List`1]] of [[|T:StumpLugApp.Data.StudentArgs]] from file 



>need to call safely



---
## Type StumpLugApp.Data.StudentArgs

 represents the Student data retreived from file 

 https://github.com/Techie09/StumpLug/wiki/StudentArgs 

---
#### Property StumpLugApp.Data.StudentArgs.FName

 represents the First Name of a student 



---
#### Property StumpLugApp.Data.StudentArgs.LName

 represents the Last Name of a student 



---
#### Property StumpLugApp.Data.StudentArgs.ID

 represents the unique identification of a student 



---
#### Property StumpLugApp.Data.StudentArgs.Courses

 represents a [[|T:System.Collections.Generic.List`1]] of [[|T:StumpLugApp.Data.EnrolledCourseArgs]] the student has taken 



---
## Type StumpLugApp.UI.InputArgs

 A set of args used to store input data and make validating easier. 

 https://github.com/Techie09/StumpLug/wiki/InputArgs 

---
#### Property StumpLugApp.UI.InputArgs.input

 A [[|T:System.String]] representing text gathered when enter key is pressed 



---
#### Property StumpLugApp.UI.InputArgs.keyInfo

 A [[|T:System.ConsoleKeyInfo]] representing a [[|T:System.ConsoleKey]] with [[|T:System.ConsoleModifiers]]



---
#### Property StumpLugApp.UI.InputArgs.Key

 returns [[|T:System.ConsoleKey]] pressed 

[[|P:StumpLugApp.UI.InputArgs.keyInfo]]

---
#### Property StumpLugApp.UI.InputArgs.isShiftKeyPressed

 Returns true if shift Key was pressed 



---
#### Property StumpLugApp.UI.InputArgs.isAltKeyPressed

 Returns true if Alt Key was pressed 



---
#### Property StumpLugApp.UI.InputArgs.isCtrlKeyPressed

 Returns true if Ctrl KEy was pressed 



---
#### Method StumpLugApp.UI.InputArgs.#ctor(System.ConsoleKeyInfo)

 Initializes [[|P:StumpLugApp.UI.InputArgs.keyInfo]]

|Name | Description |
|-----|------|
|cki: |data needed to populate [[|T:StumpLugApp.UI.InputArgs]]|


---
#### Method StumpLugApp.UI.InputArgs.#ctor(System.String)

 Initializes [[|P:StumpLugApp.UI.InputArgs.input]]

|Name | Description |
|-----|------|
|input: |data needed to populate [[|T:StumpLugApp.UI.InputArgs]]|


---
#### Method StumpLugApp.UI.InputArgs.IsKeyPressed(System.ConsoleKey)

 Checks if Key was pressed 

|Name | Description |
|-----|------|
|key: |used to compare against [[|P:StumpLugApp.UI.InputArgs.keyInfo]]|
**Returns**: 

[[|T:System.ConsoleKey]]

---
## Type StumpLugApp.UI.MainMenuPage

 represents the Main Menu in Console. inherits [[|T:StumpLugApp.UI.Page]]

 https://github.com/Techie09/StumpLug/wiki/MainMenuPage 

---
#### Method StumpLugApp.UI.MainMenuPage.OnLoad

[[|T:StumpLugApp.UI.Page]].OnLoad() override that sets the page Title, commands, content and hide the mouse. 



---
## Type StumpLugApp.UI.Page

 represents a PAge to be displayed 

 https://github.com/Techie09/StumpLug/wiki/Page 

---
#### Field StumpLugApp.UI.Page.appTitle

 represents the [[|T:System.String]] "StumpLug - Student Academic Record Service" 



---
#### Field StumpLugApp.UI.Page.horzRule

 represents the [[|T:System.String]] "----------------------------------------------------------------" 



---
#### Field StumpLugApp.UI.Page.inputString

 represents input retreived from console 



---
#### Property StumpLugApp.UI.Page.pageTitle

 represents the title of the Page 



---
#### Property StumpLugApp.UI.Page.commands

 represents a [[|T:System.Collections.Generic.List`1]] of [[|T:StumpLugApp.UI.CommandsEnum]] that can performed on this page 



---
#### Property StumpLugApp.UI.Page.content

 reresents content to be displayed in console 



---
#### Method StumpLugApp.UI.Page.OnLoad

 a virtual OnLoad used to intialize values, and handle the page freely. called from [[|T:StumpLugApp.UI.PageManager]]



---
#### Method StumpLugApp.UI.Page.ToScreen(System.Boolean,System.Boolean)

 a virtual ToScreen used to display the Page to the console. called from [[|T:StumpLugApp.UI.PageManager]] after OnLoad 

|Name | Description |
|-----|------|
|clearScreen: ||
|canRefreshPage: ||


---
#### Method StumpLugApp.UI.Page.Refresh

 Refreshes the Page by handling input, navigation, and calling ToScreen 



---
#### Method StumpLugApp.UI.Page.NavigateTo(StumpLugApp.UI.Page,System.Boolean)

 Navigate away from Page using this method 

|Name | Description |
|-----|------|
|page: ||
|clearScreen: ||


---
#### Method StumpLugApp.UI.Page.HandleInput(StumpLugApp.UI.InputArgs)

 virtual HandleInput processes the input in a default manner by reading Key Presses and returns InputArgs 

|Name | Description |
|-----|------|
|args: ||
**Returns**: 



---
#### Method StumpLugApp.UI.Page.OnClose

 viruatl OnClose that runs when the Page is being closed. can return false to prevent closing. 

**Returns**: 



---
## Type StumpLugApp.UI.PageManager

 Controller for Navigating between Pages. 

 https://github.com/Techie09/StumpLug/wiki/Page-Manager 

---
#### Property StumpLugApp.UI.PageManager.pageManager

 Singleton instance of PageManager 



---
#### Property StumpLugApp.UI.PageManager.activePage

[[|T:StumpLugApp.UI.Page]] that the Controller is actively controlling. 



---
#### Property StumpLugApp.UI.PageManager.commandsDict

 Dictionary used to Map commands to string that are displayed. 



---
#### Method StumpLugApp.UI.PageManager.#ctor

 Initializes Singleton instance of [[|T:StumpLugApp.UI.PageManager]]. 



---
#### Method StumpLugApp.UI.PageManager.Exit

 calls [[|M:StumpLugApp.UI.PageManager.ExitPrompt]] and then either exits the application or calls activePage.ToScreen() 



---
#### Method StumpLugApp.UI.PageManager.ExitPrompt

 Prompts user if they want to Exit the application. 

**Returns**: true if exiting. false to return to the application



---
#### Method StumpLugApp.UI.PageManager.Load(StumpLugApp.UI.Page,System.Boolean)

 Loads a specific Page. PageManager.activePage is set and the activePage is loaded



|Name | Description |
|-----|------|
|pageToLoad: |A Page for the Page Manager to load|
|clearScreen: ||


---
#### Method StumpLugApp.UI.PageManager.CommandText(StumpLugApp.UI.CommandsEnum)

 Gets the string that describes a command 

|Name | Description |
|-----|------|
|cmd: |a [[|T:StumpLugApp.UI.CommandsEnum]] representing a valid command within the application.|
**Returns**: string from dictionary



> command needs validated before returning. 



---
#### Method StumpLugApp.UI.PageManager.PageContainsCommand(StumpLugApp.UI.CommandsEnum)

 Checks if the command exists in the [[|P:StumpLugApp.UI.Page.commands]]

|Name | Description |
|-----|------|
|cmd: ||
**Returns**: 



---
#### Method StumpLugApp.UI.PageManager.GetInput(System.Boolean)

 Get input from console. Can disable console echo(writing input to output). 

|Name | Description |
|-----|------|
|displayInput: ||
**Returns**: 



---
#### Method StumpLugApp.UI.PageManager.HandleNavigationInput(StumpLugApp.UI.InputArgs)

 Handles Page Navigations. Requires pressing Alt and then validates command exists on Page. 

|Name | Description |
|-----|------|
|input: |represents data collected from Console input|
[[|T:StumpLugApp.UI.InputArgs]]

---
## Type StumpLugApp.UI.CommandsEnum

 enumeration that contains all the possible commands available. 



---
#### Field StumpLugApp.UI.CommandsEnum.Exit

 represents the Exit Command 



---
#### Field StumpLugApp.UI.CommandsEnum.MainMenu

 Represents the Main Menu Command 



---
#### Field StumpLugApp.UI.CommandsEnum.SearchStudent

 represents the Search Student Command 



---
#### Field StumpLugApp.UI.CommandsEnum.SearchCourse

 represents the Search Course Command 



---
#### Field StumpLugApp.UI.CommandsEnum.SearchAgain

 represents the Search Again command 



---
## Type StumpLugApp.UI.SearchCoursePage

 represents Course Search 

 https://github.com/Techie09/StumpLug/wiki/SearchCoursePage 

---
#### Method StumpLugApp.UI.SearchCoursePage.OnLoad

 override of OnLoad to set page title and content. 



---
#### Method StumpLugApp.UI.SearchCoursePage.DisplayResults

 override Display Results to show Course information found 



---
## Type StumpLugApp.UI.SearchPage

 Represent the base functionality for Search Pages 

 https://github.com/Techie09/StumpLug/wiki/SearchPage 

---
#### Property StumpLugApp.UI.SearchPage.searchInput

 represent the search criteria entered by the user 



---
#### Method StumpLugApp.UI.SearchPage.OnLoad

 override of OnLoad which calls base to initialize Page, and then sets commands and makes cursor visible 



---
#### Method StumpLugApp.UI.SearchPage.HandleInput(StumpLugApp.UI.InputArgs)

 Override of HandleInput to retreive user input from console and store in [[|P:StumpLugApp.UI.SearchPage.searchInput]]

|Name | Description |
|-----|------|
|args: ||
**Returns**: 



---
#### Method StumpLugApp.UI.SearchPage.Refresh

 override of Refresh to get searchInput and Display Results. base Refresh is called to handle navigation 



---
#### Method StumpLugApp.UI.SearchPage.DisplayResults

 virtual of DisplayResults to display search results to the screen. 



---
## Type StumpLugApp.UI.SearchStudentPage

 represents a Student Search Page 

 https://github.com/Techie09/StumpLug/wiki/SearchStudentPage 

---
#### Method StumpLugApp.UI.SearchStudentPage.OnLoad

 override OnLoad to set pageTitle and content 



---
#### Method StumpLugApp.UI.SearchStudentPage.DisplayResults

 override Display Results to show students found and to select a specific student to display details 



---
#### Method StumpLugApp.UI.SearchStudentPage.FoundOneStudent(StumpLugApp.UI.ViewStudentPage,StumpLugApp.Bus.Student)

 Handles displaying One Student 

|Name | Description |
|-----|------|
|page: |data need|
|student: ||


---
#### Method StumpLugApp.UI.SearchStudentPage.FoundManyStudents(StumpLugApp.UI.ViewStudentPage,System.Collections.Generic.List{StumpLugApp.Bus.Student})

 Handles select one Student from Many found 

|Name | Description |
|-----|------|
|page: ||
|students: ||


---
## Type StumpLugApp.UI.ViewStudentPage

 represents a detailed view of a student 

 https://github.com/Techie09/StumpLug/wiki/ViewStudentPage 

---
#### Property StumpLugApp.UI.ViewStudentPage.student

 represents a student to display 



---
#### Method StumpLugApp.UI.ViewStudentPage.OnLoad

 override of OnLoad to build detailed display content 



---


