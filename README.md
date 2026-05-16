"# javapractice" 
Add the Remote URLIn your terminal, navigate to your local project folder and link it to the new remote using the git-remote command:bashgit remote add origin <REMOTE_URL>
Replace <REMOTE_URL> with the link from your new repository (e.g., https://github.com).Rename Your Branch (Optional)Most modern platforms use main as the default branch name. If your local branch is named master, you can rename it:bashgit branch -M main
Push Your CodeUpload your local commits and set the upstream tracking:bashgit push -u origin main
