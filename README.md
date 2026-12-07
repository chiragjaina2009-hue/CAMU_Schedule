# Ex08 CAMU Schedule using Bootstrap
## Date:3/12/2026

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
    <title>{% block title %}Dribbble Clone{% endblock %}</title>

    <!-- Bootstrap 5 CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="d-flex flex-column min-vh-100 bg-body-tertiary">

    <!-- Step 4: Dark navigation bar -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark py-3" data-bs-theme="dark">
        <div class="container-xxl">
            <a class="navbar-brand fw-bold fst-italic fs-3 me-4" href="#">dribbble</a>

            <button class="navbar-toggler" type="button" data-bs-toggle="collapse"
                    data-bs-target="#mainNav" aria-controls="mainNav"
                    aria-expanded="false" aria-label="Toggle navigation">
                <span class="navbar-toggler-icon"></span>
            </button>

            <div class="collapse navbar-collapse" id="mainNav">
                <ul class="navbar-nav me-auto mb-2 mb-lg-0">
                    <li class="nav-item"><a class="nav-link active fw-semibold" href="#">Inspiration</a></li>
                    <li class="nav-item"><a class="nav-link" href="#">Find Work</a></li>
                    <li class="nav-item"><a class="nav-link" href="#">Learn Design</a></li>
                    <li class="nav-item"><a class="nav-link" href="#">Go Pro</a></li>
                </ul>
                <ul class="navbar-nav ms-lg-auto">
                    <li class="nav-item"><a class="nav-link" href="#">Sign In</a></li>
                    <li class="nav-item"><a class="nav-link" href="#">Sign Up</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <main class="flex-grow-1">
        {% block content %}{% endblock %}
    </main>

    <!-- Step 9: Footer -->
    <footer class="bg-dark text-light py-4 mt-5">
        <div class="container-xxl text-center">
            <p class="mb-1 fw-semibold">HARSH DATTATRAY MORE</p>
            <p class="mb-0 text-secondary">Register Number: 26009045</p>
        </div>
    </footer>

    <!-- Bootstrap 5 JS (needed for the mobile menu) -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```
## OUTPUT:
<img width="1440" height="1580" alt="image" src="https://github.com/user-attachments/assets/27fd55d0-10f7-4ce5-82ad-053457c8676b" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
