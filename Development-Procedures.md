## How do I clone this repository?
On GitHub, click on "Clone or Download". Copy the URL. <br>
On Git, run: <br>
### `git clone [url you just copied]` <br>
## Gitflow & Running the project
* [Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) (What is gitflow) <br>
* Create new branch to upload code, someone will review then push to develop/master <br>
### On GitHub: <br>
* Create a new issue <br>
### On Git terminal: <br>
* `git checkout develop`
* `git checkout -b ACMW-00XX`
* Work on your code
* `git status`
* `git add *`
* `git commit -m “ACMW-00XX: what I did”`
* `git push origin MyCurrentBranchName`
### On GitHub: <br>
* Change to DEVELOP branch
* Open a pull request
* Merge
### To update branch from GitHub: <br>
`git pull` <br>
### To run the project on command line, go to directory: <br>
* `npm clean-install`
* `npm start`
