# Overview

This page aims to show you how you can contribute to Kart Racer. After reading this page, you should know how to, and be ready to start contributing to the project.

# Platform

The Kart Racer project runs off of 3 essential pieces of software, Godot, Git, and Github. If you are looking to learn about the Godot, the platform we use to build Kart Racer, please refer to [New Team Member Resources](https://github.com/worcestertechnicalhighschool/kart-racer-origin/wiki/New-Team-Member-Resources). This page's purpose is not to instruct you through building with Godot, instead its purpose is to instruct you through collaboration with Git and Github.

# Git & Github

Git and Github are 2 of the most important tools that we, along with so many other developer, must use on a daily basis. Unfortunately, Git and Github aren't too beginner friendly, where pretty much everything that can go wrong, goes wrong. That's why it is ESSENTIAL that before you start working on the project, you make sure that you absolutely understand everything on this page, and take all the precautions listed.

## Git

Git is a version control software. This means that when Git is used in a project, one is able to access and utilize a history of all of their changes to their project. If used correctly, Git can allow a developer to restore past versions of their code, merge code from separate parts of their project, and much more. This is extremely useful as often, developers make project-breaking mistakes and find that their best option is to simply revert their project to how it was before the mistake had been made.

## Github

Github is the cloud platform we, along with many other teams of developers, use in order to efficiently and effectively collaborate together on projects, such as this one. Github allows us to upload our project to the Internet and make it visible to other developers that may want to look, use, or even build on to our code. Github runs off of Git, meaning that Github repositories are able to be synced and changed in accordance to local Git repository changes.

# Contributing to the Project

Now that we know what Git and Github are, let's start learning how to contribute to the project, while learning useful Git and Github commands along the way to make contributing easy.

## Repositories

A large concept in Git and Github are repositories. Repositories are pretty much just containers for a project. A repository can pretty much just be thought of as a folder that contains your project and custom Git files that are automatically created to allow a project version control.

There are two kinds of repositories: local repositories and remote repositories. Local repositories are repositories that you have only on your computer, while remote repositories are repositories that have been uploaded to the cloud to allow anybody to use them. Remote repositories are often linked to a local repository so that when a change is made to a local repository, it can be uploaded to the remote repository, and thus to the rest of the Internet.

## Forking

The first step in contributing to a project is forking it. Forking a project is a process in which you create your own copy of that project, however your copy will be linked to the main project repository. Forking a project is useful as you can make changes to the repository locally, without changing the main project. Most of the time however, after you create a fork, you're going to want to put the changes into the main repository, which can be done with pull requests (covered later). Forks and pull requests are the basis of collaborating on a project seamlessly.

Let's make a fork of Kart Racer now, so that you can start contributing to the project. First of all, navigate to the project and press on the "Fork" button.

![image](https://github.com/user-attachments/assets/9970d1e6-c69f-4948-978f-9996dfed2eb7)

If you haven't already created a fork of the project, you should see a screen like this:

![image](https://github.com/user-attachments/assets/558c5b15-892d-4964-8db1-2537792bc4dc)

Make sure to name the fork a name that isn't the same as an existing repository you have, and then press "Create fork." The other options on the screen should not be touched unless explicitly stated by one of your seniors.

Now you have your own fork of Kart Racer, which should look similar to this:

![image](https://github.com/user-attachments/assets/2769b0d9-4e01-4843-b8ee-386e6c94048d)

## Making Changes to your Fork

Now that you have your own fork of the project, let's start making changes to your fork. First, press on the "Code" button at the right of the screen. You should see the following screen:

![image](https://github.com/user-attachments/assets/5e7faa1b-cc39-40d6-8ecd-faf4fb64e769)

Press on the copy url button to the right of the url. When it has been copied, open your terminal and type in the following command (replacing all [] with what is being asked for inside of them):

```
git clone [fork url]
```