Models will contain classes defining the format for data used in your project. Eta uses TypeORM to build these models and transfer their properties into tables and columns in your database. When the server starts, new/changed models will create/update corresponding tables in the connected database. 

## Creating a new model
* Create a blank model with `eta generate model <module-name> <name>`
  * **Recommended:** Name your models with a prefix of the initials/name of the module it's created in to avoid duplicates between different modules
* Write in any columns and relationships following [TypeORM Entity Syntax](http://typeorm.io/#/entities) 
* Additional helper functions can be included for use in server side code
  * Any helper functions that contain database manipulation should be at the end, and prefixed by `// stop-generate` to avoid errors compiling on client side

## Other
* You can include enum and interface folders in models, but each file within needs to start with `// generate:ignore-file`

