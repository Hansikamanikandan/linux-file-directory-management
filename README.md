# 📂 Linux File and Directory Management

> **Experiment 4 – Creation and Management of Files and Directories in Linux**

![Linux](https://img.shields.io/badge/OS-Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Shell](https://img.shields.io/badge/Shell-Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Status](https://img.shields.io/badge/Experiment-Completed-success?style=for-the-badge)

---

# 📖 Introduction

Linux provides a powerful file system and a rich collection of command-line utilities for managing files and directories. File and directory management is one of the most important tasks performed by Linux users, system administrators, and DevOps engineers.

Through Linux commands, users can create directories, generate files, organize data, search for information, manage permissions, and perform various file operations efficiently. Understanding these commands is essential for working effectively in a Linux environment.

This experiment focuses on the practical usage of Linux commands for creating and managing files and directories, manipulating file contents, sorting data, and navigating the file system.

---

# 🎯 Aim

To perform file and directory management operations in Linux using shell commands such as creating directories, creating files, merging files, renaming files, sorting contents, and navigating the file system.

---

# 📝 Question 1

## Problem Statement

1. Create a directory named **CSE** and move into it.
2. Display the current working directory.
3. Create three empty files named:
   - `staff`
   - `faculty`
   - `stud_rep`
4. Enter suitable data into the files.
5. Merge the contents of `staff` and `faculty` into a new file named `S&F`.
6. Rename `S&F` as `F&S`.
7. Sort the contents of `F&S` and store the result in a file named `newF&S`.

---

# 💻 Implementation

## Step 1: Create a Directory

```bash
mkdir CSE
```

### Output

```text
Directory CSE created successfully.
```

---

## Step 2: Change to the Directory

```bash
cd CSE
```

---

## Step 3: Display Current Working Directory

```bash
pwd
```

### Sample Output

```text
/home/user/CSE
```

---

## Step 4: Create Empty Files

```bash
touch staff faculty stud_rep
```

Verify:

```bash
ls
```

### Output

```text
faculty  staff  stud_rep
```

---

## Step 5: Add Data to Files

Edit the files:

```bash
nano staff
```

### staff

```text
Ravi
Suresh
Priya
```

Edit:

```bash
nano faculty
```

### faculty

```text
Dr. Kumar
Dr. Meena
Dr. Anand
```

Edit:

```bash
nano stud_rep
```

### stud_rep

```text
Arun
```

---

## Step 6: Merge staff and faculty

```bash
cat staff faculty > "S&F"
```

Display contents:

```bash
cat "S&F"
```

### Output

```text
Ravi
Suresh
Priya
Dr. Kumar
Dr. Meena
Dr. Anand
```

---

## Step 7: Rename S&F to F&S

```bash
mv "S&F" "F&S"
```

Verify:

```bash
ls
```

### Output

```text
F&S  faculty  staff  stud_rep
```

---

## Step 8: Sort the Contents

```bash
sort "F&S" > "newF&S"
```

Display:

```bash
cat "newF&S"
```

### Output

```text
Dr. Anand
Dr. Kumar
Dr. Meena
Priya
Ravi
Suresh
```

---

# 📚 Commands Used

| Command | Description |
|----------|-------------|
| `mkdir` | Creates a directory |
| `cd` | Changes the current directory |
| `pwd` | Displays the current working directory |
| `touch` | Creates empty files |
| `nano` | Edits file contents |
| `cat` | Displays or merges file contents |
| `mv` | Renames files |
| `sort` | Sorts file contents alphabetically |
| `ls` | Lists files and directories |

---

# ✅ Result

Successfully created and managed files and directories in Linux. The files were created, merged, renamed, and sorted using standard Linux shell commands.

# 📝 Question 2 – Student Record Management and File Operations

## 🎯 Objective

To create and manage student records using Linux commands by organizing data into files, extracting information, modifying file contents, creating hidden files, managing file permissions, and performing directory operations.

---

## 📋 Problem Statement

Perform the following tasks:

1. Create a subdirectory named **IBECSE** and create a file **NameList** containing the names of at least **10 friends**.
2. Create a file named **MarkList** containing the **Name, Register Number, Gender, and Mark** of at least **10 students**.
3. Create **MaleList** and **FemaleList** by extracting the corresponding records from **MarkList**.
4. Remove the **Gender** field from both files and convert **MaleList** to uppercase.
5. Return to the parent directory and create a hidden file **.Index** containing the directory listing.
6. Create another file named **FullIndex** containing detailed information about the current directory.
7. Change the permissions:
   - **FullIndex** → Read Only
   - **.Index** → Write Only
8. Create a file named **type1** containing all regular file names.
9. Copy **IBECSE** to **R2023CSE** and delete **IBECSE**.
10. Find the total number of students in **MaleList** and **FemaleList**.

---

# 💻 Implementation

## Step 1: Create the Subdirectory

```bash
mkdir IBECSE
cd IBECSE
```

---

## Step 2: Create NameList

```bash
touch NameList
nano NameList
```

### Sample Data

```text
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
```

---

## Step 3: Create MarkList

```bash
touch MarkList
nano MarkList
```

### Sample Data

```text
Arun      23BCS001    Male      98
Bala      23BCS002    Male      94
Charan    23BCS003    Male      91
Divya     23BCS004    Female    99
Ezhil     23BCS005    Male      95
Farhana   23BCS006    Female    96
Ganesh    23BCS007    Male      92
Hari      23BCS008    Male      90
Indhu     23BCS009    Female    97
John      23BCS010    Male      93
```

---

## Step 4: Extract Male and Female Student Records

Create **MaleList**

```bash
grep "Male" MarkList > MaleList
```

Create **FemaleList**

```bash
grep "Female" MarkList > FemaleList
```

---

## Step 5: Remove the Gender Field

For **MaleList**

```bash
awk '{print $1, $2, $4}' MaleList > temp
mv temp MaleList
```

For **FemaleList**

```bash
awk '{print $1, $2, $4}' FemaleList > temp
mv temp FemaleList
```

---

## Step 6: Convert MaleList to Uppercase

```bash
tr '[:lower:]' '[:upper:]' < MaleList > temp
mv temp MaleList
```

---

## Step 7: Create a Hidden Index File

Return to the parent directory.

```bash
cd ..
```

Create **.Index**

```bash
ls -laR > .Index
```

---

## Step 8: Create FullIndex

```bash
find . -ls > FullIndex
```

---

## Step 9: Change File Permissions

Make **FullIndex** Read Only

```bash
chmod 444 FullIndex
```

Make **.Index** Write Only

```bash
chmod 222 .Index
```

---

## Step 10: Store the Names of All Regular Files

```bash
find . -type f > type1
```

---

## Step 11: Copy and Delete the Directory

Copy **IBECSE**

```bash
cp -r IBECSE R2023CSE
```

Delete **IBECSE**

```bash
rm -r IBECSE
```

---

## Step 12: Count Student Records

Male students

```bash
wc -l MaleList
```

Female students

```bash
wc -l FemaleList
```

Total students

```bash
cat MaleList FemaleList | wc -l
```

---

# 📚 Commands Used

| Command | Description |
|---------|-------------|
| `mkdir` | Creates a new directory |
| `cd` | Changes the current working directory |
| `touch` | Creates an empty file |
| `nano` | Opens a file for editing |
| `grep` | Searches for matching patterns |
| `awk` | Extracts selected columns from a file |
| `tr` | Converts text from lowercase to uppercase |
| `ls -laR` | Displays recursive directory contents including hidden files |
| `find` | Searches for files and directories |
| `chmod` | Changes file permissions |
| `cp -r` | Copies directories recursively |
| `rm -r` | Removes directories recursively |
| `wc -l` | Counts the number of lines in a file |

---

# ✅ Result

Successfully created and managed student records using Linux file and directory management commands. Performed data extraction, text transformation, permission management, hidden file creation, directory copying, deletion, and record counting using standard Linux utilities.

# 📝 Question 3 – File Merging and Content Manipulation

## 🎯 Objective

To perform file manipulation operations in Linux by creating files, merging their contents, extracting specific lines, and displaying file contents with line numbers using standard Linux commands.

---

## 📋 Problem Statement

Perform the following tasks:

1. Create a directory named **Ex3** and change the working directory to **Ex3**.
2. Create three files:
   - **MarkList**
   - **NameList**
   - **StudRep**
3. Store at least **15 student records** in **MarkList** and **NameList**, and the representative's name in **StudRep**.
4. Merge the contents of **NameList** and **MarkList** into a file named **Detail1**.
5. Create another file **Detail2** by arranging the contents of **Detail1** in a single line.
6. Copy the **first 8 lines** of **Detail1** into **file1**.
7. Copy the **last 4 lines** of **file1** into **file2**.
8. Copy the contents of **Detail1** starting from **line 4** into **file3**.
9. Display the contents of **file3** along with line numbers.

---

# 💻 Implementation

## Step 1: Create the Directory

```bash
mkdir Ex3
cd Ex3
```

---

## Step 2: Create the Required Files

```bash
touch MarkList NameList StudRep
```

---

## Step 3: Add Data to the Files

Open the files using a text editor.

```bash
nano NameList
nano MarkList
nano StudRep
```

### Sample NameList

```text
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
```

### Sample MarkList

```text
98
94
91
99
95
96
92
90
97
93
89
88
94
96
91
```

### Sample StudRep

```text
Arun
```

---

## Step 4: Merge NameList and MarkList into Detail1

```bash
paste NameList MarkList > Detail1
```

---

## Step 5: Create Detail2

Arrange the contents of **Detail1** into a single line.

```bash
paste -s Detail1 > Detail2
```

---

## Step 6: Copy the First 8 Lines into file1

```bash
head -8 Detail1 > file1
```

---

## Step 7: Copy the Last 4 Lines of file1 into file2

```bash
tail -4 file1 > file2
```

---

## Step 8: Copy Detail1 Starting from Line 4 into file3

```bash
tail -n +4 Detail1 > file3
```

---

## Step 9: Display file3 with Line Numbers

```bash
cat -n file3
```

---

# 📄 Expected Output

### Detail1

```text
Arun      98
Bala      94
Charan    91
Divya     99
Ezhil     95
Farhana   96
Ganesh    92
Hari      90
Indhu     97
John      93
Kavin     89
Lakshmi   88
Manoj     94
Nisha     96
Praveen   91
```

---

### file1

```text
Arun      98
Bala      94
Charan    91
Divya     99
Ezhil     95
Farhana   96
Ganesh    92
Hari      90
```

---

### file2

```text
Ezhil     95
Farhana   96
Ganesh    92
Hari      90
```

---

### file3

```text
1  Divya     99
2  Ezhil     95
3  Farhana   96
4  Ganesh    92
5  Hari      90
6  Indhu     97
7  John      93
8  Kavin     89
9  Lakshmi   88
10 Manoj     94
11 Nisha     96
12 Praveen   91
```

---

# 📚 Commands Used

| Command | Description |
|---------|-------------|
| `mkdir` | Creates a new directory |
| `cd` | Changes the current working directory |
| `touch` | Creates empty files |
| `nano` | Opens a file for editing |
| `paste` | Merges files column-wise |
| `head` | Displays the first few lines of a file |
| `tail` | Displays the last lines or starts from a specified line |
| `cat -n` | Displays file contents with line numbers |

---

# ✅ Result

Successfully created files, merged multiple file contents, extracted specific portions of data using `head` and `tail`, generated new files, and displayed file contents with line numbers using standard Linux file manipulation commands.
