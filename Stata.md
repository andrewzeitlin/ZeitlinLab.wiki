# Some general principles for effective and understandable Stata code:

- Never modify the raw data in excel.  Never modify the raw data in excel. Never modify the raw data in excel.
- Document everything (in comments).  Code often needs to be understandable after any individual is off of a project.  Comments should make clear the intent and context of a command.  As a starting point, try forcing yourself to write a comment for every command. Probably on the efficiency/understandability tradeoff you will eventually end up somewhere short of that -- perhaps around 40% of lines should have comments.
- Within a do file, consider the use of distinct sections/stages for your work, particularly when time-consuming processes are required.  It is sometimes useful to control which of these will be run with local or global variables defined in the first section of the do file, e.g.,
	~~~
	global dopart1 "on"
	global dopart2 "off" 

	if "$dopart1" == "on" {
	    insheet using raw/mydata.csv
	    save raw/mydata.dta, replace
	}
	if "$dopart2" == "on" {
	    use "raw/mydata.dta", clear
	    drop if id == .
	    save "clean/mycleandata.dta", replace
	}
	~~~
    Each should stand alone wherever possible: a particular challenge with this approach is to allow subsets of the code to be run, without having to save the output as a dta file at each stage (see the clutter problem above).

- Stata do-file structure.  

	- **Header**:  Gives date and author of initial version. State the purpose of the file. List input and output files. When substantive revisions are made (e.g., when a new version is saved), date, author, and nature of revision should be recorded in the header.)

		~~~
		/*

		2016.01.01. AZ
		Do file to clean gui2de data

		Takes as input /raw/gui2de1.csv, /raw/gui2de2.csv
		Saves as /raw/gui2de.dta (compiled, but not cleaned), 
		and  /clean/gui2de.dta (cleaned dataset)

		Versions
		- 2016.02.01 JH: fixed problems in identifiers to create unique ID

		*/
		~~~


	-  **Preliminaries**
	This section should (a) do any routine stata cleaning up; (b) use local or global variables to define machine-specific filepaths; and (optionally) (c) use local or global variables to determine what parts of the do-file that follows should be executed.

		~~~		
		/*  1.  PRELIMINARIES  */

		clear all
		if "`c(username)'" == "Andrew" & "`c(hostname)'" == "MyComputer" {
		    global root "x:/box/thisproject"
		}
		else if "`c(username)'" == "TheRA" {
		    global root "c:/users/the RA/my documents"
		}
		global raw "$root/data/raw"
		global clean "$root/data/clean"
		~~~

	- **Other stuff.** Then comes the actual work.


- Indent within loops, -if- statements, etc.
	~~~
	if "`c(username)'" == "Andrew" {
    	global root = "c:/docs"
	}
	~~~	

- Locals and globals.   
	- Stata’s local and globals are extremely useful for making calculations, remembering file paths, and a whole host of other things. 
	- A general principle is that their scope should be defined as narrowly as possible. Errors sometimes arise because globals are defined in a different file and then are invoked accidentally.  This is particularly problematic when they are defined within a loop, e.g., 
	~~~
	forvalues x=1/10 {
    	local mylist "`mylist' `x'"
	}
	~~~

- Use temp files.  Sometimes in the course of prepping data to be merged, etc., it is useful to save one file before using the next. However, this often leads to the proliferation of dta files in a project structure. Using tempfiles within your do file allows you to move between datasets without creating clutter that will be hard to interpret later.  

	To use a temp file, you must first declare it.  So, you should have a command in your do file along the lines of 
	~~~
	tempfile mytempfilename 
	~~~
	Then, you can treat ``mytempfilename'` essentially in the same way that you would a local variable:  you refer to its value with single quotes around the tempfile name, and the temp file persists only as long as the current do file is running.

	One key cautionary note.  **When saving temp files, be very careful when using the -replace- option, and avoid this wherever possible.**  The reason for this is that if either you don't declare the temp file before saving it, or if you misspell the name of the temp file, stata will misinterpret the temp file name as blank, and so will overwrite whatever the source dataset is.  For example, if wrongtempfilename hasn't been declared as a temp file, then stata interprets the line 
	~~~
	save `wrongtempfilename', replace
	~~~
	as
	~~~	
	save , replace
	~~~ 
	and overwrites your source data!!!

- Interoperability.  It should be possible to run do files without modification across different users and machines. This is achieved by (a) only ever putting machine-specific path information in the introductory section of the do file; and (b) if working off of a local copy (and not, e.g., directly on a Box sync account), maintaining parallel file structures with the project structure on Box/Dropbox/etc; and (c) using stata's "c-class" local variables, which are automatically generated by Stata, to identify the user and/or machine, and define a local root folder that is user-specific at the outset of a do file. See example in the section on do-file structure (preliminaries) below.

- Break lines.  Some text editors can automatically wrap long lines of code, including long comments (I recommend SublimeText, which integrates nicely with Stata…  more on this below) . But not all -- and notably, not the Stata do-file editor. So make life easier on your collaborators by breaking lines by around character 80. Use `///` to carry a command across lines, and indent the next line.  Note this may also be helpful when you have a large number of similar -if- or other conditions, or are otherwise writing a single command with many repetitive parts.  For example:
	~~~
	label define states ///
	    1 "AR" ///
	    2 "CA" ///
	    3 "CO" ///
	    , modify
	~~~

- Variable naming conventions.  In common-use datasets (the 'clean' data stage in the typology above) an overarching goal should be the traceability of variables to source data. Mnemonic devices are helpful but can sometimes be hard to link to, e.g., questionnaire data.  A hybrid approach can be helpful, e.g., variable s2name refers to the 'name' defined in section 2 of the questionnaire.

- Changing delimiters:  given the ability to break lines with `///`, my preferred style is not to use the `delim` command.

- TODOs.  Big-picture fixes should be noted as Github _issues_. That said, in the course of work, it may be useful to note outstanding tasks directly in code.  As one of Google's programming style guides puts it, 
	> Use TODO comments for code that is temporary, a short-term solution, or good-enough but not perfect  TODOs should include the string TODO in all caps, [followed by a colon], followed by the name, e-mail address, or other identifier of the person who can best provide context about the problem referenced by the TODO,..... A comment explaining what there is to do is required. The main purpose is to have a consistent TODO format that can be searched to find the person who can provide more details upon request. A TODO is not a commitment that the person referenced will fix the problem. Thus when you create a TODO, it is almost always your name that is given…. 
	> If your TODO is of the form "At a future date do something" make sure that you either include a very specific date ("Fix by November 2009") or a very specific event ("Remove this code when all clients can handle XML responses.").".  
	
	Writing TODOs in all caps, followed by a colon, followed by the contact person, followed by the comment, as follows
~~~
//  TODO:az332: fix this by 2016.08.01
~~~
	has the added advantage that SublimeText's 'ToDoReview' plugin, and similar features in other text editors, will automatically generate a navigable list of such issues across a given project.

- Text editors. Consider alternative text editors for writing your do files. SublimeText is fantastic and available on the gui2de server.  Snippets are simple to write for text that needs to be entered frequently; code folding is more flexible; stata integration is via a package that can be installed within the program itself (on Windows machines: StataEditor package seems best -- configuration instructions for this program on the gui2de server are in Appendix A).  Other helpful packages include ToDoReview (which pulls together a task list for your current project), and themes etc on a more superficial level. 