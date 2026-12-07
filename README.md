# DevOps Principles and Practices – Laboratory (BTSE531)

![AWS EC2](https://img.shields.io/badge/AWS-EC2-orange?logo=amazonaws)
![Git](https://img.shields.io/badge/Git-GitHub-black?logo=github)
![Docker](https://img.shields.io/badge/Docker-containers-2496ED?logo=docker&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-automation-EE0000?logo=ansible&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Amazon%20Linux%202023-FCC624?logo=linux&logoColor=black)

Lab manual and step-by-step guides for the ten DevOps experiments of **BTSE531**, all performed on **AWS EC2** (Amazon Linux).

> **S-VYASA Deemed to be University**
> School of Advanced Studies, Rajarajeshwari Nagar, Bengaluru – 560059

---

## Table of Contents

| # | Experiment | Topic |
|---|-----------|-------|
| 1 | [Git and GitHub on EC2](#experiment-1-git-and-github-on-ec2) | Git basics, SSH keys, push/pull with GitHub |
| 2 | [Flask App with Git](#experiment-2-flask-app-with-git) | Deploy a Flask app on EC2 and version it with Git |
| 3 | [Ansible and Nginx](#experiment-3-ansible-and-nginx) | Install and start Nginx with an Ansible playbook |
| 4 | [Gradle with Java](#experiment-4-gradle-with-java) | Build automation with Gradle and a dependency |
| 5 | [Dockerizing a Flask App](#experiment-5-dockerizing-a-flask-app) | Dockerfile, image build, port mapping |
| 6 | [Docker Container Management](#experiment-6-docker-container-management) | Container life cycle commands |
| 7 | [Maven with Java](#experiment-7-maven-with-java) | Maven lifecycle with `pom.xml` |
| 8 | [Linux Security](#experiment-8-linux-security) | Users, permissions, login auditing |
| 9 | [Linux Monitoring Tools](#experiment-9-linux-monitoring-tools) | `top`, `htop`, `iostat`, `vmstat`, `stress-ng` |
| 10 | [Linux Log Monitoring](#experiment-10-linux-log-monitoring) | `journalctl`, `logger`, security log analysis |

---

## Common Prerequisites

- An **AWS account** with access to EC2
- An **Amazon Linux** instance (`t3.micro`, free-tier eligible)
- A modern web browser (Chrome / Edge / Firefox)
- A **GitHub account** (Experiments 1 and 2)

> [!IMPORTANT]
> Always **Stop** the instance when you finish (*Instance state → Stop instance*). **Never Terminate** it, and delete any extra Security Group rules you added (keep port 22).

---

# Experiment 1: Git and GitHub on EC2

**Explore Git and GitHub commands using Amazon EC2.**

## Aim

To set up a cloud development environment using an Amazon EC2 instance and to perform the basic Git operations – initialising a repository, creating and switching branches, committing, merging, and pushing code to a remote GitHub repository.

## Tools Required

- AWS account with access to EC2 (Amazon Linux instance, `t3.micro`)
- Web browser (Chrome / Edge / Firefox)
- Command Prompt / Terminal with SSH client (on the local computer)
- Git (installed on the EC2 instance)
- GitHub account with SSH key authentication

## Procedure

### Part A – Launch the EC2 instance

1. Log in to the AWS Management Console as **Root User**. In the search bar type `EC2` and open the EC2 service.
2. Click **Launch Instance** and give the instance a name, for example `Git-DevLab-Server`.
3. Choose the **Amazon Linux AMI** (free-tier eligible) and select **t3.micro** as the instance type.
4. Click **Create new key pair**. Name: `git-Devlab-key`, Type: **RSA**, Format: **.pem**. Click **Create key pair**; the `.pem` file is downloaded. Save it safely because it is needed to connect.
5. Under *Network settings*, keep **Allow SSH traffic from** ticked and choose **My IP** so that only your computer can connect.
6. Click **Launch Instance**, wait until the Instance state is **Running** and copy the **Public IPv4 address**.

### Part B – Connect to the instance and install Git

7. Open Command Prompt on the local computer (open the folder containing the `.pem` file and type `cmd` in the address bar) and move to the folder where the key file is saved:

   ```bash
   cd Downloads
   ```

8. Set permissions on the key file. On Windows:

   ```bat
   icacls git-Devlab-key.pem /inheritance:r /grant "%USERNAME%:R"
   ```

   > On macOS / Linux use: `chmod 400 git-Devlab-key.pem`

9. Connect to the EC2 instance (replace `<your-instance-ip>` with the Public IPv4 address):

   ```bash
   ssh -i git-Devlab-key.pem ec2-user@<your-instance-ip>
   ```

10. Update the package list and install Git:

    ```bash
    sudo yum update -y
    sudo yum install git -y
    ```

11. Check that Git is installed (the version number is displayed):

    ```bash
    git -v
    ```

### Part C – Git configuration

12. Tell Git your user name and e-mail (the e-mail must match your GitHub e-mail):

    ```bash
    git config --global user.name "Your Full Name"
    git config --global user.email <your_github_login_id>
    ```

### Part D – Connect EC2 to GitHub using SSH

13. Generate an SSH key pair. Press **Enter** for the default file location (`/home/ec2-user/.ssh/id_rsa`) and press **Enter** twice for an empty passphrase. Use the same e-mail as in `git config`.

    ```bash
    ssh-keygen -t rsa -b 4096 -C <your_github_login_id>
    ```

14. List the `.ssh` folder (`id_rsa` = private key, `id_rsa.pub` = public key) and display the public key. Copy the whole output (starts with `ssh-rsa` and ends with the e-mail).

    ```bash
    ls -la ~/.ssh/
    cat ~/.ssh/id_rsa.pub
    ```

15. Add the key to GitHub: **profile picture → Settings → SSH and GPG keys → New SSH key**. Give a title (e.g. `EC2-Git-DevLab`), paste the public key in the *Key* field and click **Add SSH key**.

16. Verify the SSH connection with GitHub (the message *"You've successfully authenticated"* should appear):

    ```bash
    ssh -T git@github.com
    ```

### Part E – Git workflow (local repository)

17. Create a new folder and move into it:

    ```bash
    mkdir devops-git-lab
    cd devops-git-lab
    ```

18. Initialise a Git repository with the default branch name `main`:

    ```bash
    git init -b main
    ```

19. Create a README file:

    ```bash
    echo "# DevOps Git Practice Project" > README.md
    ```

20. Check the status. `README.md` is shown as *untracked*:

    ```bash
    git status
    ```

21. Add the file to the staging area and commit it with a message:

    ```bash
    git add README.md
    git commit -m "Initial commit: Added README file"
    ```

22. Create a new branch `feature-update` and switch to it (`-b` means create and switch):

    ```bash
    git checkout -b feature-update
    ```

23. Add a new line to `README.md`, then stage and commit the change:

    ```bash
    echo "- This project is for learning Git branching." >> README.md
    git add README.md
    git commit -m "Updated README with project details"
    ```

24. Switch back to the `main` branch and merge `feature-update` into it:

    ```bash
    git checkout main
    git merge feature-update
    ```

### Part F – Push the code to GitHub

25. On GitHub.com create a new repository (e.g. `DevOps-git-labs`). **Do not** initialise it with a README or `.gitignore`. Copy its SSH URL.

26. Connect the local repository to the remote repository and check it:

    ```bash
    git branch -M main
    git remote add origin git@github.com:<your-username>/DevOps-git-labs.git
    git remote -v
    ```

    > If the error *"remote origin already exists"* appears, use:
    > `git remote set-url origin git@github.com:<your-username>/DevOps-git-labs.git`

27. Push the code and set the upstream (`-u`) for future pushes:

    ```bash
    git push -u origin main
    ```

    > If the push is rejected (non-fast-forward), use `git push -u origin main --force`. Refresh the GitHub page to see the uploaded files.

### Part G – Pull changes from GitHub

28. On GitHub, edit `README.md` using the web editor and commit the change (this acts like a change made by another developer).

29. In the EC2 terminal pull the latest changes and view the file:

    ```bash
    git pull origin main
    cat README.md
    ```

### Part H – Stop the instance

30. To save AWS credits, stop the instance: **AWS Console → EC2 → Instances → select the instance → Instance state → Stop instance** (do **not** Terminate). It can also be stopped from the terminal:

    ```bash
    sudo shutdown now -h
    ```

## Result

An Amazon EC2 instance was launched and Git was installed and configured on it. An SSH key was added to GitHub, and the Git commands `init`, `status`, `add`, `commit`, `branch`, `checkout`, `merge`, `remote`, `push` and `pull` were executed to manage a repository and push it to GitHub.

---

# Experiment 2: Flask App with Git

**Develop a simple Flask web application, deploy it on an EC2 instance, and manage the code using Git version control.**

## Aim

To develop a simple Flask web application, deploy it on an EC2 instance using the in-browser terminal (EC2 Instance Connect), and manage the code using Git version control with GitHub.

## Tools Required

- AWS EC2 – Amazon Linux 2023 instance (from Experiment 1)
- EC2 Instance Connect (browser terminal) and Security Group
- Git, Python 3, pip and Flask
- GitHub account with a Personal Access Token (PAT)
- Web browser (Chrome / Edge / Firefox)

## Procedure

### Part A – Start the instance and open the security group ports

1. Go to **AWS Console → EC2 → Instances**. Select the instance from Experiment 1, click **Instance state → Start instance** and wait for the state **Running**.
2. Click **Connect → In Web Browser**, keep the default *EC2 Instance Connect* with user name `ec2-user` and click **Connect**. A new browser tab opens with the shell prompt `[ec2-user@ip-... ~]$`.
3. Select the instance, open the **Security** tab and click the Security Group name. Click **Inbound rules → Edit inbound rules → Add rule** and add the following rules, then click **Save rules**:

   | Type | Protocol | Port | Source | Purpose |
   |------|----------|------|--------|---------|
   | SSH | TCP | 22 | 0.0.0.0/0 | Needed for browser EC2 Instance Connect |
   | Custom TCP | TCP | 5000 | 0.0.0.0/0 | Flask web app traffic |

### Part B – Install Git, Python and Flask

4. Install Git, Python 3 and pip, then install Flask:

   ```bash
   sudo yum install git python3 python3-pip -y
   pip3 install flask
   ```

5. Verify the Flask installation:

   ```bash
   python3 -c "import flask; print(flask.__version__)"
   ```

### Part C – Create the Flask application

6. Create the project folder and move into it:

   ```bash
   mkdir -p ~/flask-app && cd ~/flask-app
   ```

7. Create `app.py` directly using `cat` (this avoids editor formatting errors):

   ```bash
   cat << 'EOF' > app.py
   from flask import Flask

   app = Flask(__name__)

   @app.route('/')
   def home():
       return "Welcome to DevOps Lab! Flask app is running."

   @app.route('/health')
   def health():
       return {"status": "healthy"}

   if __name__ == '__main__':
       app.run(host='0.0.0.0', port=5000)
   EOF
   ```

### Part D – Run the application in the background

8. Run the Flask app in the background using `nohup` and check the log file (it should show `Running on http://0.0.0.0:5000`):

   ```bash
   nohup python3 app.py > flask.log 2>&1 &
   cat flask.log
   ```

9. Open the web browser on the PC and visit the URL below. The page shows *"Welcome to DevOps Lab! Flask app is running."* You can also test from the terminal (the second command shows the health status):

   ```text
   http://<your-ec2-public-ip>:5000
   ```

   ```bash
   curl http://localhost:5000
   curl http://localhost:5000/health
   ```

### Part E – Initialise Git and push to GitHub

10. Generate a **Personal Access Token** on GitHub: *Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token (classic)*. Note: `DevOps-Lab`, Expiration: 7 days, tick the **repo** scope, click **Generate token** and copy the token (`ghp_...`).

11. Create a new repository named `flask-ec2-app` on GitHub.com.

12. In the EC2 browser terminal initialise Git, commit and push using the token in the URL (replace the placeholders):

    ```bash
    cd ~/flask-app
    echo "__pycache__/" > .gitignore
    git init
    git add .
    git commit -m "Initial commit: Flask application"
    git branch -M main
    git remote add origin https://<your-username>:<your-token>@github.com/<your-username>/flask-ec2-app.git
    git push -u origin main --force
    ```

    > [!WARNING]
    > The token is embedded in the remote URL. Never commit it or share screenshots of it, and delete the token on GitHub when the lab is finished.

13. Test the application again in the browser at `http://<your-ec2-public-ip>:5000` and check that the code is visible in the GitHub repository.

### Part F – Pull changes from GitHub and reload the application

14. Open `flask-ec2-app` on GitHub → click `app.py` → click the pencil icon (*Edit this file*). Add the `/hello` route directly after `/health` and click **Commit changes**:

    ```python
    @app.route('/hello')
    def hello():
        return "Hello from GitHub!"
    ```

15. In the EC2 terminal pull the update and restart Flask with one command. (If the prompt hangs because of job messages, press Enter.)

    ```bash
    cd ~/flask-app && git pull origin main && (sudo fuser -k 5000/tcp 2>/dev/null; nohup python3 app.py > flask.log 2>&1 &)
    ```

16. Test the new route in the browser – *"Hello from GitHub!"* should be displayed. The same can be checked from the terminal:

    ```text
    http://<your-ec2-public-ip>:5000/hello
    ```

    ```bash
    curl http://localhost:5000/hello
    ```

### Part G – Clean up

17. Delete the **Custom TCP port 5000** rule: *AWS Console → EC2 → Security Groups → select the group → Inbound rules → Edit inbound rules* → delete the port 5000 rule (keep port 22) → **Save rules**. Then stop the instance: **Instance state → Stop instance** (do not Terminate).

## Result

A simple Flask web application was developed and deployed on an EC2 instance, run in the background on port 5000, and its code was managed with Git and GitHub. A new `/hello` route added on GitHub was pulled to the instance and the application was reloaded successfully.

---

# Experiment 3: Ansible and Nginx

**Write an Ansible playbook to install and start Nginx on the localhost and automate server configuration using AWS EC2.**

## Aim

To write and execute an Ansible playbook that installs and starts the Nginx web server on the same EC2 instance (localhost) and automates the server configuration.

## Tools Required

- AWS EC2 – Amazon Linux instance (same instance as Experiment 1)
- EC2 Instance Connect (browser terminal)
- Ansible (installed using `pip3`), Python 3 pip
- Nginx web server
- Web browser (Chrome / Edge / Firefox)

## Procedure

### Part A – Start the instance and connect

1. Open **AWS Management Console → EC2 → Instances**. Select the instance and, if it is stopped, click **Instance state → Start instance**.
2. When the state is *Running*, click **Connect**, select the **EC2 Instance Connect** tab (User name: `ec2-user`) and click **Connect**. Click the **Refresh** button next to Connect and wait for 10 seconds. A browser tab opens with the prompt `[ec2-user@ip-... ~]$`.

### Part B – Install Ansible

3. Install pip, install Ansible for the current user, add its folder to `PATH` and reload the shell settings:

   ```bash
   sudo yum install python3-pip -y
   pip3 install ansible --user
   echo 'export PATH=$PATH:~/.local/bin' >> ~/.bashrc
   source ~/.bashrc
   ```

4. Verify that Ansible is installed (the version information is displayed):

   ```bash
   ansible --version
   ```

### Part C – Project folder and inventory file

5. Create the project folder and an inventory file. The inventory lists `localhost` with a local connection, so the same EC2 instance is both the control node and the managed node:

   ```bash
   mkdir -p ~/ansible-lab
   cd ~/ansible-lab

   cat << 'EOF' > inventory.ini
   [webservers]
   localhost ansible_connection=local
   EOF
   ```

6. Test the inventory with the `ping` module:

   ```bash
   ansible -i inventory.ini webservers -m ping
   ```

### Part D – Create and run the playbook

7. Create the playbook `install-nginx.yml` (all tasks must be indented at the same level):

   ```bash
   cat << 'EOF' > install-nginx.yml
   ---
   - name: Install and start Nginx web server
     hosts: webservers
     become: yes
     tasks:
       - name: Install Nginx
         dnf:
           name: nginx
           state: present

       - name: Start and enable Nginx service
         service:
           name: nginx
           state: started
           enabled: yes

       - name: Check Nginx status
         command: systemctl status nginx
         register: nginx_status
         changed_when: false

       - name: Display Nginx status
         debug:
           msg: "Nginx is running!"
         when: "'active (running)' in nginx_status.stdout"
   EOF
   ```

8. Execute the playbook. The `PLAY RECAP` shows `ok=… changed=… failed=0`:

   ```bash
   ansible-playbook -i inventory.ini install-nginx.yml
   ```

### Part E – Verify Nginx

9. **Terminal verification** – check that the service is active (output: `active`):

   ```bash
   systemctl is-active nginx
   ```

10. Test the local HTTP response (`HTTP/1.1 200 OK` from `Server: nginx`) and print the full HTML of the default Nginx page:

    ```bash
    curl -I http://localhost
    curl http://localhost
    ```

11. **Browser verification** – go to *AWS Console → EC2 → Instances → Security tab → Security Group → Inbound rules → Edit inbound rules → Add rule*. Keep SSH (TCP 22, 0.0.0.0/0) and add **HTTP** (TCP 80, 0.0.0.0/0, description: *Nginx inbound web traffic – delete after testing*). Click **Save rules**.

12. Open a new browser tab on the computer and go to the address below. The *"Welcome to nginx!"* page is displayed:

    ```text
    http://<YOUR_EC2_PUBLIC_IP>
    ```

### Part F – Clean up

13. Delete the **Port 80 (HTTP)** rule from the Security Group (leave Port 22 untouched) and click **Save rules**. Then stop the instance: **Instance state → Stop instance** (never Terminate).

## Result

An Ansible playbook was written and executed on the localhost of the EC2 instance. Nginx was installed, started and enabled using the playbook, and its working was verified from the terminal and from the web browser.

---

# Experiment 4: Gradle with Java

**Create a Gradle project with a simple Java application, define dependencies in `build.gradle`, and automate the build process using AWS EC2.**

## Aim

To create a Java application managed by Gradle on an Amazon Linux EC2 instance, declare an external dependency in `build.gradle`, automate compiling and packaging of an executable JAR, and verify the output from the terminal.

## Tools Required

- AWS EC2 – Amazon Linux 2023 instance
- EC2 Instance Connect (browser terminal)
- OpenJDK 17 (Amazon Corretto 17)
- Gradle 8.5
- Apache Commons Lang (`commons-lang3` 3.14.0) from Maven Central
- Web browser (Chrome / Edge / Firefox)

## Procedure

### Part A – Start the EC2 instance and connect

1. Open **AWS Management Console → EC2 → Instances**. Select your instance and, if it is stopped, click **Instance state → Start instance**. Wait until the status checks show **3/3 checks passed**.
2. Click the orange **Connect** button, choose the **EC2 Instance Connect** tab (User name: `ec2-user`) and click **Connect**. A browser tab opens with the Linux shell prompt `[ec2-user@ip-... ~]$`.

### Part B – Install Java 17 and Gradle 8.5

3. Install Corretto 17, download and unzip Gradle 8.5 into `/opt` and link it so that the `gradle` command works everywhere:

   ```bash
   sudo dnf install java-17-amazon-corretto-devel -y
   cd /opt
   sudo wget -q https://services.gradle.org/distributions/gradle-8.5-bin.zip
   sudo unzip -qo gradle-8.5-bin.zip
   sudo ln -sf /opt/gradle-8.5/bin/gradle /usr/local/bin/gradle
   cd ~
   ```

4. Verify the installation (Amazon Corretto-17 and Gradle 8.5 are displayed):

   ```bash
   java -version && gradle -v
   ```

### Part C – Project setup and `build.gradle`

5. Create the folder structure and the build script `build.gradle` with the Maven Central repository and the `commons-lang3` dependency:

   ```bash
   mkdir -p ~/gradle-java-app/src/main/java/com/devops
   cd ~/gradle-java-app

   cat << 'EOF' > build.gradle
   plugins {
       id 'application'
   }

   repositories {
       mavenCentral()
   }

   dependencies {
       implementation 'org.apache.commons:commons-lang3:3.14.0'
   }

   application {
       mainClass = 'com.devops.App'
   }

   jar {
       manifest {
           attributes 'Main-Class': 'com.devops.App'
       }
       from {
           configurations.runtimeClasspath.collect { it.isDirectory() ? it : zipTree(it) }
       }
       duplicatesStrategy = DuplicatesStrategy.EXCLUDE
   }
   EOF
   ```

### Part D – Create the Java application

6. Create `App.java`, which uses methods of the external library (`StringUtils`):

   ```bash
   cat << 'EOF' > src/main/java/com/devops/App.java
   package com.devops;

   import org.apache.commons.lang3.StringUtils;

   public class App {
       public static void main(String[] args) {
           String msg = "welcome to devops laboratory - experiment 4 (gradle build automation)";
           System.out.println("=================================================");
           System.out.println("ORIGINAL STRING : " + msg);
           System.out.println("TRANSFORMED (APACHE COMMONS) : " + StringUtils.upperCase(msg));
           System.out.println("REVERSED STRING : " + StringUtils.reverse(msg));
           System.out.println("BUILD STATUS    : SUCCESSFUL EXECUTION VIA GRADLE");
           System.out.println("=================================================");
       }
   }
   EOF
   ```

### Part E – Build and run

7. **Method 1** – run directly with Gradle:

   ```bash
   gradle run
   ```

8. **Method 2** – build the standalone executable (fat) JAR and run it with Java:

   ```bash
   gradle build
   java -jar build/libs/gradle-java-app.jar
   ```

### Part F – Clean up

9. Close the browser terminal tab, remove any custom Security Group rules added (keep Port 22) and stop the instance: **Instance state → Stop instance** (do not Terminate).

## Result

A Gradle project with a simple Java application was created on an EC2 instance. The `commons-lang3` dependency was defined in `build.gradle`, the project was built into an executable JAR, and the program output was verified using `gradle run` and `java -jar`.

---

# Experiment 5: Dockerizing a Flask App

**Write a Dockerfile to containerize a simple Flask application, build a Docker image, run a container, and expose it on a host port using Docker on AWS EC2.**

## Aim

To containerize a simple Python Flask web application using a Dockerfile on an Amazon Linux EC2 instance, build a Docker image, run it as a container, map container port 5000 to host port 80, and verify the output using `curl` and a web browser.

## Tools Required

- AWS EC2 – Amazon Linux 2023 instance
- EC2 Instance Connect (browser terminal)
- Docker Engine
- Python 3.9 (`python:3.9-slim` base image) and Flask 3.0.0
- `curl` and web browser (Chrome / Edge / Firefox)

## Procedure

### Part A – Start the instance and connect

1. Open **AWS Console → EC2 → Instances**. Select the instance, click **Instance state → Start instance** and wait until the Status check shows **3/3 checks passed**.
2. Click the orange **Connect** button, select the **EC2 Instance Connect** tab (User name: `ec2-user`) and click **Connect**. The prompt `[ec2-user@ip-... ~]$` appears.
3. Free-tier instances have only 1 GB RAM, so add **2 GB of swap memory** to avoid freezing during the Docker build, and verify it (look for `Swap: 2.0Gi`):

   ```bash
   sudo dd if=/dev/zero of=/swapfile bs=128M count=16
   sudo chmod 600 /swapfile
   sudo mkswap /swapfile && sudo swapon /swapfile
   free -h
   ```

### Part B – Install Docker

4. Install Docker, start the Docker service, enable it at boot and add `ec2-user` to the `docker` group (single combined command):

   ```bash
   sudo dnf install docker -y && sudo systemctl start docker && sudo systemctl enable docker && sudo usermod -aG docker ec2-user
   ```

5. Verify that Docker is installed and running:

   ```bash
   sudo docker --version
   ```

### Part C – Create the Flask application

6. Create the project folder and move into it:

   ```bash
   mkdir -p ~/flask-docker-app && cd ~/flask-docker-app
   ```

7. Create `app.py` (simple Flask web server):

   ```bash
   cat << 'EOF' > app.py
   from flask import Flask

   app = Flask(__name__)

   @app.route('/')
   def home():
       return '''
       <div style="text-align: center; margin-top: 50px; font-family: Arial, sans-serif;">
           <h1 style="color: #2563eb;">DevOps Laboratory - Experiment 5</h1>
           <h2 style="color: #059669;">Flask Application Containerized Successfully via Docker!</h2>
           <p style="font-size: 18px; color: #475569;">Host Port 80 &rarr; Container Port 5000</p>
       </div>
       '''

   if __name__ == '__main__':
       app.run(host='0.0.0.0', port=5000)
   EOF
   ```

8. Create `requirements.txt` (dependencies):

   ```bash
   cat << 'EOF' > requirements.txt
   Flask==3.0.0
   EOF
   ```

### Part D – Create the Dockerfile

9. Create the `Dockerfile` with minimal container instructions:

   ```bash
   cat << 'EOF' > Dockerfile
   FROM python:3.9-slim
   WORKDIR /app
   COPY requirements.txt .
   RUN pip install --no-cache-dir -r requirements.txt
   COPY app.py .
   EXPOSE 5000
   CMD ["python", "app.py"]
   EOF
   ```

### Part E – Build the image and run the container

10. Build the Docker image and tag it as `flask-app` (takes about 15–20 seconds):

    ```bash
    sudo docker build -t flask-app .
    ```

11. Free port 80 by stopping any host web service and removing any old container:

    ```bash
    sudo systemctl stop httpd nginx 2>/dev/null
    sudo docker stop $(sudo docker ps -q) 2>/dev/null
    sudo docker rm my-flask-app 2>/dev/null
    ```

12. Run the container in detached mode, mapping host port 80 to container port 5000, and verify that it is running:

    ```bash
    sudo docker run -d -p 80:5000 --name my-flask-app flask-app
    sudo docker ps
    ```

### Part F – Verify the output

13. **Terminal verification** – the HTML response is displayed:

    ```bash
    curl http://localhost:80
    ```

14. **Browser verification** – in *AWS Console → EC2 → Security Groups*, check that an Inbound rule **HTTP, port 80, source 0.0.0.0/0** exists (if missing: *Edit inbound rules → Add rule → HTTP → 80 → 0.0.0.0/0 → Save rules*). Then open the following address on the laptop:

    ```text
    http://<YOUR_EC2_PUBLIC_IP>
    ```

### Part G – Clean up

15. Stop and remove the container:

    ```bash
    sudo docker stop my-flask-app && sudo docker rm my-flask-app
    ```

    Then stop the instance: **Instance state → Stop instance** (do not Terminate).

## Result

A Dockerfile was written to containerize a simple Flask application. The Docker image was built, the container was run with host port 80 mapped to container port 5000, and the application output was verified using `curl` and the web browser.

---

# Experiment 6: Docker Container Management

**Manage Docker containers using basic Docker commands (create, start, stop, restart, inspect, logs, and remove) using Docker on AWS EC2.**

## Aim

To understand the life cycle of a Docker container and to manage containers using the Docker commands `create`, `start`, `stop`, `restart`, `inspect`, `logs` and `rm` on an Amazon Linux EC2 instance.

## Tools Required

- AWS EC2 – Amazon Linux 2023 instance
- EC2 Instance Connect (browser terminal)
- Docker Engine
- Nginx Docker image (`nginx`)
- `curl`
- Web browser (Chrome / Edge / Firefox)

## Procedure

### Part A – Start the instance and connect

1. Open **AWS Console → EC2 → Instances**. Select the instance, click **Instance state → Start instance** and wait until the Status check shows **3/3 checks passed**.
2. Click the orange **Connect** button, select the **EC2 Instance Connect** tab (User name: `ec2-user`) and click **Connect**. The prompt `[ec2-user@ip-... ~]$` appears.

### Part B – Install Docker

3. Install Docker, start the Docker service, enable it at boot and add `ec2-user` to the `docker` group (single combined command):

   ```bash
   sudo dnf install docker -y && sudo systemctl start docker && sudo systemctl enable docker && sudo usermod -aG docker ec2-user
   ```

4. Verify that Docker is installed and running:

   ```bash
   sudo docker --version
   ```

### Part C – Container life cycle

5. **Create** a container named `my-web` (host port 8080 → container port 80) without starting it, then list all containers. The status of `my-web` is *Created*:

   ```bash
   sudo docker create --name my-web -p 8080:80 nginx
   sudo docker ps -a
   ```

6. **Start** the container and check that it is running. The status changes to *Up* with the mapping `0.0.0.0:8080->80/tcp`:

   ```bash
   sudo docker start my-web
   sudo docker ps
   ```

7. View the **logs** of the container (Nginx start-up messages):

   ```bash
   sudo docker logs my-web
   ```

8. Send an HTTP request to test the running container (the Nginx welcome page HTML is displayed), then view the logs again. A `GET /` entry with status code `200` is now recorded:

   ```bash
   curl http://localhost:8080
   sudo docker logs my-web
   ```

9. **Restart** the container and check its status (shows *Up 1 second ago*):

   ```bash
   sudo docker restart my-web
   sudo docker ps
   ```

10. **Inspect** the container – full JSON configuration, internal IP address and current state:

    ```bash
    sudo docker inspect my-web
    sudo docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' my-web
    sudo docker inspect --format='{{.State.Status}}' my-web
    ```

11. **Stop** the container and verify. `docker ps` shows an empty list and `docker ps -a` shows `my-web` as *Exited (0)*:

    ```bash
    sudo docker stop my-web
    sudo docker ps
    sudo docker ps -a
    ```

12. **Remove** the stopped container and verify that it is deleted:

    ```bash
    sudo docker rm my-web
    sudo docker ps -a
    ```

### Part D – Clean up

13. Close the browser terminal tab and stop the instance: **AWS Console → EC2 → Instances → select the instance → Instance state → Stop instance** (do not Terminate).

## Result

The life cycle of a Docker container was studied. An Nginx container was created, started, tested, restarted, inspected, stopped and removed using the Docker commands `create`, `start`, `logs`, `restart`, `inspect`, `stop` and `rm` on an AWS EC2 instance.

---

# Experiment 7: Maven with Java

**Create a Maven project with a simple Java application, define dependencies in `pom.xml`, and build the project using Maven commands on AWS EC2.**

## Aim

To create a Java application managed by Apache Maven on an Amazon Linux EC2 instance, declare an external dependency in `pom.xml`, run the Maven lifecycle commands (`validate`, `compile`, `test`, `package`, `clean`) and verify the program output from the terminal.

## Tools Required

- AWS EC2 – Amazon Linux 2023 instance
- EC2 Instance Connect (browser terminal)
- OpenJDK 17 (Amazon Corretto 17)
- Apache Maven
- Apache Commons Lang (`commons-lang3` 3.14.0) from Maven Central
- Web browser (Chrome / Edge / Firefox)

## Procedure

### Part A – Start the instance and connect

1. Open **AWS Console → EC2 → Instances**. Select the instance, click **Instance state → Start instance** and wait until the Status check shows **3/3 checks passed**.
2. Click the orange **Connect** button, select the **EC2 Instance Connect** tab (User name: `ec2-user`) and click **Connect**. The prompt `[ec2-user@ip-... ~]$` appears.

### Part B – Install Java 17 and Maven

3. Install OpenJDK 17 and Apache Maven with one command:

   ```bash
   sudo dnf install java-17-amazon-corretto-devel maven -y
   ```

4. Verify both tools (Amazon Corretto-17 and Apache Maven 3.8.x or higher are displayed):

   ```bash
   java -version && mvn -version
   ```

### Part C – Create the Maven project

5. Create the standard Maven directory structure (`src/main/java` holds the source code):

   ```bash
   mkdir -p ~/maven-java-app/src/main/java/com/devops
   cd ~/maven-java-app
   ```

6. Create `pom.xml` with the `commons-lang3` dependency and the Java 17 compiler properties:

   ```bash
   cat << 'EOF' > pom.xml
   <project xmlns="http://maven.apache.org/POM/4.0.0">
       <modelVersion>4.0.0</modelVersion>
       <groupId>com.devops</groupId>
       <artifactId>maven-java-app</artifactId>
       <version>1.0</version>

       <properties>
           <maven.compiler.source>17</maven.compiler.source>
           <maven.compiler.target>17</maven.compiler.target>
           <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
       </properties>

       <dependencies>
           <dependency>
               <groupId>org.apache.commons</groupId>
               <artifactId>commons-lang3</artifactId>
               <version>3.14.0</version>
           </dependency>
       </dependencies>
   </project>
   EOF
   ```

7. Create `App.java`, which uses `StringUtils` from the external library:

   ```bash
   cat << 'EOF' > src/main/java/com/devops/App.java
   package com.devops;

   import org.apache.commons.lang3.StringUtils;

   public class App {
       public static void main(String[] args) {
           String title = "welcome to devops laboratory - experiment 7 (maven build automation)";
           System.out.println("=================================================");
           System.out.println("ORIGINAL STRING : " + title);
           System.out.println("TRANSFORMED (UPPERCASE) : " + StringUtils.upperCase(title));
           System.out.println("REVERSED STRING : " + StringUtils.reverse(title));
           System.out.println("BUILD STATUS : SUCCESSFUL EXECUTION VIA MAVEN");
           System.out.println("=================================================");
       }
   }
   EOF
   ```

### Part D – Maven lifecycle commands

8. **Validate** the project (checks that `pom.xml` and the project structure are correct – `BUILD SUCCESS`):

   ```bash
   mvn validate
   ```

9. **Compile** the source code. Maven downloads the required plugins from Maven Central, compiles 1 source file and places the classes in `target/classes`:

   ```bash
   mvn compile
   ```

10. Run the unit **tests** (this lab has no test classes, so Maven reports that there are no tests to run):

    ```bash
    mvn test
    ```

11. **Package** the project into a JAR file, `target/maven-java-app-1.0.jar`:

    ```bash
    mvn package
    ```

12. **Execute** the application using Maven. The strings are printed in original, upper-case and reversed forms:

    ```bash
    mvn exec:java -Dexec.mainClass="com.devops.App"
    ```

13. **Clean** the build artifacts (deletes the `target/` folder) and confirm that it is gone:

    ```bash
    mvn clean
    ls target
    ```

### Part E – Clean up

14. Close the browser terminal tab and stop the instance: **AWS Console → EC2 → Instances → select the instance → Instance state → Stop instance** (do not Terminate).

## Result

A Maven project with a simple Java application was created on an EC2 instance. The `commons-lang3` dependency was defined in `pom.xml`, the project was validated, compiled, tested, packaged and cleaned using Maven commands, and the program output was verified.

---

# Experiment 8: Linux Security

**Implement basic Linux security by creating users, managing file permissions, and auditing login activities using AWS EC2.**

## Aim

To configure basic Linux security on an Amazon Linux 2023 EC2 instance by creating an admin user and an intern user in a common group, applying the **Principle of Least Privilege** with `chown` and `chmod` permissions, verifying the access restrictions, and auditing login and `sudo` activity using `who`, `last`, `lastlog` and `journalctl`.

## Tools Required

- AWS EC2 – Amazon Linux 2023 instance
- EC2 Instance Connect (browser terminal)
- Linux commands: `groupadd`, `useradd`, `chpasswd`, `usermod`, `chown`, `chmod`
- Audit commands: `who`, `last`, `lastlog`, `journalctl`
- Web browser (Chrome / Edge / Firefox)

## Procedure

### Part A – Start the instance and connect

1. Open **AWS Console → EC2 → Instances**. Select the instance, click **Instance state → Start instance** and wait until the Status check shows **2/2 checks passed**.
2. Click **Connect**, choose **EC2 Instance Connect** (User name: `ec2-user`) and click **Connect**. Stay logged in as `ec2-user` throughout the experiment.

### Part B – Create the group, users and sudo access

3. Create a shared group `devops_group` and verify it (output similar to `devops_group:x:1001:`):

   ```bash
   sudo groupadd devops_group
   getent group devops_group
   ```

4. Create the admin user `devops_admin` and the intern user `intern_dev` with home folders and the bash shell:

   ```bash
   sudo useradd -m -s /bin/bash devops_admin
   sudo useradd -m -s /bin/bash intern_dev
   ```

5. Set temporary passwords for both users:

   ```bash
   echo "devops_admin:Admin@Secure2026!" | sudo chpasswd
   echo "intern_dev:Intern@Learn2026!" | sudo chpasswd
   ```

6. Add both users to `devops_group`, give sudo rights to `devops_admin` through `/etc/sudoers.d/` and check the group membership:

   ```bash
   sudo usermod -aG devops_group devops_admin
   sudo usermod -aG devops_group intern_dev

   echo "devops_admin ALL=(ALL) ALL" | sudo tee /etc/sudoers.d/devops_admin
   sudo chmod 0440 /etc/sudoers.d/devops_admin

   id devops_admin
   id intern_dev
   ```

### Part C – Secure workspace and file permissions

7. Create the project directory and the confidential configuration file. (Always create the file first and then change the ownership.)

   ```bash
   sudo mkdir -p /opt/devops_project

   sudo bash -c 'cat << "EOF" > /opt/devops_project/database.cfg
   # DATABASE CONNECTION CONFIGURATION (CONFIDENTIAL)
   DB_HOST=10.0.1.50
   DB_PORT=5432
   DB_USER=prod_db_user
   DB_PASSWORD=SuperSecretDatabaseKey2026!
   EOF'
   ```

8. Give ownership of the directory and file to `devops_admin:devops_group` and set permission `770` on the directory:

   ```bash
   sudo chown -R devops_admin:devops_group /opt/devops_project
   sudo chmod 770 /opt/devops_project
   ```

9. Set permission `640` on the configuration file (owner read-write, group read-only, others no access) and check the permissions:

   ```bash
   sudo chmod 640 /opt/devops_project/database.cfg
   sudo ls -ld /opt/devops_project
   sudo ls -l /opt/devops_project/database.cfg
   ```

### Part D – Test the access control

| Test | User | Action | Expected result |
|------|------|--------|-----------------|
| 1 | `ec2-user` (not in group, no sudo) | Read the file | ❌ Permission denied |
| 2 | `intern_dev` (in `devops_group`) | Read the file | ✅ Succeeds |
| 3 | `intern_dev` | Write to the file | ❌ Permission denied (group is read-only) |
| 4 | `nobody` (outside account) | Read the file | ❌ Permission denied ("others" have no access) |

10. **Test 1** – `ec2-user` tries to access the file:

    ```bash
    ls -l /opt/devops_project/database.cfg
    ```

11. **Test 2** – `intern_dev` reads the file:

    ```bash
    sudo -u intern_dev cat /opt/devops_project/database.cfg
    ```

12. **Test 3** – `intern_dev` tries to write to the file:

    ```bash
    sudo -u intern_dev bash -c 'echo "HACKED=TRUE" >> /opt/devops_project/database.cfg'
    ```

13. **Test 4** – the user `nobody` tries to read the file:

    ```bash
    sudo -u nobody cat /opt/devops_project/database.cfg
    ```

### Part E – Login auditing and sudo monitoring

14. Show the users currently logged in:

    ```bash
    who
    ```

15. Show the history of the last 5 logins from the `/var/log/wtmp` log:

    ```bash
    last -n 5
    ```

16. Check the last login of the created accounts (`devops_admin` and `intern_dev` show **Never logged in**):

    ```bash
    lastlog | grep -E "devops_admin|intern_dev|ec2-user"
    ```

17. Run a test administrative command as `devops_admin`. Enter the password `Admin@Secure2026!` when asked (the characters are not displayed). The output is `root`:

    ```bash
    sudo -u devops_admin sudo whoami
    ```

18. Check the `sudo` command in the system audit logs:

    ```bash
    sudo journalctl _COMM=sudo -n 5 --no-pager
    ```

### Part F – Clean up the test accounts

19. Delete the temporary users, group, sudo rule and folder, and confirm that the user no longer exists:

    ```bash
    sudo rm -rf /opt/devops_project
    sudo rm -f /etc/sudoers.d/devops_admin
    sudo userdel -r devops_admin 2>/dev/null || true
    sudo userdel -r intern_dev 2>/dev/null || true
    sudo groupdel devops_group 2>/dev/null || true
    id devops_admin 2>&1
    ```

20. Close the browser terminal tab and stop the instance: **AWS Console → EC2 → Instances → select the instance → Instance state → Stop instance** (do not Terminate).

## Result

Basic Linux security was implemented on an EC2 instance. Users and a group were created, file permissions `770` and `640` were applied and tested, and the login and `sudo` activities were audited using `who`, `last`, `lastlog` and `journalctl`.

---

# Experiment 9: Linux Monitoring Tools

**Monitor system performance and resource utilization using Linux monitoring tools on AWS EC2.**

## Aim

To monitor and analyze CPU, memory, disk I/O and process activity on an Amazon Linux 2023 EC2 instance using `top`, `htop`, `free`, `df`, `iostat` and `vmstat`, and to observe the effect of controlled stress workloads generated with `stress-ng`.

## Tools Required

- AWS EC2 – Amazon Linux 2023 instance (EC2 Instance Connect)
- `top`, `htop`, `free`, `df`, `uptime`, `iostat`, `vmstat`
- `sysstat` and `stress-ng` packages
- Web browser (Chrome / Edge / Firefox)

## Procedure

### Part A – Start the instance and connect

1. Open **AWS Console → EC2 → Instances**. Select the instance, click **Instance state → Start instance** and wait until the Status check shows **2/2 checks passed**.
2. Click **Connect → EC2 Instance Connect** (User name: `ec2-user`) → **Connect**. Open a **second browser tab** and connect again: **Tab 1** is used for monitoring and **Tab 2** for generating load.

### Part B – Install the monitoring and stress tools

3. Install `htop`, `sysstat` (`iostat`) and `stress-ng` in a single command:

   ```bash
   sudo dnf install htop sysstat stress-ng -y
   ```

4. Verify the installation:

   ```bash
   htop --version && iostat -V && stress-ng --version
   ```

### Part C – Baseline performance monitoring

5. Check the uptime and the 1, 5 and 15 minute load averages:

   ```bash
   uptime
   ```

6. View the real-time process summary (CPU states `us`, `sy`, `id`, `wa` and task counts):

   ```bash
   top -b -n 1 | head -n 15
   ```

7. Check the memory and swap usage in human-readable form:

   ```bash
   free -h
   ```

8. Check the disk file-system capacity and the `Use%` of the root partition:

   ```bash
   df -h
   ```

9. Check the disk read/write statistics, 3 samples at 2 second intervals (observe `r/s`, `w/s`, `rkB/s`, `wkB/s` and `%util`):

   ```bash
   iostat -xz 2 3
   ```

10. Sample the virtual memory and CPU behaviour, 5 samples at 1 second interval (observe `r`, `b`, `si`, `so`, `us`, `sy`, `id`, `wa`):

    ```bash
    vmstat 1 5
    ```

### Part D – Stress tests and live observation

11. **CPU test:** in Tab 1 start the interactive monitor, then in Tab 2 run a 20 second CPU stress with 2 workers. The CPU bars in `htop` rise to 100% and fall back to idle when `stress-ng` ends. Press `q` to quit `htop`.

    ```bash
    # Tab 1
    htop

    # Tab 2
    stress-ng --cpu 2 --timeout 20s --metrics-brief
    ```

12. **Memory test:** allocate 512 MB for 20 seconds in Tab 2 and watch `used` increase and `available` decrease in Tab 1:

    ```bash
    # Tab 2
    stress-ng --vm 1 --vm-bytes 512M --timeout 20s --metrics-brief

    # Tab 1
    free -h
    ```

13. **Disk I/O test:** run an I/O workload in Tab 2 and observe the `w/s`, `wkB/s`, `%util` and I/O wait values in Tab 1:

    ```bash
    # Tab 2
    stress-ng --io 2 --timeout 20s --metrics-brief

    # Tab 1
    iostat -x 1 5
    ```

> [!CAUTION]
> Always use `--timeout` with `stress-ng`. An indefinite stress run can freeze a small `t2/t3.micro` instance.

### Part E – Automate a system health audit

14. Create the health-check script `sys_health.sh`:

    ```bash
    cat << 'EOF' > ~/sys_health.sh
    #!/bin/bash
    echo "===== LINUX EC2 SYSTEM HEALTH AUDIT REPORT ====="
    echo " Date: $(date)"
    echo "[1] UPTIME & LOAD AVERAGE:"; uptime
    echo "[2] MEMORY UTILIZATION (RAM):"; free -h
    echo "[3] DISK FILE SYSTEM USAGE:"; df -h / | awk 'NR==1 || NR==2 {print $0}'
    echo "[4] TOP 5 PROCESSES BY CPU:"
    ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%cpu | head -n 6
    echo "[5] TOP 5 PROCESSES BY MEMORY:"
    ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%mem | head -n 6
    echo "===== END OF REPORT ====="
    EOF
    ```

15. Give execute permission and run the script; it prints a consolidated report of load, memory, disk and the top resource-consuming processes:

    ```bash
    chmod +x ~/sys_health.sh
    ~/sys_health.sh
    ```

### Part F – Clean up

16. Remove the script and stop any leftover stress processes:

    ```bash
    rm -f ~/sys_health.sh
    sudo pkill -f stress-ng 2>/dev/null || true
    echo 'Cleanup complete!'
    ```

17. Close the browser tabs and stop the instance: **AWS Console → EC2 → Instances → select the instance → Instance state → Stop instance** (do not Terminate).

## Result

The CPU, memory, disk I/O and process activity of an EC2 instance were monitored using `top`, `htop`, `free`, `df`, `iostat` and `vmstat`. Controlled CPU, memory and disk loads were generated with `stress-ng`, the resource spikes and recovery were observed, and a health-audit script was executed.

---

# Experiment 10: Linux Log Monitoring

**Perform log monitoring and basic security analysis using Linux system logs on AWS EC2.**

## Aim

To examine and analyze Linux system and security logs on an Amazon Linux 2023 EC2 instance using `journalctl`, `grep` and `awk`, to inject simulated application and failed-login events with the `logger` utility, and to build a script that detects suspicious activity.

## Tools Required

- AWS EC2 – Amazon Linux 2023 instance (EC2 Instance Connect)
- `systemd-journald`, `journalctl` and `logger`
- `grep`, `awk`, `sed` and Bash scripting
- Web browser (Chrome / Edge / Firefox)

## Procedure

### Part A – Start the instance and connect

1. Open **AWS Console → EC2 → Instances**. Select the instance, click **Instance state → Start instance** and wait until the Status check shows **2/2 checks passed**.
2. Click **Connect → EC2 Instance Connect** (User name: `ec2-user`) → **Connect**. The prompt `[ec2-user@ip-... ~]$` appears.

### Part B – Explore system logs with `journalctl`

3. View the last 15 messages of the current boot (`--no-pager` avoids the `less` pager):

   ```bash
   sudo journalctl -b -n 15 --no-pager
   ```

4. Filter by **priority** to show only warnings and errors:

   ```bash
   sudo journalctl -p warning..err -n 10 --no-pager
   ```

5. Filter by **time window** (events of the last 30 minutes):

   ```bash
   sudo journalctl --since "30 minutes ago" -n 10 --no-pager
   ```

6. Filter by **service unit** (OpenSSH daemon):

   ```bash
   sudo journalctl -u sshd -n 10 --no-pager
   ```

### Part C – Inject custom application and security events

7. Inject an informational and a warning application event with `logger`:

   ```bash
   logger -t DEVOPS_APP -p user.info "Application health check passed on port 8080."
   logger -t DEVOPS_APP -p user.warning "Database latency exceeded 250ms threshold."
   ```

8. Inject simulated failed-login attempts and a port-scan alert:

   ```bash
   logger -t AUTH_MONITOR -p auth.alert "FAILED LOGIN ATTEMPT: User root from IP 192.168.1.105"
   logger -t AUTH_MONITOR -p auth.alert "FAILED LOGIN ATTEMPT: User admin from IP 192.168.1.105"
   logger -t AUTH_MONITOR -p auth.alert "FAILED LOGIN ATTEMPT: User devops from IP 192.168.1.105"
   logger -t SEC_FIREWALL -p user.crit "SUSPICIOUS PORT SCAN DETECTED: IP 10.0.4.88"
   ```

9. Query the injected events using the tag filter:

   ```bash
   sudo journalctl -t AUTH_MONITOR --no-pager
   sudo journalctl -t SEC_FIREWALL --no-pager
   ```

### Part D – Security auditing and pattern matching

10. Run a `sudo` command and inspect its permanent audit record (user, TTY, working directory, target user and command):

    ```bash
    sudo id
    sudo journalctl _COMM=sudo -n 5 --no-pager
    ```

11. Extract the failed-login incidents from the journal using `grep` and `awk`:

    ```bash
    sudo journalctl -b --no-pager | grep "FAILED LOGIN" | awk '{print $5, $6, $7, $8, $9, $10}'
    ```

> [!TIP]
> Use `journalctl -f` to follow logs live and press `Ctrl + C` to return to the prompt.

### Part E – Automate the security log audit

12. Create the security audit script `sec_audit.sh`:

    ```bash
    cat << 'EOF' > ~/sec_audit.sh
    #!/bin/bash
    echo "===== AWS EC2 LINUX SECURITY LOG AUDIT REPORT ====="
    echo " Generated on: $(date)"
    echo "[1] RECENT SYSTEM ERRORS & CRITICAL WARNINGS:"
    sudo journalctl -p 0..3 -n 5 --no-pager --output=short
    echo "[2] RECENT SUDO ACTIVITY:"
    sudo journalctl _COMM=sudo -n 5 --no-pager --output=short
    echo "[3] FAILED LOGIN DETECTION:"
    FAILED_COUNT=$(sudo journalctl -b --no-pager | grep -c "FAILED LOGIN" || true)
    echo " Total Failed Login Attempts: $FAILED_COUNT"
    sudo journalctl -b --no-pager | grep "FAILED LOGIN" | tail -n 3
    echo "[4] ACTIVE SSH CONNECTIONS:"; who
    echo "===== END OF SECURITY REPORT ====="
    EOF
    ```

13. Grant execute permission and run the script; it prints a structured report of recent errors, `sudo` activity, failed-login count and active sessions:

    ```bash
    chmod +x ~/sec_audit.sh
    ~/sec_audit.sh
    ```

### Part F – Clean up

14. Remove the script and stop the instance: **AWS Console → EC2 → Instances → select the instance → Instance state → Stop instance** (do not Terminate).

    ```bash
    rm -f ~/sec_audit.sh
    echo 'Security audit cleanup complete!'
    ```

## Result

The Linux system logs of an EC2 instance were examined with `journalctl` using boot, priority, time and service filters. Simulated failed-login and port-scan events were injected with `logger`, extracted using `grep` and `awk`, and an automated script generated a security incident report.
