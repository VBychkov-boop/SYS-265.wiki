## Main goal
The main endpoint of this lab is to add configurations, source files and scripts to my Github repository. This will make it more useful in this class and beyond
## Part 1
### GIT Installation
* If you have not already done so, install git on docker01.
<img width="799" height="204" alt="image" src="https://github.com/user-attachments/assets/1e91f946-8f1f-4035-b862-7bf801c2174d" />

Continue with yes.

### Clone the REPO
To continue, you are going to have to clone the repository. My repo clone will look different then the one provided in the screenshot for the assignment, because it is not private.
<img width="593" height="87" alt="image" src="https://github.com/user-attachments/assets/7afcc1ed-c28e-4265-b559-784f16254faa" />

Validate the existence by using `ls`
<img width="307" height="49" alt="image" src="https://github.com/user-attachments/assets/49954960-6c7c-493e-8726-dd235d62b677" />

## Creating a directory structure

Continue to make a directory structure, within your local repository.
<img width="538" height="41" alt="image" src="https://github.com/user-attachments/assets/8dc4e666-cc35-403b-8182-65884b26f968" />

## Add, commit, & push


<img width="1013" height="203" alt="image" src="https://github.com/user-attachments/assets/af31002c-f44d-457a-8a2e-4ee694b8d315" />

`get add .` adds all new, modified and deleted files in the current directory and all of its subdirectories to the index.


<img width="963" height="141" alt="image" src="https://github.com/user-attachments/assets/8bc7329d-0710-4acf-875b-8d9cfd42a1f4" />

* `git config user.email` is used to set or view the email address associated with your git commits.

*`git config user.name` is used to define the human-readable or pseudonym associatyed with your commits.
### What is a commit?
* A commit in git is a record in the project's history that functions like a "save point" or a snapshot of your entire project at a specific point in time. 

### Actual login
`git push`
`Username: VBychkov-boop`
`Password: insert token`

After this, it should have changed.

## using GIT

Download 64 bit GIT.
<img width="893" height="419" alt="image" src="https://github.com/user-attachments/assets/55ac4f37-0652-4ac0-8df9-32554e542313" />

Clone the repo on the Windows Machine (MGMT01)
`git clone https://github.com/VBychkov-boop/SYS-265`

On the Docker, run 
`mkdir -p ~/SYS-265/SYS265/mgmt01
echo "# mgmt01 configuration" >> ~/SYS-265/SYS265/mgmt01/README.md`

Then continue with:
`cd ~/SYS-265
git add .
git commit -m "added mgmt01 directory"
git push`

This will make a new directory!

### Change comment

Follow these commands:
`echo Updated content >> SYS265\mgmt01\README.md
git add .
git commit -m "oops"
git push`

This will update the comment on the directory.

## Git Pull
<img width="565" height="185" alt="image" src="https://github.com/user-attachments/assets/cc33dcc0-f340-455a-a29a-7f19be22cf5f" />


# Part 2: Securing SSH



<img width="618" height="112" alt="image" src="https://github.com/user-attachments/assets/95b0b3ca-2e90-4fc2-981d-5b356a3ef3bf" />
