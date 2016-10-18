**Quick Navigation**  
[Home](home) >> [Developer Manual](Developer-Manual) >> [User Interface](User-Interface-Layer) >> [Page Manager](Page-Manager)

---
Represents the controller used to Navigate [Page](Page) Objects

**Namespace:** StumpLug.UI  
**Assembly:** STARS.exe

---
##Inheritance Hierarchy
System.Object  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; StumpLug.UI.PageManager

---
##Syntax
`public class PageManager`

---
##Properties
|Name|Type|Description|  
|---|---|---|  
|pageManager|[PageManager](PageManager)|Singleton instance of PageManager|  
|activePage|[Page](Page)|Page that the Controller is actively controlling|  
|commandsDict|Dictionary<CommandsEnum, string>|Dictionary used to Map commands to string that are displayed|  

---
##Methods
|Name|Return Type|Description|  
|---|---|---|  
|private PageManager()| |Initializes Singleton instance of [PageManager](PageManager)|
|public Exit()|void|calls _PageManager.ExitPrompt()_ and then either exits the application or calls _activePage.ToScreen()_|  
|public ExitPrompt()|bool|Prompts user if they want to Exit the application|  
|public static Load([Page](Page), bool:)|void|_PageManager.activePage_ is set and the _activePage_ is loaded|  
|public static CommandText(CommandsEnum)|string|Gets the string that describes a command|
|public static PageContainsCommand(CommandsEnum)|bool|Checks if the command exists in the _[Page](Page).commands_|
|public static GetInput(bool:)|[InputArgs](InputArgs)|Gets input from console. Can disable console echo|  
|public static HandleNavigationInput(InputArgs)|void|Handles Page Navigations. Requires pressing Alt and then validates command exists on Page|  

---
##Enums
###CommandsEnum

**Description:** contains all the possible commands available  

|Name|Description|  
|---|---|  
|Exit|Exit|  
|MainMenu|Main Menu|  
|SearchStudent|Search Student|  
|SearchCourse|Search Course|  
|SearchAgain|Search Again|  