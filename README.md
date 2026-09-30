☁️ Azure Static Website Deployment
A beginner-level Azure Fundamentals project demonstrating how to deploy and host a static HTML/CSS website using Azure Storage Static Website.

📖 Description
This project demonstrates the deployment of a simple static website using Microsoft Azure Storage.
The website was created using HTML and CSS and hosted through an Azure Storage Account using the Static Website feature.
The project was built as a hands-on exercise to practice basic Azure resource creation, Storage Account configuration, static website hosting, and file deployment through the Azure Portal.

📸 Screenshots / Demo
Azure Storage Account
Static Website Configuration
Static Website Endpoint
Website Files
Live Website
 
🌐 Live Demo
Azure Static Website:
Add your Azure Static Website URL here
📂 Source Code
GitHub Repository:
Add your GitHub Repository URL here

✨ Features
•	Simple responsive static website
•	HTML-based website structure
•	CSS-based styling
•	Azure Storage Account hosting
•	Azure Static Website configuration
•	$web container for website files
•	Custom 404.html error page
•	Public Azure website endpoint

🛠️ Tech Stack
Frontend
•	HTML5
•	CSS3
Cloud
•	Microsoft Azure
•	Azure Storage Account
•	Azure Static Website
Management
•	Azure Portal

📋 Prerequisites
Before starting this project, you need:
•	A Microsoft Azure account
•	An active Azure subscription
•	A web browser
•	Basic knowledge of HTML and CSS
•	A code editor such as VS Code

⚙️ Installation
1. Clone the Repository
git clone https://github.com/your-username/azure-static-website.git
2. Navigate to the Project
cd azure-static-website
3. Open the Website
Open:
index.html
in your web browser to test the website locally.

☁️ Azure Deployment
Step 1 — Create Resource Group
Create a Resource Group from the Azure Portal.
Step 2 — Create Storage Account
Create an Azure Storage Account inside the Resource Group.
Step 3 — Enable Static Website
Open:
Storage Account
      ↓
Data Management
      ↓
Static Website
Enable Static Website hosting.
Configure:
Index document: index.html
Error document: 404.html
Step 4 — Upload Website Files
Upload the following files to the $web container:
$web/
│
├── index.html
├── style.css
└── 404.html
Step 5 — Open Website
Copy the Primary Web Endpoint from the Static Website configuration and open it in a browser.

🚀 Usage
Local Usage
Open index.html in a browser to view the website locally.
Azure Usage
After deployment, access the website using the Azure Static Website endpoint.
User Browser
     ↓
Azure Web Endpoint
     ↓
Azure Storage Account
     ↓
$web Container
     ↓
Website Files

📁 Project Structure
azure-static-website/
│
├── index.html
├── style.css
├── 404.html
│
├── Screenshots/
│   ├── Storage Account.PNG
│   ├── static enable.PNG
│   ├── static WEB.PNG
│   ├── Web Files.PNG
│   └── Live Web.PNG
│
└── README.md

🏗️ Architecture
                 ┌─────────────────┐
                 │      User       │
                 │     Browser     │
                 └────────┬────────┘
                          │
                          ▼
                 ┌─────────────────┐
                 │ Azure Storage   │
                 │    Account      │
                 └────────┬────────┘
                          │
                          ▼
                 ┌─────────────────┐
                 │ Static Website  │
                 │      $web       │
                 └────────┬────────┘
                          │
              ┌───────────┼───────────┐
              ▼           ▼           ▼
         index.html   style.css   404.html

⚠️ Challenges
During the deployment, the website was initially not accessible.
The issue was related to the Static Website configuration and website file placement.
Solution
I verified:
•	Static Website hosting was enabled
•	index.html was configured as the index document
•	404.html was configured as the error document
•	Required files were uploaded to the $web container
After correcting the configuration, the website became accessible through the Azure endpoint.

📚 What I Learned
•	Creating an Azure Resource Group
•	Creating an Azure Storage Account
•	Configuring Static Website hosting
•	Uploading files to the $web container
•	Configuring index and error documents
•	Accessing the Azure Static Website endpoint
•	Managing Azure resources through Azure Portal

🤝 Contributing
This is a personal learning project, but suggestions and improvements are welcome.
If you would like to contribute:
1.	Fork the repository
2.	Create a new branch
3.	Make your changes
4.	Commit your changes
5.	Create a Pull Request
Example:
git checkout -b feature/improvement
git add .
git commit -m "Improve website"
git push origin feature/improvement

📄 License
This project is available for educational and learning purposes.
If you reuse the project, please provide appropriate credit to the original author.

