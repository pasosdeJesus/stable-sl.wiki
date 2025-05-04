* prism requires some binaries and there are no binaries for OpenBSD/adJ
* drizzle works, however we have encounterd problems with migrations, push/pull and with types.
* TypeORM works.  Gives presedence to define tables in javascript and from there create in the Database.  This forces for example the usage of quotes in queries, i.e with the simplest example it is required to do in psql: 
select "firstName"  from "user";
* sequelize works. Also gives presedence to define in javascript, but gives more control on the name of the tables and columns. With sequelize-cli provides up and down migration. However sequelize-cli always pluralizes in the migration that it creates, forcing manual edition.

