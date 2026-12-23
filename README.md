# 🚀 AutoPull CI | Jenkins + GitHub Automated Integration
## 🌟 Project Overview

**AutoPull CI** demonstrates Continuous Integration (CI) by integrating Jenkins with GitHub using the Poll SCM trigger.

Jenkins automatically monitors the GitHub repository every 2 minutes. Whenever a developer pushes a new commit, Jenkins detects the changes, triggers a new build, and updates its workspace automatically.

### ✨ Key Features

- 🔄 Automated GitHub repository monitoring.
- ⚡ Automatic Jenkins build triggering.
- ⏱️ Poll SCM configured for every 2 minutes.
- 📦 Automatic workspace synchronization.
- 🗑️ Automatic detection of deleted files.
- 📊 Build execution monitoring through Jenkins.

---

## 🏗️ Architecture Diagram

### Jenkins + GitHub Poll SCM Architecture

<img width="1344" height="756" alt="Gemini_Generated_Image_de35ea38eb052fe1" src="https://github.com/user-attachments/assets/bb2fc24d-d93b-44b2-a533-ae1fe13ab894" />


### 🔄 Execution Flow

| Step | Component        | Action                            |
| ---- | ---------------- | --------------------------------- |
| 01   | Developer        | Pushes code to GitHub             |
| 02   | GitHub           | Stores repository changes         |
| 03   | Jenkins Poll SCM | Checks repository every 2 minutes |
| 04   | Git Plugin       | Detects new commits               |
| 05   | Jenkins          | Automatically triggers build      |
| 06   | Workspace        | Synchronizes latest source code   |
| 07   | Shell            | Executes build commands           |
| 08   | Jenkins          | Displays build results            |

---

## 🛠️ Technologies & Tools

\<p>
&#x20; \<img src="[https://skillicons.dev/icons?i=jenkins,git,github,linux,bash](https://skillicons.dev/icons?i=jenkins,git,github,linux,bash)"/>
\</p>

| Technology      | Description                 |
| --------------- | --------------------------- |
| Jenkins 2.580.3 | CI automation server        |
| Git             | Version control             |
| GitHub          | Remote repository           |
| Poll SCM        | Repository change detection |
| Linux           | Server operating system     |
| Shell Script    | Build execution             |

---

## 📋 Prerequisites

- Running Jenkins server.
- Git installed on Jenkins server.
- Jenkins Git plugin.
- GitHub repository.
- Jenkins administrator access.

---

## ⚙️ Implementation & Configuration

### 1️⃣ Create Jenkins Admin User

Configure the initial administrator account after Jenkins installation.



### 2️⃣ Create a Freestyle Project

1. Open Jenkins Dashboard.
2. Click **New Item**.
3. Enter `GitHub-PollSCM-Project`.
4. Select **Freestyle project**.
5. Click OK.



### 3️⃣ Configure GitHub Repository

Under **Source Code Management**, select Git.

**Repository URL:**

```text
https://github.com/Onkar-CloudOps/cloudfront-alb-ec2-webapp.git
```

**Branch Specification:**

```text
*/master
```

Configure GitHub credentials if the repository is private.



### 4️⃣ Configure Poll SCM

Under **Build Triggers**, enable Poll SCM.

**Schedule:**

```bash
*/2 * * * *
```

This checks the repository every 2 minutes.

**Recommended alternative:**

```bash
H/2 * * * *
```

The `H` syntax helps distribute polling across Jenkins.



### 5️⃣ Configure Build Execution

Under **Build Steps**, select Execute Shell.

```bash
echo "Starting Jenkins CI Build"

echo "Listing workspace files"

ls -l

echo "Build Completed Successfully"
```

Click Save.

---

## 📸 Project Execution & Screenshots

### ✅ Successful Jenkins Builds



### 🧪 Practical Test: Automatic File Deletion

**Objective:** Verify whether Jenkins synchronizes deleted files from GitHub.

**Before deletion:**



**Delete the file from GitHub:**

File name: `it-company-website.html`



**After Jenkins detects the commit:**



**Build #4 Result:**



\<details>
\<summary>🎯 Expected Results\</summary>

- Jenkins detects the new commit.
- Automatic build is triggered.
- Workspace reflects the latest repository state.
- Deleted file is no longer present.
- Jenkins build completes successfully.

\</details>

---

## 📊 Project Summary

| Parameter        | Result                   |
| ---------------- | ------------------------ |
| CI Server        | Jenkins                  |
| Integration      | GitHub                   |
| Trigger          | Poll SCM                 |
| Polling Interval | 2 Minutes                |
| Job Type         | Freestyle                |
| Build Status     | Successful               |
| Testing          | File deletion validation |

---

## 🔐 Security Best Practices

- 🔒 Restrict Jenkins port 8080 to trusted IP addresses.
- 🔑 Use Jenkins Credentials Manager for GitHub authentication.
- 🌐 Enable HTTPS for Jenkins.
- 🛡️ Configure appropriate user permissions.
- 🚫 Never expose passwords, tokens, or private keys.
- 🔄 Regularly update Jenkins and plugins.

---

## 📚 What I Learned

Through this hands-on project, I gained practical experience in:

- Jenkins and GitHub integration.
- Configuring Freestyle CI jobs.
- Automating builds using Poll SCM.
- Git repository monitoring.
- Jenkins workspace synchronization.
- Handling file deletion through Git checkout.
- Troubleshooting CI pipeline execution.

---

## Creating the First Jenkins Admin User

<img width="1028" height="615" alt="Screenshot 2026-12-23 200656" src="https://github.com/user-attachments/assets/e2aed5e7-b163-4c99-b65d-e5561778b8e0" />

## Jenkins Dashboard After Initial Setup

<img width="1358" height="676" alt="Screenshot 2026-12-23 200730" src="https://github.com/user-attachments/assets/c66ff56c-fae2-4079-abe8-eb4cccfe8dcc" />

## Connecting the Job to the GitHub Repository

<img width="1352" height="685" alt="Screenshot 2026-12-23 204629" src="https://github.com/user-attachments/assets/c9ec5205-91f8-423e-905c-0ce88fc4ccb4" />

## Configuring the Poll SCM Trigger

<img width="890" height="461" alt="Screenshot 2026-12-23 204659" src="https://github.com/user-attachments/assets/655069f8-5488-413e-b671-201fe24ac74b" />

## Successful Builds of the Poll SCM Project

<img width="942" height="473" alt="Screenshot 2026-12-23 204715" src="https://github.com/user-attachments/assets/3cf41894-ee3d-4ab7-9f8d-3bd7759c338c" />

## Jenkins Workspace Before File Deletion

<img width="880" height="445" alt="Screenshot 2026-12-23 204738" src="https://github.com/user-attachments/assets/4c75b6bd-d0d2-46cd-a12c-f92d07821876" />

## Deleting a File from the GitHub Repository

<img width="1344" height="692" alt="Screenshot 2026-12-23 204830" src="https://github.com/user-attachments/assets/e65caa85-369e-4c8f-b2fd-90fa4df32ace" />

## Workspace Updated After the Deletion

<img width="896" height="532" alt="Screenshot 2026-12-23 205111" src="https://github.com/user-attachments/assets/a23c875d-8761-423f-8524-b32cb3111b94" />

## Build #4 Completed After the Repository Change

<img width="1362" height="678" alt="Screenshot 2026-12-23 205122" src="https://github.com/user-attachments/assets/1cb04d83-bc6e-455d-9471-f07df8d50051" />

## 👨‍💻 Author

**Onkar Borse**

AWS | DevOps | Cloud Engineer








