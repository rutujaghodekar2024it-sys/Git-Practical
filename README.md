# Git-Practical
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
git -c credential.helper= -c credential.username=rutujaghodekar2024it-sys push -u origin main
Push the repository using PAT
git -c credential.helper= -c credential.username=rutujaghodekar2024it-sys push -u origin main
git status


