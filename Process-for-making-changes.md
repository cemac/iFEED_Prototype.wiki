Changes should be made to the iFEED site by using the following tools:

* a conda installation to set up the environment
* a local hosting of the site for testing
* a personal fork of the repo
* a text editor (good editors for python include notepad ++, atom, and visual studio code)

The stages are:
* Set up a local version of the code for editting, and make changes
* Create a pull request
* Get the site updated with the help of UoL IT

These three stages have numerous substages, which will be explained below:

## Set up a local version of the code for editting, and make changes

The workflow for editting a repo using github forks and branches has been recently described excellently in the cemac-generic wiki [here](https://github.com/cemac/cemac_generic/wiki/GitHub-Forking-Workflow). As such, it is recommended that this page be referenced while going through these instructions.

### Make a fork of the development branch






* make your fork of the development branch (or if you already have one, run an upstream pull)
* make a branch on your fork
* checkout your branch locally
* set up your conda environment
* test your local hosting of the site
* make changes to the site
* push your branch to github
* create a Pull Request
* once PR has passed review, merge your PR into the development branch
* run a git pull in `/var/www/development` on ifeed01.leeds.ac.uk 
* put in a ticket to IT asking them to restart httpd to check the development site and, if everything works, to run a git pull on the /var/www/production directory followed by another httpd restart
* check that the development site runs correctly and the new changes are valid
* if all passes, create a PR to pull feature branch into the master branch so that changes are on the production version of the site
* inform IT that you are ready for them to update the production site
* check that everything is working.

These stages are explained further below, split into 4 categories

https://github.com/cemac/cemac_generic/wiki/GitHub-Forking-Workflow