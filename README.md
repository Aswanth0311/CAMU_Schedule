# Ex08 CAMU Schedule using Bootstrap
## Date: 10/12/2026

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
Here’s the complete `index.html` code. It uses Bootstrap classes only, with no custom CSS. Replace **Student Name** and the sample timetable with your details.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>CAMU Schedule</title>
  <link
    href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
    rel="stylesheet">
</head>
<body class="bg-light">

  <nav class="navbar navbar-dark bg-primary">
    <div class="container">
      <a class="navbar-brand fw-bold" href="#">CAMU Schedule</a>
    </div>
  </nav>

  <main class="container py-4 py-md-5">
    <div class="text-center mb-4">
      <h1 class="h2 fw-bold">Class Timetable</h1>
      <p class="text-secondary mb-0">Daily schedule · Monday to Friday</p>
    </div>

    <div class="table-responsive shadow-sm rounded">
      <table class="table table-bordered table-striped table-hover align-middle mb-0">
        <thead class="table-primary">
          <tr>
            <th scope="col">Time</th>
            <th scope="col">Monday</th>
            <th scope="col">Tuesday</th>
            <th scope="col">Wednesday</th>
            <th scope="col">Thursday</th>
            <th scope="col">Friday</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th scope="row">9:00 – 10:00</th>
            <td>Mathematics</td>
            <td>English</td>
            <td>Physics</td>
            <td>Mathematics</td>
            <td>Computer Science</td>
          </tr>
          <tr>
            <th scope="row">10:00 – 11:00</th>
            <td>Physics</td>
            <td>Mathematics</td>
            <td>English</td>
            <td>Chemistry</td>
            <td>Mathematics</td>
          </tr>
          <tr>
            <th scope="row">11:00 – 11:15</th>
            <td colspan="5" class="text-center fw-semibold table-light">
              Short Break
            </td>
          </tr>
          <tr>
            <th scope="row">11:15 – 12:15</th>
            <td>Computer Science</td>
            <td>Chemistry</td>
            <td>Mathematics</td>
            <td>English</td>
            <td>Physics</td>
          </tr>
          <tr>
            <th scope="row">12:15 – 1:15</th>
            <td>English</td>
            <td>Computer Science</td>
            <td>Chemistry</td>
            <td>Physics</td>
            <td>Laboratory</td>
          </tr>
          <tr>
            <th scope="row">1:15 – 2:00</th>
            <td colspan="5" class="text-center fw-semibold table-light">
              Lunch Break
            </td>
          </tr>
          <tr>
            <th scope="row">2:00 – 3:00</th>
            <td>Chemistry</td>
            <td>Physics</td>
            <td>Computer Science</td>
            <td>Laboratory</td>
            <td>Physical Education</td>
          </tr>
          <tr>
            <th scope="row">3:00 – 4:00</th>
            <td>Laboratory</td>
            <td>Library</td>
            <td>Project Work</td>
            <td>Computer Science</td>
            <td>Class Meeting</td>
          </tr>
        </tbody>
      </table>
    </div>

    <p class="small text-secondary mt-3">
      Sample timetable. Update subjects and times to match your class schedule.
    </p>
  </main>

  <footer class="bg-white border-top py-3">
    <div class="container text-center text-secondary">
      Prepared by <span class="fw-semibold">Student Name</span>
    </div>
  </footer>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

## OUTPUT:
<img width="1892" height="897" alt="image" src="https://github.com/user-attachments/assets/67494062-57fa-4535-ba72-76af4efb6ee3" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
