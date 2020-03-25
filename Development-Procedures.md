## How do I clone this repository?
On GitHub: 
* Click on "Clone or Download" 
* Copy the URL <br>

On Git, run: <br>
* `git clone [url you just copied]` <br>
* Example: `git clone https://github.com/acm-csula/ACM-Website-Fall-2019.git`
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
* `git pull` <br>

### Note: Please resize photos (NOT flyers) if they are too large (over 1 MB). Using too much storage space will cost money for website deployment.
## How do I run the project after cloning?
Using the command line (not Git), go to the project directory and run:
* `npm clean-install`

* `npm start`

Only works on some browsers, which includes Chrome, Firefox, etc.

Runs the app in the development mode.<br>
Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

The page will reload if you make edits.<br>
You will also see any lint errors in the console.
