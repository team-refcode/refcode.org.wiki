## General overview video
<img width="200" src="https://user-images.githubusercontent.com/1900802/60819046-d266c080-a16c-11e9-8b08-ae13af114e99.png">

This video shows generally how we will be using GitHub to stay organized and collaborate. 

### Video Tutorial
* https://www.youtube.com/watch?v=G6uBeP73VWE

## How to create a PR
<img width="200" src="https://user-images.githubusercontent.com/1900802/60819081-eca09e80-a16c-11e9-857e-11d56e99782d.png">

### Video Tutorial
* https://youtu.be/OdjgdMT8s8s

## How to set up your local repository to contribute
<img width="200" alt="Set up local Repo" src="https://user-images.githubusercontent.com/1900802/60818680-1d340880-a16c-11e9-9587-094ed8910d63.png">

1. Fork the upstream repo
2. Clone your fork to your computer
3. Merge from Upstream

### Video Tutorial
* https://youtu.be/7o9BeepHSws

## How to merge from upstream
<img width="200" src="https://user-images.githubusercontent.com/1900802/60819008-c0851d80-a16c-11e9-87d1-d91c568033d9.png">

1. Click the branch menu
2. Click the button "Choose a branch to merge into **master**"
3. Select Upstream
4. Click the button "Merge into master" 

### Video Tutorial
* https://youtu.be/7o9BeepHSws

### Branches that track Upstream

(Full article: https://github.com/team-refcode/refcode.org/wiki/How-to-contribute-to-Refcode1.0)

<img width="200" src="https://user-images.githubusercontent.com/1900802/61741376-bbc08c00-ad5e-11e9-9537-35d7a0152966.png">

It's possible to have branches that don't track your fork, but track upstream instead. In fact, you will need to use branches that track upstream in order to contribute to the old codebase, which is on upstream `refcode1.0`. This video explains it:

* https://youtu.be/w5r1djgvaC8

### Deployment
Code merged into `master` is not automatically deployed to refcode.org. Instead, it is deployed to a staging area that is visible at https://master--refcode.netlify.com/.

In order for code to be visible on refcode.org, it must be merged into the `prod` branch. After any merge to `prod` everything on that branch will be deployed to refcode.org and will "go live" within minutes.

Netlify is the web server that hosts refcode.org and manages the deployment. 
## Pattern Library
The pattern library can be viewed at https://master--refcode.netlify.com/patternlibrary.html.

## Editing and viewing the pattern library locally
See [Running a local web server](https://github.com/team-refcode/refcode.org/wiki/Running-a-local-web-server)