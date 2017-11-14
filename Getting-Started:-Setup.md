## Programs to install

- [Node.JS 8.4+](https://nodejs.org)
- [Git](https://git-scm.com/downloads)
- [PostgreSQL 9.6.x server](https://www.postgresql.org/download/)

## Commands
- Clone this repository: `git clone https://github.com/crossroads-education/eta.git`
- Install the [Eta CLI](https://github.com/crossroads-education/eta-cli): `npm i -g @xroadsed/eta-cli`
- Run Eta CLI's setup: `eta setup`
- Clone pre-existing modules with `eta install <module>`
  + For instance, to install Crossroads Education's `web-shared` module, you would run `eta install crossroads-education/eta-web-shared`
  + Make sure you have an SSH key set up for your Git client ([tutorial](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/))

## Developing & Testing with a Local Database

- Create a database and a user for the Eta instance (e.g. using the command line tools, or a GUI tool like [pgAdmin](https://www.pgadmin.org/))
- Adjust `config/db.json` to match the PostgreSQL credentials you created
- Use `node server.js` to start the server
- You can run `tsc -w` in the project directory to automatically rebuild all Typescript files when they change
