* prism requires some binaries and there are no binaries for OpenBSD/adJ
* sequelize works. Also gives presedence to define in javascript, but gives more control on the name of the tables and columns. With sequelize-cli provides up and down migration. However sequelize-cli always pluralizes in the migration that it creates, forcing manual edition. And the biggest issue is incompatibility with typescript:
```
Error: Please install pg package manually
    at getQuoteToBuy (services/sle.ts:69:22)
    at GET (app/api/quote_to_buy/route.ts:44:42)
  67 |   try {
  68 |     console.log("Antes se, DB_URL=", process.env.DB_URL)
> 69 |     const sequelize = new Sequelize(process.env.DB_URL, {
     |                      ^
  70 |       define: {
  71 |         freezeTableName: true, // model and table with same name
  72 |       },
```
* TypeORM works.  Gives presedence to define tables in javascript and from there create in the Database. It has up an dow migrations.  Problematic in typescript projects
```
{
  "error": {
    "message": "No metadata for \"BuyQuote\" was found."
  }
}
```
* drizzle is the only one we could make work at build and at runtime inside a typescript project, however advancing we have encounterd problems with migrations, push/pull and with types.
```
services/sle.ts:85:36 - error TS2322: Type 'string' is not assignable to type 'SQL<unknown> | Aliased<unknown> | PgColumn<ColumnBaseConfig<ColumnDataType, strin
g>, {}, {}> | PgTable<TableConfig> | SelectedFieldsFlat<...>'.
                                        
85     const regs = await db.select({ quoteId: quote }).from(quotesToBuy)                                                                                       
                                      ~~~~~~~                                  
```
