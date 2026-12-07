# Ex08 CAMU Schedule using Bootstrap
## Date:07-12-2026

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

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <title>CAMU Timetable - Yoga Sri</title>

    <!-- Bootstrap CSS -->
    <link rel="stylesheet"
    href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">

    <style>
        body {
            background-color: #f4f6f9;
            font-family: Arial, sans-serif;
            padding: 30px;
        }

        .logo {
            width: 100px;
            height: 100px;
            object-fit: contain;
            margin: 0 auto 15px;
        }

        h2 {
            color: #17365D;
            font-weight: bold;
            margin-bottom: 30px;
        }

        .table {
            background-color: white;
            box-shadow: 0 4px 12px rgba(0,0,0,0.12);
        }

        .table thead th {
            background-color: #17365D;
            color: white;
            text-align: center;
            padding: 15px !important;
        }

        .table tbody td,
        .table tbody th {
            text-align: center;
            vertical-align: middle !important;
            padding: 15px !important;
        }

        .table tbody th {
            background-color: #28527A;
            color: white;
        }

        .table-hover tbody tr:hover {
            background-color: #ffe5a3;
        }

        .lunch {
            background-color: #D6A84B !important;
            font-weight: bold;
        }

        .free {
            background-color: #DDF2E1;
            color: green;
            font-weight: bold;
        }

        .mentor {
            background-color: #FCE4D6;
            color: #9C3D10;
            font-weight: bold;
        }

        .subject-heading {
            color: #17365D;
            margin-top: 45px;
            margin-bottom: 20px;
            font-weight: bold;
        }

        footer {
            background: #17365D;
            color: white;
            padding: 15px;
            margin-top: 30px;
        }
        .logo {
            width: 350px;
            height: auto;
            display: block;
            margin: 0 auto 20px;
        }
    </style>
</head>

<body>

<div class="container">

    <!-- LOGO -->
    <div class="text-center">
        <img src="sec-logo-01as-2048x412.png" class="img-responsive logo"
             alt="College Logo">

        <h2>CAMU TIMETABLE YOGA SRI</h2>
    </div>

    <!-- TIMETABLE -->
    <div class="table-responsive">

        <table class="table table-bordered table-hover">

            <thead>
                <tr>
                    <th>Day/Time</th>
                    <th>Monday</th>
                    <th>Tuesday</th>
                    <th>Wednesday</th>
                    <th>Thursday</th>
                    <th>Friday</th>
                    <th>Saturday</th>
                </tr>
            </thead>

            <tbody>

                <tr>
                    <th>8-10</th>
                    <td>FWAD</td>
                    <td>C</td>
                    <td>FWAD</td>
                    <td class="free">FREE</td>
                    <td>FWAD</td>
                    <td>C</td>
                </tr>

                <tr>
                    <th>10-12</th>
                    <td>C</td>
                    <td>FWAD</td>
                    <td class="free">FREE</td>
                    <td>CN</td>
                    <td class="free">FREE</td>
                    <td>FWAD</td>
                </tr>

                <tr>
                    <th>12-1</th>
                    <td colspan="6" class="lunch">LUNCH</td>
                </tr>

                <tr>
                    <th>1-3</th>
                    <td colspan="2" class="free">FREE</td>
                    <td class="mentor">MENTOR MEET</td>
                    <td>C</td>
                    <td colspan="2">CN</td>
                </tr>

                <tr>
                    <th>3-5</th>
                    <td>CN</td>
                    <td class="free">FREE</td>
                    <td colspan="2">CN</td>
                    <td>C</td>
                    <td class="free">FREE</td>
                </tr>

            </tbody>

        </table>
    </div>

    <!-- SUBJECT DETAILS -->
    <h2 class="text-center subject-heading">
        SUBJECT DETAILS
    </h2>

    <div class="table-responsive">

        <table class="table table-striped table-bordered table-hover">

            <thead>
                <tr>
                    <th>S.No</th>
                    <th>Subject Code</th>
                    <th>Subject Name</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <th>1</th>
                    <td>19AI414</td>
                    <td>Fundamentals of Web Application Development</td>
                </tr>

                <tr>
                    <th>2</th>
                    <td>19CS406</td>
                    <td>Computer Network</td>
                </tr>

                <tr>
                    <th>3</th>
                    <td>19AI304</td>
                    <td>Fundamentals of C Programming</td>
                </tr>
            </tbody>

        </table>
    </div>

    <footer class="text-center">
        <p>CAMU TIMETABLE | Designed by Yoga Sri</p>
    </footer>

</div>

<!-- Bootstrap JavaScript -->
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>

<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>

</body>
</html>
```

## OUTPUT:
<img width="1917" height="831" alt="image" src="https://github.com/user-attachments/assets/e7e65fa8-8dc6-4306-aa88-99ea639078c8" />
<img width="1917" height="647" alt="image" src="https://github.com/user-attachments/assets/93075272-d393-40f7-b7c9-cc3c876c4bd6" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
