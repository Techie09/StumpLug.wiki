**Quick Navigation**  
[Home](home) >> [Developer Manual](Developer-Manual) >> [User Interface](User-Interface-Layer) >> [SearchPage](SearchPage)

---
Represents the base functionality for Search Pages

**Namespace:** StumpLugApp.UI  
**Assembly:** STARS.exe

---
##Inheritance Hierarchy
System.Object  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; StumpLugApp.UI.SearchPage

---
##Syntax
`public abstract class SearchPage : Page`

---
##Properties
|Name|Type|Description|
|---|---|---|
| searchInput | string | represent the search criteria entered by the user| 

---
##Methods
|Name|Return Type|Description|
|---|---|---|
| public override void OnLoad() | void | overide of the OnLoad which calls base to initialize Page, and then sets commands and makes cursor visible | 
| public override InputArgs HandleInput(InputArgs args) | args | Override of HandleInput to retrieve user input from console and store in searchInput | 
| public override void Refresh() | void | override of Refresh to get searchInput and Display Results base Refresh is called to handle navigation |
| public virtual void DisplayResults() | void | virtual DisplayResults to display search results to the screen |

---
