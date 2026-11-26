# Ex02 Time Table
## Date:26/11/2026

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
~~~
<!DOCTYPE html>
<html lang="en">
<head>
    <body><img src="/static/logo.png" height="100" width="540"></body>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Weekly Timetable</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 24px;
      background: #f4f8fc;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      text-align: center;
      background: white;
    }

    th, td {
      border: 2px solid #24466b;
      padding: 16px 12px;
    }

    th {
      background: #c5e4fb;
      color: #102e55;
    }

    th:first-child {
      background: #28629a;
      color: white;
    }

    td:first-child {
      background: #d7ebfc;
      font-weight: bold;
    }

    .computer { background: #e6c5f7; }
    .python   { background: #c9efbd; }
    .japanese { background: #f5c2e7; }
    .fowa     { background: #a9e9ec; }
    .calculus { background: #ffd0a9; }
    .empd     { background: #d5b8f5; }
    .free     { background: #dce8f5; }

    @media (max-width: 700px) {
      body {
        margin: 8px;
      }

      th, td {
        padding: 10px 6px;
        font-size: 14px;
      }
    }
  </style>
</head>
<body>
  <table>
    <thead>
      <tr>
        <th>Day</th>
        <th>Period 1<br>08:00 AM – 09:29 AM</th>
        <th>Period 2<br>09:45 AM – 11:14 AM</th>
        <th>Period 3<br>01:15 PM – 02:44 PM</th>
        <th>Period 4<br>03:00 PM – 04:29 PM</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Monday</td>
        <td class="computer">Computer<br>Architecture</td>
        <td class="python">Python<br>Programming</td>
        <td class="japanese">Japanese</td>
        <td class="fowa">FOWA</td>
      </tr>
      <tr>
        <td>Tuesday</td>
        <td>Communicative<br>English</td>
        <td>Communicative<br>English</td>
        <td class="free">Free Period</td>
        <td class="free">Free Period</td>
      </tr>
      <tr>
        <td>Wednesday</td>
        <td class="calculus">Calculus and<br>Matrix</td>
        <td class="free">Free Period</td>
        <td class="free">Free Period</td>
        <td class="empd">EMPD</td>
      </tr>
      <tr>
        <td>Thursday</td>
        <td class="python">Python<br>Programming</td>
        <td class="japanese">Japanese<br>Language</td>
        <td class="fowa">FOWA</td>
        <td class="empd">EMPD</td>
      </tr>
      <tr>
        <td>Friday</td>
        <td class="python">Python<br>Programming</td>
        <td class="free">Free Period</td>
        <td class="free">Free Period</td>
        <td class="free">Free Period</td>
      </tr>
      <tr>
        <td>Saturday</td>
        <td class="calculus">Calculus and<br>Matrix</td>
        <td class="computer">Computer<br>Architecture</td>
        <td class="fowa">FOWA</td>
        <td class="free">Free Period</td>
      </tr>
    </tbody>
  </table>
</body>
</html>
~~~

## OUTPUT
![alt text](<WhatsApp Image 2026-11-26 at 22.28.16.jpeg>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
