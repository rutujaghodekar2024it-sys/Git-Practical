# Git-Practical 1 
Create a Git repository, make three commits with different file modifications, and display the commit history. 
git --version

# Create Git repository
mkdir Git-Three-commits
cd Git-Three-commits
git init

# Set Git username and email
git config user.name "Rutuja Ghodekar"
git config user.email "rutujaghodekar2024.it@mmcoe.edu.in"

# First commit: Create README.md
Set-Content README.md "Git Practical"
git add README.md
git commit -m "First commit - create README"

# Second commit: Create student.txt
Set-Content student.txt "Student Name: Rutuja"
git add student.txt
git commit -m "Second commit - add student details"

# Third commit: Modify README.md
Add-Content README.md "This practical demonstrates three Git commits."
git add README.md
git commit -m "Third commit - update README"

# Display commit history
git log --oneline
git branch -M main
git remote add origin https://github.com/rutujaghodekar2024it-sys/Git-Three-Practical.git
git remote -v
Push the repository using PAT
git -c credential.helper= -c credential.username=rutujaghodekar2024it-sys push -u origin main
git status


# Git-Practical 2
Create a GitHub repository, connect it with a local repository, push local changes, clone the repository, and pull the latest changes.

# Configure Git username and email
git config --global user.name "rutujaghodekar2024it-sys"
git config --global user.email "YOUR-COLLEGE-EMAIL"

# Configure credential manager
git config --global credential.helper manager

# Create local repository
cd C:\Users\admin\Desktop
mkdir Git-Practical-3
cd Git-Practical-3

# Initialize Git
git init
git branch -M main

# Create file
echo "# Git Practical 3" > README.md

# Add and commit
git add .
git commit -m "First commit"

# Connect to GitHub
git remote add origin https://github.com/rutujaghodekar2024it-sys/Git-Practical-3.git

# Push changes
git push -u origin main

# Clone repository
cd C:\Users\admin\Desktop
git clone https://github.com/rutujaghodekar2024it-sys/Git-Practical-3.git

# Enter cloned repository
cd Git-Practical-3

# Pull latest changes
git pull origin main

# Check status
git status

# Git-Practical 3 
Create two branches, make changes in both branches, merge them, and demonstrate how to resolve a merge conflict.

# =====================================================
# GIT MERGE CONFLICT PRACTICAL
# Create two branches, merge and resolve conflict
# =====================================================

# STEP 1: Configure Git username and email globally
git config --global user.name "Your Name"
git config --global user.email "your-college-email@example.com"

# STEP 2: Go to Desktop
cd "$HOME\OneDrive\Desktop"

# STEP 3: Clone the GitHub repository
git clone https://github.com/rutujaghodekar2024it-sys/git-practical-3.git

# STEP 4: Enter the repository
cd git-practical-3

# STEP 5: Create feature1 branch
git switch -c feature1

# STEP 6: Make changes in feature1
Set-Content README.md "# Git Merge Conflict Practical`nThis line was changed in feature1."

# STEP 7: Add and commit changes
git add README.md
git commit -m "Changes made in feature1"

# STEP 8: Create main branch from the first commit
git branch main
git switch main

# STEP 9: Push main branch using PAT
git -c credential.helper= -c core.askPass= push -u origin main

# STEP 10: Push feature1 branch using PAT
git switch feature1
git -c credential.helper= -c core.askPass= push -u origin feature1

# STEP 11: Create feature2 from main
git switch main
git switch -c feature2

# STEP 12: Make changes in feature2
Set-Content README.md "# Git Merge Conflict Practical`nThis line was changed in feature2."

# STEP 13: Add and commit feature2 changes
git add README.md
git commit -m "Changes made in feature2"

# STEP 14: Push feature2 using PAT
git -c credential.helper= -c core.askPass= push -u origin feature2

# STEP 15: Switch to main
git switch main

# STEP 16: Make changes in main
Set-Content README.md "# Git Merge Conflict Practical`nThis line was changed in main."

# STEP 17: Add and commit main changes
git add README.md
git commit -m "Changes made in main"

# STEP 18: Push main using PAT
git -c credential.helper= -c core.askPass= push origin main

# STEP 19: Merge feature2 into main
git merge feature2

# STEP 20: Resolve the merge conflict
# Open README.md and remove conflict markers
notepad README.md

# Replace file content with:
# # Git Merge Conflict Practical
# This line includes changes from main and feature2.
# Save and close Notepad.

# STEP 21: Add the resolved file
git add README.md

# STEP 22: Commit conflict resolution
git commit -m "Resolve merge conflict"

# STEP 23: Push final main branch using PAT
git -c credential.helper= -c core.askPass= push origin main

# STEP 24: Verify repository status
git status

# STEP 25: Verify branches
git branch

# STEP 26: Display commit history
git log --oneline --graph --all


# Git-Practical 4
Create a GitHub Actions workflow that automatically executes a build or test whenever changes are pushed to the main branch.

# 1. Check Git installation
git --version

# 2. Go to Desktop
cd C:\Users\admin\OneDrive\Desktop

# 3. Clone college GitHub repository
git clone https://github.com/rutujaghodekar2024it-sys/GitHub-Actions-Practical.git

# 4. Enter repository folder
cd GitHub-Actions-Practical

# 5. Configure Git username and email globally
git config --global user.name "Rutuja Ghodekar"
git config --global user.email "YOUR-COLLEGE-EMAIL"

# 6. Create GitHub Actions workflow folders
mkdir .github
mkdir .github\workflows

notepad .github\workflows\build.yml

# 7. Create workflow file

name: Build and Test

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Run build and test
        run: |
          echo "Build started"
          echo "Testing the project"
          echo "Build and test completed successfully"
          

// '@ | Set-Content .github\workflows\build.yml

# 8. Check workflow file
// Get-Content .github\workflows\build.yml

# 9. Check Git status
git status

# 10. Add all files
git add .

# 11. Commit changes
git commit -m "Add GitHub Actions workflow"

# 12. Set branch name to main
git branch -M main

# 13. Push repository using PAT
# PAT must have repo and workflow permissions
git -c credential.helper= -c credential.username=rutujaghodekar2024it-sys push -u origin main

# 14. If prompted for password, paste your PAT
# Do not type your normal GitHub account password

# 15. Verify repository status
git status

# 16. Test automatic workflow execution by modifying README
Add-Content README.md "GitHub Actions practical completed"

# 17. Add updated README
git add .

# 18. Commit the change
git commit -m "Test automatic workflow execution"

# 19. Push changes using PAT
git -c credential.helper= -c credential.username=rutujaghodekar2024it-sys push

# 20. Open GitHub repository Actions tab to verify
# https://github.com/rutujaghodekar2024it-sys/GitHub-Actions-Practical


# Git-Practical 5


