
A web application to calculate Simple Interest.

Formula:

SI = (P × R × N) / 100

where

P = Principal

R = Rate of Interest

N = Time in Years

---

- HTML
- CSS
- JavaScript

---


- User-friendly interface
- Calculates Simple Interest instantly
- Input validation

---

Clone repository

```bash
git clone https://github.com/username/SimpleInterestCalculator.git
```

Open

```
index.html
```

in browser.

---


```
git init
git add .
git commit -m "Initial implementation"
git push origin main
```

---


```bash
docker pull jenkins/jenkins:lts
```


```bash
docker run -d \
-p 8080:8080 \
-p 50000:50000 \
--name jenkins \
jenkins/jenkins:lts
```


```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

```
http://localhost:8080
```

Install Suggested Plugins.

Create Admin User.

---

Dashboard

↓

New Item

↓

Pipeline

↓

Configure

↓

Pipeline Script

Example:

```groovy
pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/username/SimpleInterestCalculator.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Build Successful'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Successful'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment Successful'
            }
        }
    }
}
```

Click

```
Build Now
```

Pipeline executes automatically.
