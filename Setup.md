## Programs to install

* [Node.JS 8.4+](https://nodejs.org)
* [Git](https://git-scm.com/downloads)
* [PostgreSQL 9.6.x server](https://www.postgresql.org/download/)

## Initial Setup
* Clone this repository: `git clone https://github.com/crossroads-education/eta.git`
* Install the [Eta CLI](https://github.com/crossroads-education/eta-cli): `npm i -g @xroadsed/eta-cli`
* Run Eta CLI's setup: `eta setup`
* Clone pre-existing modules with `eta install <module>`
  * For instance, to install Crossroads Education's `web-shared` module, you would run `eta install crossroads-education/eta-web-shared`
  * Make sure you have an SSH key set up for your Git client ([tutorial](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/))
* Install the following recommended modules for some essential features:
  * [eta-db-shared](https://github.com/crossroads-education/eta-db-shared) for some useful models used in authentication
  * [eta-auth](https://github.com/crossroads-education/eta-auth) for user authentication options
  * [eta-web-shared](https://github.com/crossroads-education/eta-web-shared) to set automatic redirects, permissions, and css file links
* Install required packages by running `npm i`
* Set up config files by removing .sample from the existing config file names and adjusting details to match your system. To avoid errors, update at least the following now:
  * Set auth.json to the provider of your choice ([see eta supported options](https://github.com/crossroads-education/eta-auth/blob/master/README.md))
  * Set local timezone in server.json

## Developing & Testing with a Local Database
* Create a database and a user for the Eta instance (e.g. using the command line tools, or a GUI tool like [pgAdmin](https://www.pgadmin.org/))
* Adjust `config/db.json` to match the PostgreSQL credentials you created
* Use `eta start` to start the server or `eta start fast` to run without generating and compiling
* You can run `tsc -w` in the project directory to automatically rebuild all Typescript files when they change

##### Start your own projects with the [Modules](https://github.com/crossroads-education/eta/wiki/%5BContent-Creation%5D-Modules) content creation guide.


