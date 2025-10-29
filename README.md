# PMCK Health News Brief

This is a web application that provides a curated feed of health-related news. It uses the Google Gemini API to find and summarize recent articles, and it leverages Supabase for caching to improve performance.

## Features

- **Categorized News:** View news from three distinct categories: PMCK, Asia, and Global.
- **AI-Powered Summaries:** Each article includes an AI-generated key takeaway and five summary bullet points.
- **AI-Generated Illustrations:** Every news card features a unique cartoon illustration related to the article's content.
- **Supabase Caching:** Fetched articles are stored in a Supabase database to provide instant loading for subsequent visits.
- **Date Filtering:** Users can filter articles by year and month.
- **Responsive Design:** A clean, responsive interface built with Tailwind CSS.
- **Zero-Build Setup:** Runs directly in the browser using ES Modules and a Tailwind CSS CDN, no build step required.

## Local Development Setup

### 1. Prerequisites
- A code editor like [VS Code](https://code.visualstudio.com/)
- A local web server to serve the files. You can use the "Live Server" extension in VS Code, or Python's built-in server.

### 2. Running the Application
1.  **Clone or download the project files.**
2.  **Run the SQL script:** Before running the app, you must set up your database table. Go to your Supabase project's SQL Editor, paste the contents of the script found in `components/SqlSetupInstructions.tsx`, and run it.
3.  **Start your local server.** For example, if you have Python 3:
    ```bash
    python -m http.server
    ```
4.  Open your browser and navigate to the local URL provided (usually `http://localhost:8000`). The app will load directly.

**Note:** The Google Gemini API key is expected to be available in the environment where this application is run. You do not need to configure it locally.

## Deployment to Netlify

This project can be deployed as a static site to Netlify.

### 1. Push to GitHub
Ensure all your latest changes are pushed to your GitHub repository.

### 2. Netlify Configuration
1.  Log in to your Netlify account and select **"Add new site" > "Import an existing project"**.
2.  Connect to your GitHub account and select the repository.
3.  **Configure the build settings:**
    - **Leave the build command blank.**
    - **Set the publish directory to:** `.` (the root of the repository).
4.  Click **"Deploy site"**. Netlify will deploy your static application.