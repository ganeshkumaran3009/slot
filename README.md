# Ex02 Time Table
## Date:03 Nov 2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>Slot Timetable</title>
</head>
<body>

<center>

<img src="/static/logo.png" width="450" alt="Saveetha Engineering College">

<h3>SLOT TIME TABLE - YOUR NAME (REGISTER NUMBER)</h3>

<table border="3" cellspacing="0" cellpadding="8"
       width="750" bgcolor="#00D5EF">

<tr bgcolor="yellow">
    <th>Day/Time</th>
    <th>Monday</th>
    <th>Tuesday</th>
    <th>Wednesday</th>
    <th>Thursday</th>
    <th>Friday</th>
</tr>

<tr align="center">
    <th bgcolor="yellow">8-10</th>
    <td>FUNDAMENTALS OF C PROGRAMMING</td>
    <td>COMMUNICATIVE ENGLISH</td>
    <td>PHYSICS FOR QUANTUM COMPUTATION</td>
    <td>STATISTICS AND NUMERICAL METHODS</td>
    <td>FUNDAMENTALS OF C PROGRAMMING</td>
</tr>

<tr align="center">
    <th bgcolor="yellow">10-12</th>
    <td>FREE SLOT</td>
    <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
    <td>PRINCIPLES OF CHEMISTRY IN ENGINEERING</td>
    <td>FREE SLOT</td>
    <td>STATISTICS AND NUMERICAL METHODS</td>
</tr>

<tr align="center">
    <th bgcolor="yellow">12-1</th>
    <th colspan="5">L U N C H</th>
</tr>

<tr align="center">
    <th bgcolor="yellow">1-3</th>
    <td>FREE SLOT</td>
    <td>FREE SLOT</td>
    <td>COMMUNICATIVE ENGLISH</td>
    <td>FUNDAMENTALS OF WEB APPLICATION</td>
    <td>SOFT SKILLS</td>
</tr>

<tr align="center">
    <th bgcolor="yellow">3-5</th>
    <td>STATISTICS AND NUMERICAL METHODS</td>
    <td>FREE SLOT</td>
    <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
    <td>PHYSICS FOR QUANTUM COMPUTATION</td>
    <td>PRINCIPLES OF CHEMISTRY IN ENGINEERING</td>
</tr>

</table>

<br>

<table border="1" cellspacing="0" cellpadding="5">

<tr>
    <th>S. No.</th>
    <th>Subject Code</th>
    <th>Subject Name</th>
</tr>

<tr>
    <td>1.</td>
    <td>19AI414</td>
    <td>Fundamentals of Web Application Development (FWAD)</td>
</tr>

<tr>
    <td>2.</td>
    <td>19AI304</td>
    <td>Fundamentals of C Programming</td>
</tr>

<tr>
    <td>3.</td>
    <td>19AI414</td>
    <td>Fundamentals of Web Application Development (FWAD)</td>
</tr>

<tr>
    <td>4.</td>
    <td>19CY205</td>
    <td>Principles of Chemistry in Engineering</td>
</tr>

<tr>
    <td>5.</td>
    <td>19MA211</td>
    <td>Statistics and Numerical Methods</td>
</tr>

</table>

</center>

</body>
</html>
```


## OUTPUT
![alt text](<Screenshot (18).png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
