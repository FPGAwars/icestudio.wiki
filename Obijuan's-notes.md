This information is temporary. These are just notes taken when reading the icestudio code for understanding it better

* **Icestudio Entry point**: `app/scripts/app.js`
  * The Plugin manager and Logger are created
  * The **board information** is read from the .json files and store into the `common.boards` object

* **Boards**: `app/scripts/services/boards.js` (Information in the comments)
  * The Board files are located in `app/resources/boards/<board-name>`

## Objetos globales:

* **common**: Definido en `app/scripts/services/common.js`