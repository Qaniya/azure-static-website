# Azure Static Website

A simple HTML and CSS website hosted with the static website feature of Azure Storage. This project demonstrates the core steps for configuring an Azure Storage account, publishing website files to the `$web` container, and accessing the site through its Azure endpoint.

## Overview

The site is built with plain HTML and CSS and does not require a build tool or application server. It can be opened locally in a browser or deployed to an Azure Storage account configured for static website hosting.

## Features

- Static website built with HTML5 and CSS3
- Azure Storage static website hosting
- `index.html` as the home page
- `404.html` as the custom error page
- Website files served from the `$web` container

## Technology

- HTML5
- CSS3
- Microsoft Azure Storage static website hosting

## Project structure

```text
azure-static-website/
├── index.html
├── style.css
├── 404.html
├── Screenshots/
│   ├── Storage Account.PNG
│   ├── static enable.PNG
│   ├── static WEB.PNG
│   ├── Web Files.PNG
│   └── Live Web.PNG
└── README.md
```

## Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Qaniya/azure-static-website.git
   ```

2. Change to the project directory:

   ```bash
   cd azure-static-website
   ```

3. Open `index.html` in a web browser. No installation or build step is required.

## Deploy to Azure Storage

### Prerequisites

- An Azure account with an active subscription
- Permission to create and configure Azure resources
- The project files from this repository

### 1. Create a storage account

In the [Azure portal](https://portal.azure.com/), create a Storage account. For static website hosting, use a supported general-purpose v2 (StorageV2) account.

### 2. Enable static website hosting

In the storage account, open **Data management > Static website**, enable the feature, and set:

- **Index document name:** `index.html`
- **Error document path:** `404.html`

Save the configuration. Azure will create the `$web` container and display the primary web endpoint.

### 3. Upload the site files

Upload `index.html`, `style.css`, and `404.html` to the root of the `$web` container. Keep the files together and preserve their names and letter casing so that the page can load its stylesheet and error page correctly.

### 4. Verify the deployment

Open the primary web endpoint shown on the **Static website** page in a browser. Confirm that the home page and its styling load as expected.

## Live site and screenshots

The live website endpoint is assigned by Azure when static website hosting is enabled. Add the endpoint here after deployment:

> **Live site:** _Add the Azure primary web endpoint_

Deployment screenshots are available in the [`Screenshots/`](Screenshots/) directory.

## Troubleshooting

If the site does not load or appears unstyled, check that:

- Static website hosting is enabled on the storage account.
- `index.html` is configured as the index document.
- The website files are uploaded to the root of the `$web` container.
- File names and casing match the configured names and references in the HTML.
- You are opening the primary **web** endpoint, not the Blob service endpoint.

## What this project demonstrates

- Creating and configuring an Azure Storage account
- Enabling static website hosting
- Publishing website files through the `$web` container
- Using the Azure-provided website endpoint

## Contributing

Suggestions and improvements are welcome. To contribute, fork the repository, create a feature branch, make your changes, and open a pull request.

```bash
git checkout -b feature/my-improvement
# Make and test your changes
git add .
git commit -m "Describe the improvement"
git push origin feature/my-improvement
```

## License

No license file is currently included in this repository. Unless a license is added, all rights remain with the repository owner; please contact the owner before reusing or distributing the project.
