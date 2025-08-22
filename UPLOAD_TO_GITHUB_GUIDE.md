# How to Upload Your WPM Project to GitHub

Since Git installation is in progress, here's a step-by-step guide to upload your project files to the GitHub repository manually.

## Method 1: Using GitHub Web Interface (Easiest)

1. **Go to your GitHub repository**: https://github.com/NAVADEEPKOMMINENI/WPM-PROJECT-TEAM

2. **Upload files via web interface**:
   - Click "uploading an existing file" or "Add file" → "Upload files"
   - Drag and drop all your project files and folders
   - Or click "choose your files" and select all files

3. **Files to upload** (all files in your current directory):
   ```
   ├── README.md (already created)
   ├── .gitignore (already created)
   ├── app.js
   ├── package.json
   ├── package-lock.json
   ├── bin/www
   ├── routes/index.js
   ├── routes/users.js
   ├── views/layout.jade
   ├── views/index.jade
   ├── views/error.jade
   ├── public/stylesheets/style.css
   ├── public/stylesheets/bootstrap.min.css
   ├── public/javascripts/bootstrap.min.js
   ├── public/images/ (entire folder)
   ├── app-server/ (entire folder with all subfolders)
   ├── webfonts/ (entire folder with all font files)
   └── team project/ (entire folder)
   ```

4. **Commit the files**:
   - Add commit message: "Initial commit - Pro Meal Cloud Kitchen project"
   - Click "Commit changes"

## Method 2: Using Git Commands (After installation completes)

Once Git installation is complete, restart your terminal/PowerShell and run:

```bash
# Navigate to your project directory
cd "c:/23eg106b23/wpm project"

# Initialize Git repository
git init

# Configure Git (replace with your details)
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit - Pro Meal Cloud Kitchen project"

# Add remote repository
git remote add origin https://github.com/NAVADEEPKOMMINENI/WPM-PROJECT-TEAM.git

# Push to GitHub
git branch -M main
git push -u origin main
```

## Method 3: Using GitHub Desktop (Alternative)

1. Download and install GitHub Desktop
2. Clone the empty repository
3. Copy all your project files to the cloned folder
4. Commit and push using GitHub Desktop interface

## Important Notes

- The README.md and .gitignore files have been created for you
- Make sure to upload ALL folders and files to maintain the project structure
- The repository will be publicly accessible once uploaded
- After uploading, your project will be available at: https://github.com/NAVADEEPKOMMINENI/WPM-PROJECT-TEAM

## Project Structure Summary

Your WPM Project (Pro Meal Cloud Kitchen) includes:
- Node.js/Express web application
- Bootstrap frontend framework
- Jade templating engine
- Font Awesome icons
- Complete project documentation

Choose the method that works best for you!
