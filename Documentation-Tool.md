# Documentation Tool: phpDocumentor

# Download the phpDocumentor .phar File


If you haven't already done so, download the phpDocumentor.phar file from the phpDocumentor download page. 

# Move the .phar File


Place the downloaded phpDocumentor.phar file in a directory where you plan to keep it. For example, you might create a directory like C:\phpDocumentor and move the .phar file there. 

# Add C:\phpDocumentor to Your System PATH

Ensure that PHP  and phpDocumentor is added to your system's PATH environment variable if it isn't already. This allows you to run php commands from any directory. 

# Open Environment Variables:
* Window+ x
* System
* 1. Device specification
> Advanced System Settings
* Advanced tab
> Environmental Variable
> System variable -> Path ->New  ->C:\phpDocumentor
* Press ok

#Create a Batch File for phpDocumentor

To simplify running phpDocumentor.phar, you can create a batch file that you can call from the command line.

* Open a Text Editor:
Open Notepad or another text editor.
* Create the Batch File:
Add the following content to the text file:

`@echo off`
`php "C:\phpDocumentor\phpDocumentor.phar" %*`


Save the file as phpdoc.bat in a directory that's included in your system's PATH (e.g., C:\phpDocumentor).
Verify Installation

# Open Command Prompt:
Press Win + R, type cmd, and press Enter.

# Check phpDocumentor:
Type `_phpdoc --version_` and press Enter.
You should see the version information for phpDocumentor, confirming that it is correctly installed.
Generate Documentation
Now that phpDocumentor is installed, you can generate documentation for your PHP project.

# Navigate to Your Project Directory:
Use the cd command to navigate to the root directory of your PHP project.(in cmd)

`cd path\to\your\project`(eg: ../htdocs/project/..)
Run phpDocumentor:
Execute phpDocumentor to generate the documentation.
(in cmd)

`phpdoc`


By default, phpDocumentor will look for source files in the current directory and output the documentation in the output directory.

## An example:
![Screenshot 2024-05-22 144051](https://github.com/MSadatAnik/Airplane-Ticket-Management-System/assets/166118127/b61d7050-2120-4036-9c1a-e6021c8bf50b)
