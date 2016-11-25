# Project Setup
1. Open terminal and clone our repository
  `git clone git@github.com:SpaceToastCoastToCoast/spell-casters.git`
2. Enter the cloned repository
  `cd spell-casters`
3. Install all dependencies for the repository
  `npm install`
4. Run Postgres on your computer
5. Open `sample.config.json` in your preferred text editor
  `subl config/sample.config.json`
6. Copy the contents of `sample.config.json` and create a new file within the config directory called `config.json`
  `touch config/config.json`
7. Paste the contents into `config.json` and edit the username value within development
8. In your terminal, enter into Postgres
  `psql`
9. Within Postgres, create a database named `spellcasters`
  `create database spellcasters;`
10. Sync the database
  `node server.js`
11. Once Webpack completes the build, kill the server process
12. In the terminal, seed all files
  `sequelize db:seed:all`
13. Once all files have been seeded, start the server again
  `node server.js`
14. Navigate to `localhost:8080` in your browser to begin using SpellCasters


# Requirements
## Database: 
Postgres 9.6.0

Information & Documentation: https://www.postgresql.org/docs/9.6/static/release-9-6.html

## ORM:
Sequelize v3 & Sequelize Command Line Interface (CLI)

Information & Documentation: http://docs.sequelizejs.com/en/v3/

GitHub: https://github.com/sequelize/cli  

## Packages:
npm(1) -- a JavaScript package manager

Information & Documentation: https://www.npmjs.com/
 
GitHub: https://github.com/npm/npm

## Front-End framework:
Angular 1.5.0

Information & Documentation: https://angularjs.org/
