**create new repository:**


**Dependabot-1**


**add 3 files name as:**


1 Dockerfile


2 index.html


3 requirements.txt



**1 Dockerfile:**


FROM python:3.6  # Deprecated and vulnerable

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["python", "app.py"]



**2 index.html**


<!DOCTYPE html>
<html>
<head>
    <title>Vulnerable Page</title>
    <!-- jQuery version with known vulnerabilities -->
    <script src="https://code.jquery.com/jquery-1.11.1.min.js"></script>
</head>
<body>
    <h1>Hello Vulnerable World!</h1>
    <script>
        $(document).ready(function () {
            alert("This uses outdated jQuery!");
        });
    </script>
</body>
</html>



**3 requirements.txt**


Flask==1.0  # Old and has known vulnerabilities
requests==2.19.1  # Outdated with SSL-related issues
Django==2.2.10  # Vulnerable to XSS and SQL injection







