<h1 align="center">inet_4031_adduser_script</h1>


### Program Description

**Description**  
This program is designed for creating multiple user accounts on an Ubuntu Linux system. 
Using the create-users.py script allows users to create multiple user accounts in one operation because it automates by reading from an input file. 
The script executes the same system commands automatically by using Python’s os.system() function.
This input file contains a list of users to create usernames, passwords, first names, last names, and groups.
<br></br>
Users can manually create each user by using these commands.
- sudo adduser <username>
- sudo passwd <username>
- sudo adduser <username> <groupname>
<br></br>

Running those commands may face errors, and they take time to execute. <br></br>
Running the program manually with 'useradd' and 'passwd' commands in each user can make errors. This program is ensuring process fast, consistency and saving time.
<br></br>
<br></br>


### Program User Operation

The create-users.py script automates the process of creating user accounts on an Ubuntu system. Its main purpose is to replace the repetitive manual steps of adding users, 
setting passwords, and assigning groups with a single automated process. The script reads a structured input file (create-users.input), validates each line, and executes the necessary system commands 
to create each user account and assign group memberships.
<br></br>
This section should start off with a paragraph description, then have subsections for the following: <br></br>
**Step 1: Create the create-users.py Script**
- Write a Python script named create-users.py <br></br>
  $ vim create-users.py <br></br>
- This script reads a structured input file (create-users.input), which are:
    1. Creating user accounts, including username, firstname, lastname, password, and group
    2. Setting passwords
    3. Adding users to groups

**Step 2: Create a file named create-users.input in the same directory as create-users.py**
In this step you are going to create the "input" file.  The file that contains the list of users and groups we need to add to the server.
- Write a Python script named create-users.input
<br></br> $ vim create-users.input <br></br>
- Each line should contain five fields separated by colons: <br></br>
username:password:last_name:first_name:groups
<br></br>
**Apparent characteristics of the input file**
1. The input file contains a list of users, each user on its own line. 
2. Each line appears to be a colon (:) delimited line.
3. Each user line has 5 data fields, separated by a colon.
4. The data fields of a user line in left-to-right order appear to be username, password, last name, first name, and the list of groups the user should be a part of.
<br></br>

**Step 3: Run the Script in "Dry Run" Mode**
The first time you run this code you should do it in a way called making "dry run."  In other words the code will run, all the logic will run, but the code won't actually add the users.
<br></br>
$ ./create-users.py < create-users.input


<br></br>
### Input File Format 
The input file for the create-users.py script is named create-users.input. This file contains information about all the users you want to create. 
Each line in the file must contain five fields, separated by colons (:)
- Comment Lines: Any line beginning with a # is treated as a comment and will be skipped by the script.
- Skipping a Line: To skip a specific line without deleting it, simply add # at the beginning.
- No Group Assignment: If a user should not be added to any extra groups, put a single dash (-) in the groups field.



<br></br>
### Command Excuction##
Use this command to run the script
<br></br>
$  ./create-users.py < create-users.input
<br></br>
After run that command, the script reads the create-users.input file line by line. It skips any comment lines (lines starting with #) or lines that are improperly formatted.




<br></br>
### "Dry Run"
The dry-run mode allows the user to test the script without actually creating any accounts, setting passwords, or modifying group memberships. 
Dry run is useful for verifying the input file and script logic before making permanent changes to the system.
<br></br>
The script asks the user:

Would you like to run in dry-run mode? (Y/N):


<br></br>
