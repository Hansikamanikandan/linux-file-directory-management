📂 Linux File and Directory Management – Experiment 4

Mastering Linux file and directory operations using essential shell commands for creating, organizing, manipulating, and managing files in a Linux environment.






📖 Introduction

File and directory management is one of the most fundamental aspects of Linux system administration. Linux provides a rich set of command-line utilities that enable users to efficiently create, organize, modify, search, and manage files and directories. These operations are essential for maintaining an organized file system and ensuring efficient data management.

This experiment focuses on performing practical file and directory operations such as creating directories, generating files, merging and sorting file contents, renaming files, navigating directories, and displaying the current working directory. Understanding these commands builds a strong foundation for Linux administration, shell scripting, DevOps, and system automation.

🎯 Aim

To perform basic Linux file and directory management operations using shell commands, including creating directories and files, merging file contents, renaming files, sorting data, and navigating the file system.

📝 Question 1
Problem Statement
Create a directory CSE and change your working directory to CSE. Display the current working directory.
Create three empty files named staff, faculty, and stud_rep, and add the required information to each file.
Merge the contents of staff and faculty into a new file named S&F.
Rename the file S&F to F&S.
Sort the contents of F&S and store the result in a new file named newF&S.
💻 Implementation
Step 1: Create the Directory
mkdir CSE
Step 2: Move into the Directory
cd CSE
Step 3: Display the Current Working Directory
pwd
Step 4: Create Empty Files
touch staff faculty stud_rep
Step 5: Add Content to the Files

Open each file using a text editor.

nano staff
nano faculty
nano stud_rep
Example Contents

staff

Ravi
Suresh
Priya

faculty

Dr. Kumar
Dr. Meena
Dr. Anand

stud_rep

Arun
Step 6: Merge the Files
cat staff faculty > "S&F"
Step 7: Rename the File
mv "S&F" "F&S"
Step 8: Sort the File Contents
sort "F&S" > "newF&S"
📄 Expected Output

Contents of newF&S

Dr. Anand
Dr. Kumar
Dr. Meena
Priya
Ravi
Suresh
📚 Commands Used
Command	Description
mkdir	Creates a new directory
cd	Changes the current working directory
pwd	Displays the current working directory
touch	Creates empty files
nano	Opens a file for editing
cat	Displays or merges file contents
mv	Renames or moves files
sort	Sorts file contents alphabetically

📝 Question 2 – Student Record and Directory Management
Problem Statement

Perform the following operations in Linux:

Create a subdirectory named IBECSE and create a file NameList containing the names of 10 friends.
Create another file MarkList containing details of at least 10 students in the following format:
Name	Register Number	Gender	Mark
Arun	10BCS001	Male	99
Create two files, MaleList and FemaleList, by extracting male and female student records from MarkList.
Remove the Gender field from both files and convert the contents of MaleList to uppercase.
Return to the parent directory and create a hidden file named .Index containing details of the current directory and its subdirectories.
Create another file named FullIndex containing complete information about the current directory.
Change the file permissions:
FullIndex → Read Only
.Index → Write Only
Create a file type1 containing the names of all regular files in the current directory.
Copy IBECSE to R2023CSE and delete IBECSE.
Find the total number of students in MaleList and FemaleList.
💻 Implementation
Step 1: Create the Directory
mkdir IBECSE
cd IBECSE
Step 2: Create NameList
touch NameList
nano NameList
Sample Data
Arun
Bala
Charan
Divya
Ezhil
Farhana
Ganesh
Hari
Indhu
John
Step 3: Create MarkList
touch MarkList
nano MarkList
Sample Data
Arun    10BCS001    Male      99
Bala    10BCS002    Male      98
Charan  10BCS003    Male      95
Divya   10BCS004    Female    97
Ezhil   10BCS005    Male      91
Farhana 10BCS006    Female    96
Ganesh  10BCS007    Male      94
Hari    10BCS008    Male      92
Indhu   10BCS009    Female    98
John    10BCS010    Male      90
Step 4: Extract Male and Female Records

Male students

grep "Male" MarkList > MaleList

Female students

grep "Female" MarkList > FemaleList
Step 5: Remove the Gender Field

MaleList

awk '{print $1,"\t",$2,"\t",$4}' MaleList > temp
mv temp MaleList

FemaleList

awk '{print $1,"\t",$2,"\t",$4}' FemaleList > temp
mv temp FemaleList
Step 6: Convert MaleList to Uppercase
tr '[:lower:]' '[:upper:]' < MaleList > temp
mv temp MaleList
Step 7: Create Hidden Index File

Return to parent directory.

cd ..

Create hidden file.

ls -laR > .Index
Step 8: Create FullIndex
find . -ls > FullIndex
Step 9: Change File Permissions

Make FullIndex Read Only

chmod 444 FullIndex

Make .Index Write Only

chmod 222 .Index
Step 10: Store All File Names
find . -type f > type1
Step 11: Copy and Delete Directory
cp -r IBECSE R2023CSE
rm -r IBECSE
Step 12: Count Students

Male students

wc -l MaleList

Female students

wc -l FemaleList

Total students

cat MaleList FemaleList | wc -l
📚 Commands Used
Command	Purpose
mkdir	Create a directory
cd	Change directory
touch	Create empty files
nano	Edit files
grep	Filter matching records
awk	Extract selected fields
tr	Convert lowercase to uppercase
ls -laR	Display recursive directory listing
find	Search files and directories
chmod	Change file permissions
cp -r	Copy directories recursively
rm -r	Delete directories recursively
wc -l	Count the number of lines

📝 Question 3 – File Creation, Merging, and Content Manipulation
Problem Statement

Perform the following operations in Linux:

Create a directory named Ex3 and change the working directory to Ex3.
Create three files: MarkList, NameList, and StudRep.
Add the following information:
MarkList – Student marks (minimum 15 records)
NameList – Student names (minimum 15 records)
StudRep – Representative name only
Merge the contents of NameList and MarkList into two files named Detail1 and Detail2.
Copy the first 8 lines of Detail1 into file1.
Copy the last 4 lines of file1 into file2.
Copy the contents of Detail1 starting from line 4 into file3.
Display the contents of file3 along with line numbers.
💻 Implementation
Step 1: Create the Directory
mkdir Ex3
cd Ex3
Step 2: Create the Required Files
touch MarkList NameList StudRep
Step 3: Add Data to the Files

Open the files using a text editor.

nano NameList
nano MarkList
nano StudRep
Sample NameList
Arun
Bala
Charan
Divya
Ezhil
Farhana
Ganesh
Hari
Indhu
John
Kavin
Lakshmi
Manoj
Nisha
Praveen
Sample MarkList
100
98
95
97
91
96
94
92
99
90
93
89
88
95
97
Sample StudRep
Arun
Step 4: Merge NameList and MarkList into Detail1
paste NameList MarkList > Detail1
Step 5: Create Detail2

Transpose the contents of Detail1 into a single line.

paste -s Detail1 > Detail2
Step 6: Copy the First 8 Lines to file1
head -8 Detail1 > file1
Step 7: Copy the Last 4 Lines of file1 to file2
tail -4 file1 > file2
Step 8: Copy Detail1 from Line 4 to file3
tail -n +4 Detail1 > file3
Step 9: Display file3 with Line Numbers
cat -n file3
📄 Expected Output
Detail1
Arun      100
Bala       98
Charan     95
Divya      97
Ezhil      91
Farhana    96
Ganesh     94
Hari       92
Indhu      99
John       90
Kavin      93
Lakshmi    89
Manoj      88
Nisha      95
Praveen    97
file1
Arun      100
Bala       98
Charan     95
Divya      97
Ezhil      91
Farhana    96
Ganesh     94
Hari       92
file2
Ezhil      91
Farhana    96
Ganesh     94
Hari       92
file3
1  Divya      97
2  Ezhil      91
3  Farhana    96
4  Ganesh     94
5  Hari       92
6  Indhu      99
7  John       90
8  Kavin      93
9  Lakshmi    89
10 Manoj      88
11 Nisha      95
12 Praveen    97
📚 Commands Used
Command	Purpose
mkdir	Create a new directory
cd	Change the current directory
touch	Create empty files
nano	Edit file contents
paste	Merge files column-wise
head	Display the first lines of a file
tail	Display the last lines of a file or start from a specific line
cat -n	Display file contents with line numbers
✅ Result

Successfully created files and directories, merged file contents, extracted specific portions of data using head and tail, and displayed the final output with line numbers. This experiment demonstrates practical Linux file manipulation techniques commonly used in system administration and shell scripting.
