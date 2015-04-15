# Create Remote Repository
Create a public repository on [GitHub](https://github.com/new) with a name and description.
# Push to Repository 
Follow the instructions after the creation of the repository to push your local changes to the remote.
```
$ git remote add origin git@github.com:\<GitHub username\>/github-about-me.git
$ git push -u origin master
```
# Verify your changes
Check your repository [https://github.com/\<GitHub username\>/github-about-me ](https://github.com/sheenathejunglegirl/github-about-me )
# Add a README.md file
Create and open README.md in your text editor and paste the following markdown.
```
# github-about-me
A basic site template to be served over GitHub pages, acting as a simple "About Me"

[Walkthrough](https://github.com/sheenathejunglegirl/github-about-me/wiki)
```
Again stage, commit, and push the new file.
```
$ git add README.md
$ git commit -m "Added Readme"
$ git push -u origin master
```
# Verify your changes
Check your repository [https://github.com/\<GitHub username\>/github-about-me](https://github.com/sheenathejunglegirl/github-about-me) 

Next [[Forking a Repository]]