# Ex08 CAMU Schedule using Bootstrap
## Date:5/12/2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Timetable</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
    <nav class="navbar navbar-dark bg-dark">
        <div class="container">
            <a class="navbar-brand" href="#">Student Timetable</a>
        </div>
    </nav>

    <div class="container mt-4">
        <div class="text-center bg-primary text-white p-4 rounded">
            <h1>SLOT TIME TABLE</h1>
            <h4>STUDENT NAME - ROLL NO.</h4>
            <p>Academic Weekly Schedule</p>
        </div>

        <h3 class="mt-4 text-primary">Weekly Timetable</h3>

        <table class="table table-bordered table-striped text-center">
            <thead class="table-dark">
                <tr>
                    <th>Day</th>
                    <th>8-10</th>
                    <th>10-12</th>
                    <th>12-1</th>
                    <th>1-3</th>
                    <th>3-5</th>
                </tr>
            </thead>
            <tbody>
                <tr><td>Monday</td><td>PYTHON</td><td>ENGLISH</td><td rowspan="6" class="table-warning">LUNCH</td><td>WEB APP</td><td>FREE SLOT</td></tr>
                <tr><td>Tuesday</td><td>STATISTICS</td><td>PYTHON</td><td>ENGLISH</td><td>MACHINE</td></tr>
                <tr><td>Wednesday</td><td>WEB APP</td><td>FREE SLOT</td><td>C PROGRAM</td><td>PYTHON</td></tr>
                <tr><td>Thursday</td><td>ENGLISH</td><td>STATISTICS</td><td>WEB APP</td><td>MENTOR</td></tr>
                <tr><td>Friday</td><td>MACHINE</td><td>PYTHON</td><td>STATISTICS</td><td>FREE SLOT</td></tr>
                <tr><td>Saturday</td><td>C PROGRAM</td><td>WEB APP</td><td>ENGLISH</td><td>MENTOR</td></tr>
            </tbody>
        </table>

        <h3 class="mt-4 text-primary">Subject Details</h3>
        <table class="table table-bordered text-center">
            <tr><th>Subject Code</th><th>Subject Name</th></tr>
            <tr><td>CS101</td><td>Python</td></tr>
            <tr><td>CS102</td><td>Web Application</td></tr>
            <tr><td>CS103</td><td>Statistics</td></tr>
            <tr><td>CS104</td><td>English</td></tr>
        </table>
    </div>

    <footer class="bg-dark text-white text-center p-3 mt-4">
        Student Timetable | Designed using HTML, CSS and Bootstrap 5
        <br>Copyright 2026
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>

## OUTPUT:
<img width="490" height="311" alt="Screenshot 2026-12-05 220233" src="https://github.com/user-attachments/assets/fae5c2af-a7ca-43ea-8029-f785622c6c6d" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
