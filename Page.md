**Quick Navigation**  
[Home](home) >> [Developer Manual](Developer-Manual) >> [User Interface](User-Interface-Layer) >> [Page](Page)

---
Description goes here

**Namespace:**  StumpLugApp.UI  
**Assembly:**   STARS.exe

---
##Inheritance Hierarchy
System.Object  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; StumpLugApp.UI.Page

---
##Syntax
`public abstract class page`

---
##Properties
|Name|Type|Description|
|---|---|---|
| appTitle | String | represents the string "StumpLug - Student Academic Record Service"|
| horzRule | String | represents the string "--------------------------------------"|
| inputString | List | represents input received from console |
| pageTitle | String | represents the title of the Page |
| List<CommandEnum> | List | represents a List of CommandEnum that can perform on this page | 

---
##Methods
|Name|Return Type|Description|
|---|---|---|
| public virtual void OnLoad() | List | a virtual OnLoad used to initialize values, and handle the page freely. called from PageManager | 
| public virtual void ToScreen() | bool | a virtual ToScreen used to display the Page to the console. called from PageManager after OnLoad |
| public virtual void Refresh() | string | refreshes the Page by handling input, navigation, and calling ToScreen |
public virtual void NavigateTo() | bool | Navigate away from the Page using this method |
| public virtual InputArgs | args | virtal HandleInput processes the input in a default manner by reading Key Presses and returns InputArgs |
| public virtual bool OnClose() | bool | virtual OnClose that runs when the Page is being closed. can return false to prevent closing |
---
##Enums
##Name of Enum
Description:

|Name|Description|
|---|---|
| | |