# Ex04 Time Table
# Date:28/11/2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
<!DOCTYPE html>
<html>

<head>
    <title>Slot Timetable - Gopikha</title>

    <style>

        body {
            margin: 8px;
            background-color: white;
            font-family: Georgia, serif;
            color: #172554;
        }

        h3 {
            margin-top: 10px;
            font-size: 17px;
            color: #172554;
        }

        /* MAIN TIMETABLE */

        .timetable {
            width: 90%;
            margin: 0 auto 20px auto;
            border: 3px solid #172554;
            border-collapse: collapse;
        }

        .timetable th {
            background-color: #172554;
            color: white;
        }

        .timetable td {
            background-color: #E5EAF5;
            color: #172554;
        }

        .timetable tr:nth-child(even) td:not(.day):not(.vertical) {
            background-color: #F0EDFA;
        }

        .timetable td.day {
            background-color: #DCD6F7;
            color: #172554;
            font-weight: bold;
        }

        .timetable td.vertical {
            background-color: #D8F0E2;
            color: #174B38;
            font-weight: bold;
            text-align: center;
            vertical-align: middle;
            line-height: 1.1;
        }

        .timetable th,
        .timetable td {
            border: 2px solid #172554;
            padding: 7px 10px;
            font-size: 14px;
        }

        /* SUBJECT DETAILS TABLE */

        .subject-table {
            width: 90%;
            margin: 20px auto;
            border: 3px solid #172554;
            border-collapse: collapse;
        }

        .subject-table th,
        .subject-table td {
            border: 2px solid #8993AA;
            padding: 10px;
            font-size: 14px;
        }

        .subject-table th {
            text-align: center;
            background-color: #DCD6F7;
            color: #172554;
        }

        .subject-table td:first-child,
        .subject-table td:nth-child(2) {
            text-align: center;
        }

        .subject-table td:last-child {
            text-align: left;
        }

        /* COMMON STYLING */

        table {
            border-collapse: collapse;
        }

        .vertical {
            writing-mode: horizontal-tb;
            text-align: center;
            vertical-align: middle;
            line-height: 1.1;
        }

    </style>

</head>

<body>

    <!-- COLLEGE LOGO -->

    <center>
        <img src="saveetha_logo.png"
             width="300"
             alt="Saveetha Engineering College Logo">
    </center>


    <!-- HEADING -->

    <h3 style="text-align:center; margin-bottom:0;">
        SLOT TIMETABLE - GOPIKHA SRI C
    </h3>


    <!-- MAIN TIMETABLE -->

    <table class="timetable">

        <tr>
            <th>Day/time</th>
            <th>8.00 to 9.30 AM</th>
            <th>9.45 to 11.15 AM</th>
            <th>11.30 to 12.15 PM</th>
            <th>12.15 to 1.00 PM</th>
            <th>1.15 to 2.45 PM</th>
            <th>3.00 to 4.30 PM</th>
        </tr>


        <tr>
            <td class="day">Monday</td>

            <td>FWAD</td>

            <td>Python</td>

            <td class="vertical" rowspan="6">
                L<br>U<br>N<br>C<br>H
            </td>

            <td class="vertical" rowspan="6">
                M<br>E<br>N<br>T<br>O<br>R<br>
                M<br>E<br>E<br>T
            </td>

            <td>Free Slot</td>

            <td>Free Slot</td>
        </tr>


        <tr>
            <td class="day">Tuesday</td>

            <td>Web</td>

            <td>Calculus and Matrix Algebra</td>

            <td>Calculus and Matrix Algebra</td>

            <td>Free Slot</td>
        </tr>


        <tr>
            <td class="day">Wednesday</td>

            <td>Free Slot</td>

            <td>Free Slot</td>

            <td>Free Slot</td>

            <td>EMPD</td>
        </tr>


        <tr>
            <td class="day">Thursday</td>

            <td>Python</td>

            <td>Computer Architecture</td>

            <td>EDM</td>

            <td>EMPD</td>
        </tr>


        <tr>
            <td class="day">Friday</td>

            <td>Python</td>

            <td>Free Slot</td>

            <td>Free Slot</td>

            <td>Free Slot</td>
        </tr>


        <tr>
            <td class="day">Saturday</td>

            <td>Computer Architecture</td>

            <td>EDM</td>

            <td>Web</td>

            <td>Free Slot</td>
        </tr>

    </table>


    <!-- SUBJECT DETAILS TABLE -->

    <table class="subject-table">

        <tr>
            <th>S.No</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>


        <tr>
            <td>1.</td>

            <td>19AI414</td>

            <td>
                Fundamentals of Web Application Development (Web)
            </td>
        </tr>


        <tr>
            <td>2.</td>

            <td>19AI301</td>

            <td>Python</td>
        </tr>


        <tr>
            <td>3.</td>

            <td>19MA201</td>

            <td>Calculus and Matrix Algebra</td>
        </tr>


        <tr>
            <td>4.</td>

            <td>19CS305</td>

            <td>Computer Architecture (CA)</td>
        </tr>


        <tr>
            <td>5.</td>

            <td>19AI302</td>

            <td>Engineering Design and Modelling (EDM)</td>
        </tr>


        <tr>
            <td>6.</td>

            <td>19AI303</td>

            <td>
                Engineering Mechanics and Product Development (EMPD)
            </td>
        </tr>

    </table>

</body>

</html>

```
# OUTPUT
<img width="1912" height="860" alt="image" src="https://github.com/user-attachments/assets/96a47c5c-1f13-46da-86e0-583171e6e7d9" />

# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
