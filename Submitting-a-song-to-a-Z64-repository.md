Well, now you have your shiny new song ready to go, but you don't know how to upload it for everyone to see and download.

To be able to contribute to a music repository, you need to be familiar with [Git](https://git-scm.com/), which is a version control system that is used to store and organize our music collection. This provides useful tools for managing submissions; for verifiers and submitters alike.

But, since Git is a complex command line tool, it can become a _very_ difficult to learn and use for new users. That's why we designed a tool so that everyone can use a more user-friendly web form for creating submissions!

These steps only have to be performed one time. 

> DISCLAIMER: This tutorial is for submitting song to a music repository. It expects that you already have a song ready to upload. If you want to learn how to create a new song, [see this guide instead](https://gist.github.com/TheSoundDefense/128c933b629e972835afb25692f9cc2d).

&nbsp;
## 1. Create a GitHub account

Since you'll be using [GitHub](github.com) to contribute to the music repositories, you'll need to create an account there. Just go to the main GitHub page and select [Sign up](https://github.com/signup) button on the top right, and follow the steps to create your account and log in.

&nbsp;
## 2. Fork the music repository

To actually have permissions to push changes, you need to create a copy of the repository you want to contribute to, called a _Fork_. Go to the main page of the repository. You will see a _Fork_ button on the top right. This will create a copy of said repository in your account. This will let you push changes on the future. 

<img src="https://github.com/CristobalPenaloza/cristobalpenaloza.github.io/assets/41912913/09476e34-e486-413d-8f53-947363dd895e" width="720">

&nbsp;
> Public repositories currently compatible with Z64 Sumission Form:
> * [**Darunia's Joy**](https://github.com/DaruniasJoy/OoT-Custom-Sequences): DMCA-free music for Ocarina of Time Randomizer.
> * [**Ganondorf's Organ**](https://github.com/GanondorfsOrgan/Ganondorfs-Organ): dangerous copyright critical music for Ocarina of Time Randomizer.
> * [**Japas Jams**](https://github.com/Japas-Jams/MM-Custom-Sequences): DMCA-free music for Majora's Mask Randomizer.
> * [**Curiosity Shop Records**](https://github.com/CuriosityShopRecords/CuriosityShopRecords): dangerous copyright critical music for Majora's Mask Randomizer.

&nbsp;
## 3. Create an authorization token

The submission form handles the upload process for you. For that to work we need authorization to use your GitHub account. That can be granted through a _Personal Access Token_. This let's other apps control your account for automatization purposes.

To create a token, go to your _Profile > Settings_. Then, scroll to the end of the left side menu, and go to _Developer Settings_. And finally, select the option _Personal access tokens_.

<img src="https://github.com/CristobalPenaloza/cristobalpenaloza.github.io/assets/41912913/9af698f2-a152-4d24-a34f-7e782ec3d8bb" width="240">
<img src="https://github.com/CristobalPenaloza/cristobalpenaloza.github.io/assets/41912913/703cd7c2-94d4-4a71-bd18-6a9e3adb3775" width="240">
<img src="https://github.com/CristobalPenaloza/cristobalpenaloza.github.io/assets/41912913/35758ba7-0d07-4def-9989-4a13cf66aae1" width="240">

&nbsp;

Now you will be presented with two types of tokens. Both types are compatible with the submission form, and both have advantages and disadvantages:

* Fine-grained tokens:
     * [+] More secure, since it can define very specific privileges for specific repositories.
     * [-] Because of a bug with the GitHub API, it cannot create or modify pull requests. Since submitting a song to a repository requires pull requests, they can't be done through the submission form: it has to be done manually.

* Classic tokens:
     * [+] Allows full compatibility with the submission form.
     * [-] More insecure, since it has to allow more privileges on your account than needed.
     * [-] Soon to be deprecated by GitHub.

Please choose the right type of token for your needs. If in your GitHub account you have other important public repositories, then I highly recommend **Fine-grained tokens**. If you only have a GitHub account for custom music (_or you just like living on the edge_) then **Classic tokens** are for you.

&nbsp;
### Option 1: Fine-grained tokens

Go to _Personal access tokens > Fine-grained tokens_ and press the _Generate new token_ button. This will open a registration form for the new token.

In _Repository Access_, make sure to select the _Only select repositories option_, and from the dropdown, select _*only*_ the forks you've created in the last step.

<img src="https://github.com/CristobalPenaloza/cristobalpenaloza.github.io/assets/41912913/41651089-fc96-4802-a3e5-12b8e2610f64" width="520">

In _Permissions_, you need to select the following options for the submission form to work:

* Repository permissions
     * **Actions**: `Read and write`
     * **Contents**: `Read and write`
     * **Issues**: `Read and write`
     * **Metadata**: `Read-only`
     * **Pull requests**: `Read and write`
     * **Workflows**: `Read and write`
* Account permissions
     * _None_

Finally, press the _Generate token_ button, this will led you to a page showing you the new token. Make sure to copy and store the token in a safe place, because you will never see it again.

&nbsp;
### Option 2: Classic tokens

Go to _Personal access tokens > Tokens (classic)_ and press the _Generate new token (classic)_ button. This will open a registration form for the new token.

In _Repository Access_, make sure to select the _Only select repositories option_, and from the dropdown, select _*only*_ the forks you've created in the last step.

In _Select scopes_, you only need to select this options for the submission form to work. You can leave everything else unselected.

* repo
     * **public_repo**

<img width="720" alt="image" src="https://github.com/user-attachments/assets/951c3445-3826-4144-b07d-621ecceda5b7" />


Finally, press the _Generate token_ button, this will led you to a page showing you the new token. Make sure to copy and store the token in a safe place, because you will never see it again.

***

VERY IMPORTANT: **NEVER GIVE ANY TOKEN TO ANYONE!** It's yours and yours alone.

> For transparency, these are the all the API endpoints used in the submission form and how they correlate with the personal access token:
> * `GET /user` to get information about the user _[None]_.
> * `GET /users/{username}/repos` to get the repositories of the user _[Metadata-read]_.
> * `GET /repos/{owner}/{repo}` to get the information of a single repository _[Metadata-read]_.
> * `GET /repos/{owner}/{repo}/contents/{path}` to extract a single file from a repository _[Contents-read]_.
> * `POST /repos/{owner}/{repo}/merge-upstream` to sync a fork _[Contents-write]_.
> * `DELETE /repos/{owner}/{repo}/contents/{path}` to delete a single file from a repository _[Contents-write]_.
> * `PUT /repos/{owner}/{repo}/contents/{path}` to add or update a file from a repository _[Contents-write]_.
> * `GET /repos/{owner}/{repo}/pulls` to list active pull request of a repository _[Pull requests-read]_.
> * `POST /repos/{owner}/{repo}/pulls` to create a new pull request for a repository _[Pull requests-write]_.
> * `POST /repos/{owner}/{repo}/issues/{issue_number}/comments` to add comments on active pull request for a repository _[Issues-write + Pull requests-write]_.
> * `POST /repos/{owner}/{repo}/actions/workflows/{workflow_id}/dispatches` to dispatch automated workflows (only needed for owners of repositories) _[Actions-write]_.

&nbsp;
## 4. Submit your song

And now we are done! You can just go back to the [Submission form](https://cristobalpenaloza.github.io/z64_submission_form.html) and use your new token there. The form will give you more instructions to submit your song.

Of course, if you have any questions or issues, feel free to ask in the [Darunia's Joy Discord](https://discord.gg/EVpd499gkS) in the _help_ channel!