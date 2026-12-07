# Ex08 CAMU Schedule using Bootstrap
## Date:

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
```
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Student Timetable</title>

    <link rel="stylesheet"
    href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">

    <style>
        body {
            background-color: #F8F5FC;
            font-family: Arial, sans-serif;
        }

        .navbar {
            background-color: #49366F;
            border: none;
            border-radius: 0;
        }

        .navbar-brand {
            color: white !important;
            font-weight: bold;
        }

        h2 {
            color: #49366F;
            font-weight: bold;
            font-size: 22px;
        }

        .table {
            background-color: white;
            text-align: center;
        }

        th {
            text-align: center;
            padding: 12px !important;
        }

        td {
            padding: 12px !important;
        }

        .heading {
            background-color: #49366F !important;
            color: white !important;
            font-weight: bold;
            text-align: center;
        }

        .time {
            background-color: #F3ECFA;
            color: #49366F;
            font-weight: bold;
            text-align: center;
        }

        .free {
            background-color: #FCE4EC;
            color: #A83255;
            font-weight: bold;
        }

        .lunch {
            background-color: #E1F1E5;
            color: #34734A;
            font-weight: bold;
        }

        footer {
            background-color: #49366F;
            color: white;
            padding: 15px;
            margin-top: 25px;
        }
    </style>
</head>

<body>

    <!-- Navigation Bar -->
    <nav class="navbar navbar-inverse">
        <div class="container-fluid">
            <div class="navbar-header">
                <a class="navbar-brand" href="#">
                    MY COLLEGE TIMETABLE
                </a>
            </div>
        </div>
    </nav>

    <div class="container-fluid">

        <h2 class="text-center">
            WEEKLY TIME TABLE - MADHUSHRI T
        </h2>

        <br>

        <!-- Timetable -->
        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover">

                <tr class="heading">
                    <th>DAY / TIME</th>
                    <th>MONDAY</th>
                    <th>TUESDAY</th>
                    <th>WEDNESDAY</th>
                    <th>THURSDAY</th>
                    <th>FRIDAY</th>
                    <th>SATURDAY</th>
                </tr>

                <tr>
                    <th class="time">8.00am TO 9.30am</th>
                    <td>Fundamentals of Web Application</td>
                    <td>Fundamentals of Web Application</td>
                    <td class="free">FREE SLOT</td>
                    <td>Python Programming</td>
                    <td>Digital Electronics</td>
                    <td>Python Programming</td>
                </tr>

                <tr>
                    <th class="time">9.45am TO 11.15am</th>
                    <td>Python Programming</td>
                    <td>Calculus and Matrix Algebra</td>
                    <td class="free">FREE SLOT</td>
                    <td>Japanese Language N5 Basic</td>
                    <td class="free">FREE SLOT</td>
                    <td class="free">FREE SLOT</td>
                </tr>

                <tr>
                    <th class="time">11.30am TO 1.00pm</th>
                    <td colspan="6" class="lunch">
                        LUNCH / MENTOR MEET
                    </td>
                </tr>

                <tr>
                    <th class="time">1.15pm TO 2.45pm</th>
                    <td>Japanese Language N5 Basic</td>
                    <td>Digital Electronics</td>
                    <td class="free">FREE SLOT</td>
                    <td>Career Development Skills</td>
                    <td class="free">FREE SLOT</td>
                    <td>Fundamentals of Web Application</td>
                </tr>

                <tr>
                    <th class="time">3.00pm TO 4.45pm</th>
                    <td>Computer Architecture</td>
                    <td>Engineering Design and Modeling</td>
                    <td class="free">FREE SLOT</td>
                    <td>Computer Architecture</td>
                    <td>Calculus and Matrix Algebra</td>
                    <td>Engineering Design and Modeling</td>
                </tr>

            </table>

        </div>

        <br>

        <!-- Subject Details -->
        <h2 class="text-center">SUBJECT DETAILS</h2>

        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover">

                <tr class="heading">
                    <th>S. NO.</th>
                    <th>SUBJECT CODE</th>
                    <th>SUBJECT NAME</th>
                </tr>

                <tr>
                    <td>1</td>
                    <td>19MA201</td>
                    <td>Calculus and Matrix Algebra (CMA)</td>
                </tr>

                <tr>
                    <td>2</td>
                    <td>19AI301</td>
                    <td>Python Programming (PP)</td>
                </tr>

                <tr>
                    <td>3</td>
                    <td>19AI414</td>
                    <td>Fundamentals of Web Application (FWAD)</td>
                </tr>

                <tr>
                    <td>4</td>
                    <td>19CS305</td>
                    <td>Computer Architecture (CA)</td>
                </tr>

                <tr>
                    <td>5</td>
                    <td>19AI302</td>
                    <td>Engineering Design and Modeling (EDM)</td>
                </tr>

                <tr>
                    <td>6</td>
                    <td>19EY708</td>
                    <td>Career Development Skills (CDS)</td>
                </tr>

                <tr>
                    <td>7</td>
                    <td>19GE624</td>
                    <td>Japanese Language N5 Basic (JPN)</td>
                </tr>

                <tr>
                    <td>8</td>
                    <td>19EE404</td>
                    <td>Digital Electronics (DE)</td>
                </tr>

            </table>

        </div>

    </div>

    <!-- Footer -->
    <footer class="text-center">
        <p>Designed by Madhushri T</p>
        <p>B.E. Computer Science and Engineering</p>
    </footer>

</body>
</html>

```
## OUTPUT:

![alt text](WEB.EXP-8.png)


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
