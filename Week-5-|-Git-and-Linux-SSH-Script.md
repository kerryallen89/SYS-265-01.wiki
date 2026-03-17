# Lab 5 | Git and Linux SSH Script

You should already have a git repository, though it may only contain your tech journal wiki. You will add configurations, source files and scripts to your repository to make it far more useful in this class and beyond.

💣 Sensitive information such as passwords + SSH Private Keys are frequently exposed by inattentive repository owners. Anything other than sample, non-production passwords should not be used or documented. Private keys should also be left out of even private repositories. #SecOps

## `Part 1.  GIT`

Install git on docker01

````
sudo apt-get install git
````

### Cloning my Github!

* My repo is https://github.com/kerryallen89/SYS-265-01 

<img width="647" height="213" alt="image" src="https://github.com/user-attachments/assets/d6a6fafa-1efb-4742-a4b7-657ad5ec271c" />

### Creating a Directory Structure

* If you haven't done so already, create a directory structure within your local repository that is organized to capture your configuration information.

<img width="386" height="153" alt="{8324ACF5-1179-4E21-AC2B-4835171A36E4}" src="https://github.com/user-attachments/assets/c7c34d29-9980-4076-90a0-f322897aa9c9" />

* Only information in here are small sentences I created for testing purposes, as I don't want to mess with my README.md as this is the structure of my Github Repo.

### Add, Commit, and Push

* 💡Replace the example username and email with your own.

<img width="674" height="283" alt="{F9BD023D-B4A7-47CE-98CB-4E817EAD0594}" src="https://github.com/user-attachments/assets/7450544c-d465-4515-ba0d-966bc0677297" />

<img width="809" height="229" alt="{987952F2-4D3E-48A6-8D31-FFA5EB0D193E}" src="https://github.com/user-attachments/assets/cb244b27-56d2-4c2b-a9df-1359740c3687" />

***

## HOW TO FIX `Git push` NOT WORKING!

### We need to use personal access keys, as password access has been disabled.

````
git remote -v
````

Steps:
* Find settings in personal GitHub
* Find Developer Settings
* Personal access tokens > Tokens (classic)
* Fill in scopes (Do all except repository deletion)
* Save (should be found back in the Tokens (classic) section)

To edit the URL to include **YOUR** username and **YOUR** token

````
git remote set-url origin https://`USERNAME`:`TOKEN`@github.com/`USERNAME`/`REPOSITORY`
````

<img width="1272" height="69" alt="{99B150F9-3324-4DC7-BB09-4DA3189AED2E}" src="https://github.com/user-attachments/assets/81e14380-a900-4545-9a2b-8474bc917bc1" />

### Now you're able to add and push the files into your repository!

````
git add .

git push
````

<img width="603" height="289" alt="{89258A26-61A7-4FE9-89B9-280780E3D961}" src="https://github.com/user-attachments/assets/8ebd518a-b725-4f5e-835b-bd63899f1789" />




