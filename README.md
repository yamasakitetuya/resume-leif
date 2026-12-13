# Azure Resume Website Starter

A responsive, single-page resume and portfolio website with **no build tools or dependencies**.

## Preview locally

Open `index.html` in a browser, or run:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Customize before publishing

This is SAMPLE CONTENT, not a verified resume. Make sure every claim is accurate and public-safe.

1. Replace **Your Name**, **YN**, and the sample job title in `index.html` (including `<title>`).
2. Replace `your.email@example.com` (both the visible text and every `mailto:` target).
3. Replace the sample GitHub / LinkedIn URLs with your real profile links or remove them.
4. Edit the job dates, positions, responsibilities, degree, and projects to match your actual career.
5. Remove the **SAMPLE PROFILE** badge and the sample-copy notes only once your content is final.
6. Optionally replace the `YN` avatar with an image you are authorized to publish.
7. Do **not** include employer-confidential data, internal system details, access information, or personally sensitive details.

## Deploy to Azure Static Web Apps via Portal

1. Create a GitHub repository, e.g. `resume-website`, and upload these files to its root directory.
2. In https://portal.azure.com select **Create a resource > Static Web Apps > Create**.
3. Select an Azure subscription and resource group. Set **Plan type = Free**.
4. Set Source = **GitHub** and authorize the repository. Select your repository and branch (`main`).
5. Under Build Details choose **Custom**, with:
   - **App location:** `/`
   - **API location:** (blank)
   - **Output location:** (blank)
6. Create the resource. Azure configures a GitHub Actions deployment workflow in your repo. Check **Actions** for success.
7. Open the default `*.azurestaticapps.net` URL provided by Azure.

If the portal-generated workflow has a build issue, inspect the workflow under `.github/workflows/` and ensure that `app_location: "/"`, `api_location: ""` and `output_location: ""` are configured. This project has no framework build step.

**Important:** `staticwebapp.config.json` is included at the repository root alongside `index.html`.

Docs: https://learn.microsoft.com/en-us/azure/static-web-apps/get-started-portal

## Repository layout

```
resume-website/
├── index.html
├── styles.css
├── script.js
├── staticwebapp.config.json
└── README.md
```
