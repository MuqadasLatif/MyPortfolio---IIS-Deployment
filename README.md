# My Portfolio --- IIS Deployment

<p align="center">
<strong>Automated Static HTML & CSS Deployment with GitHub, Jenkins & IIS</strong>
</p>
<p align="center">
A CI/CD implementation for deploying my portfolio website to Microsoft IIS on Windows.
</p>
<p align="center">
<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
<img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
<img src="https://img.shields.io/badge/Git-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
<img src="https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?style=for-the-badge&logo=jenkins&logoColor=white" alt="Jenkins">
<img src="https://img.shields.io/badge/IIS-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="IIS">
</p>

---

## 📌 Project Overview

This project demonstrates a **CI/CD workflow for my static HTML + CSS portfolio website**, hosted with **Microsoft IIS** and deployed through **Jenkins**.

The source code is maintained in GitHub. Jenkins takes the latest code from the `main` branch and copies the website files into the IIS deployment directory. IIS then serves the files directly.

| Property | Configuration |
|---|---|
| Project | My Portfolio --- IIS Deployment |
| Application | Static HTML + CSS |
| Source Control | Git + GitHub |
| CI/CD | Jenkins |
| Web Server | Microsoft IIS |
| IIS Site | `Static-Website-Portfolio` |
| Application Pool | `Static-Website-Portfolio` |
| HTTP Port | `8082` |
| Branch | `main` |
| License | MIT |

## ✨ Key Features

- Static HTML5 and CSS3 portfolio
- Git and GitHub version control
- Jenkins CI/CD automation
- Automated file deployment to IIS
- No build step or application runtime required

---

## 🏗️ Architecture

```text
Developer
    │  git add / commit / push
    ▼
GitHub Repository
    │  Jenkins retrieves latest code
    ▼
Jenkins Pipeline
    │  copy files
    ▼
IIS Deployment Directory
    │
    ▼
Microsoft IIS (HTTP :8082)
    │
    ▼
End User Browser
```

---

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Website structure and content |
| CSS3 | Presentation and layout |
| Git | Version control |
| GitHub | Source repository |
| Jenkins | CI/CD automation |
| Microsoft IIS | Static web server |
| Windows | Hosting environment |

## 📁 Project Structure

```text
MyPortfolio---IIS-Deployment/
│
├── .gitignore
├── index.html
├── style.css
├── Jenkinsfile
├── LICENSE
└── README.md
```

| File | Purpose |
|---|---|
| `index.html` | Main HTML document |
| `style.css` | Website styling |
| `Jenkinsfile` | Jenkins CI/CD pipeline |
| `.gitignore` | Files excluded from Git |
| `README.md` | Project documentation |
| `LICENSE` | MIT license |

---

## 🚀 Local Development

Clone the repository (access is required while it is private):

```powershell
git clone https://github.com/MuqadasLatif/MyPortfolio---IIS-Deployment.git
```

Open `index.html` in a browser and check that the CSS is applied.

---

## 🖥️ IIS Configuration

| Setting | Value |
|---|---|
| Site Name | `Static-Website-Portfolio` |
| Physical Path | `C:\inetpub\MyPortfolio` |
| Type | HTTP |
| IP Address | All Unassigned |
| Port | `8082` |
| Host Name | None |

### Application Pool

| Setting | Value |
|---|---|
| Name | `Static-Website-Portfolio` |
| .NET CLR Version | `No Managed Code` |
| Managed Pipeline | `Integrated` |

`No Managed Code` is used because IIS only serves static files.

Website URL: `http://localhost:8082`

---

## 🔄 Jenkins CI/CD

The pipeline is defined in [`Jenkinsfile`](Jenkinsfile).

```text
Checkout and Update Code
          │
          ▼
Deploy Website Files
          │
          ▼
IIS Deployment Directory
```

- **Checkout:** gets the latest code from GitHub (`checkout scm`).
- **Deploy:** copies new or changed files from the Jenkins workspace to `C:\inetpub\MyPortfolio`.

There is no build stage because HTML and CSS do not need compilation. The job is started manually with **Build Now**.

---

## 🔑 Adding GitHub Credentials (Private Repository)

1. **Create a token:** on GitHub, click your profile photo → **Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token (classic)**. Name it, set an expiry, tick the `repo` scope, generate it and copy it (shown only once).
2. **Add it to Jenkins:** **Manage Jenkins → Credentials → System → Global credentials (unrestricted) → Add Credentials**. Kind: **Username with password**. Username: your GitHub username. Password: the token. ID: `github-pat`. Click **Create**.
3. **Use it in the job:** open `MyPortfolio-deploy` → **Configure → Pipeline → Pipeline script from SCM → Git**. Keep the repository URL, select `github-pat` under **Credentials**, check the branch is `*/main`, and click **Save**.
4. **Test:** click **Build Now** and check that **Console Output** ends with `SUCCESS`.

> The token works like a password. Do not share it or put it in the code.

---

## 🧪 End-to-End CI/CD Test

1. Edit `index.html` or `style.css`.
2. Push the change:

```powershell
git status
git add .
git commit -m "Update portfolio website"
git push
```

3. In Jenkins, click **Build Now**.
4. Refresh `http://localhost:8082` and verify the change.

---

## 🛠️ Troubleshooting

| Error | Cause | Solution |
|---|---|---|
| Website layout looks broken (CSS not applied) | Stylesheet not applied or old copy cached | Restart the site in IIS Manager, then press **Ctrl + Shift + R** |

---

## 🔐 Security Practices

- Do not commit passwords, API keys, tokens, or private keys.
- Store GitHub access in Jenkins Credentials.
- Restrict write permissions on the IIS deployment directory.
- Review Jenkins service-account permissions.

---

## 👩‍💻 Author

**Muqadas Latif**
[GitHub](https://github.com/MuqadasLatif) · [LinkedIn](https://linkedin.com/in/muqadas-latif-data-scientist)

## 📄 License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
