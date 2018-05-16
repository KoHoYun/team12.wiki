Ⅱ. Use Cases
UC1 Load and Choose the file
UC2 Open 2 files
UC3 Edit the files
UC4 Save the files
UC5 Comparing two files
UC6 finding the differences and marking the line.
UC7 Copy to Left/Right
UC9 

UC1 Flow of Events for the Load and Choose the file Use Case
1.1	Preconditions:
File is in the form of code file or txt file.
1.2	Main Flow:
If the User presses a “Load” button, then the program should allow the user to choose a file in the file system, load the contents of the file.
And then, display the contents in the corresponding two window panel. [S1 - S2]
Right after the program gets started, the SimpleMerge will show the code or text of the selected file.
1.3	Subflows:
[S1] Open a new window of the program.
[S2] Find and enter the path to the file.
1.4	Alternative Flows:
If the path to the file is not correct, the window to load the file pops up again.
UC2 Flow of Events for opened the 2 files Use Case
2.1 Precondition
The normal files are open.
2.2 Main Flow:
If opened the 2 files, program can [UC5] comparing two files. 
2.3	Subflows:
None.
2.4	Alternative Flows:
None.

UC3 Flow of Events for the Edit the file Use Case
3.1 Preconditions:
The context of the file must exist in the window.
3.2 Main Flow:
If the user presses a “Edit” button, then the program should allow the user to edit the strings shown in the window panel.
The users can modify the context of the desired strings in the file.
3.3 Subflows:
None.
3.4 Alternative Flows:
None.

UC3 Flow of Events for the Save the File Use Case
4.1	Preconditions:
Users need to specify the storage path of the file.
4.2	Main Flow:
If the users presses a “Save” button, then the program save the edited content into the file.
The edited file is stored in the path set by the user.
4.3	Subflows:
None.
4.4	Alternative Flows
If users open the same file in both windows and edit it differently, then save it under different name.

UC5 Flow of Events for comparing two files Use case
5.1	Preconditions
1.	Two different files should be open.
5.2	Main Flow:
When a program user presses the ‘Compare’ button, A) the program looks for a difference between the two files.
5.3	Subflows
A) The comparison is done line by line. The program will compare two files using ‘Longest Common Subsequence (LCS)’ algorithm. Program result is same as the one generated from diff program.
5.4	Alternative Flows:
If the file is empty, do not compare.
If the same file is opened, do not compare.

UC6 Flow of Events for finding the differences and marking the line Use case
6.1	Preconditions
There should be different parts after the comparison.
6.2	Main Flow:
If two files have any difference, A) the program display the different lines.
6.3	Subflows
A) The different lines will display with a colored font/background.
6.4	Alternative Flows:
None.

UC6 Flow of Copy to Left/Right Use Case
6.1	Preconditions
2.	The two files must be different.
3.	Comparing should be done.
6.2	Main Flow:
People compare colored text blocks on both screens. If you want to replace the block on the left with the content of the block on the right, select the line with the block and press the Copy to left button. In the opposite case, press Copy to Right.
6.3	Subflows
When the Copy to Left button is clicked, the colored block on the right screen is copied to the corresponding block on the left screen. 
When the Copy to Right button is clicked, the colored block on the left screen is copied to the corresponding block on the right screen.
6.4	Alternative Flows:
None.
Ⅲ. Misuse Cases
UC9 Flow of invalid file selected Use case
9.1	Preconditions
the user has loaded the file.
9.2	Main Flow:
When the user loaded the file, user selected invalid file.
9.3	Subflows
`	 None.
9.4	Alternative Flows:
Limit the file name extensions available.
