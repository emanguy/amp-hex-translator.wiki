# Setting up your development environment

To code this project, you'll need the following:
 * npm (to install bower)
 * bower (to install polymer elements)
 * git (to do stuff with the code repository)
 * polymer command line interface \[optional\] (lets you stand up the server, run unit tests, build minified versions of code [which we won't do])

## Install all the things!

### Git

There are a couple of ways you can go about installing Git, but I highly recommend doing it on the command line. To do so, go to [the install page for Git](https://git-scm.com/downloads) and install it for your appropriate operating system.

If you desperately want to install a GUI client for Git, I recommend [GitKraken](https://www.gitkraken.com/).

### NPM

NPM, or the Node Package Manager, is used to install packages for Node.js projects and is the underlying runtime for Bower.

Go to [the Node.js download page](https://nodejs.org/en/download/) and install Node.js (it includes NPM).

### Bower

Bower is a package manager for the front-end, rather than the back-end like Node.js is. After you've installed NPM with Node.js, run the following command in a terminal: `npm install -g bower`

### Polymer CLI [OPTIONAL]

You can install the Polymer CLI through NPM just like bower. `npm install -g polymer-cli`. 

**Please Note:** if you install the Polymer CLI and want to test your code, be sure to set the "disabled" property in wct.conf.json to true for local unit testing. When you want to push again, make sure the property is false.

## Getting the repository set up

To clone the repository to your local machine, just run `git clone https://github.com/emanguy/amp-hex-translator.git`. If you have SSH (which I recommend, as you don't have to enter a password when you push), you can run `git clone git@github.com:emanguy/amp-hex-translator.git`.

When the repository finishes cloning, install the necessary dependencies for the project by running `bower install`. When you install dependencies, use `bower install --save DEPENDENCY_NAME`. If the dependency you're installing shouldn't exist in production (i.e. on the server where the project is hosted), use the **--save-dev** flag instead of **--save**. You can find elements to install at the [Polymer Catalog](https://elements.polymer-project.org) or at <https://customelements.io> although the elements you find there may be lower quality and lacking in documentation.

## Branching model

When you want to do work on the project, start a branch off of master (`git checkout -b BRANCH_NAME` on the master branch to create and switch to a new branch) and name it something to the effect of "YOUR_NAME_OR_USERNAME-feature-name". Make your changes, and use `git add` for new files.  Then use `git commit` followed by `git push` to push your branch up to the repository when you think you're done. You'll be notified on Slack when the unit tests finish running.

Create a pull request once the unit test(s) finish and **put your pull requests in a relevant project!!** Someone else will find your pull request in the project and review your code. If they approve your pull request after reviewing the code either they or you can merge the code into the master branch.