## `Users`

| column name      | data type | details                   |
| :--------------- | :-------: | :------------------------ |
| `id`             |  integer  | not null, primary key     |
| `username`       |  string   | not null, indexed, unique |
| `email`          |  string   | not null, indexed, unique |
| `hashedPassword` |  string   | not null                  |
| `createdAt`      | datetime  | not null                  |
| `updatedAt`      | datetime  | not null                  |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Portfolio` association
- Sequelize `hasMany` `Bets` association


## `Portfolio`

| column name    | data type | details               |
| :------------- | :-------: | :-------------------- |
| `id`           |  integer  | not null, primary key |
| `betId`        | integer   | not null              |           
| `userId`       | integer   | not null              |
| `createdAt`    | datetime  | not null              |
| `updatedAt`    | datetime  | not null              |

- Sequelize `belongsTo` `Users`
- Sequelize `belongsTo` `Bets`

## `Bets`

| column name           | data type | details               |
| :-------------        | :-------: | :-------------------- |
| `id`                  |  integer  | not null, primary key |
| `teams`               |  string   | not null              |
| `HomeTeamMoneyline`.  |  string   | not null              |
| `AwayTeamMoneyline`.  |  string   | not null              |
| `HomeTeamSpread`      |  string   | not null              |
| `AwayTeamSpread`      |  string   | not null              |
| `OverTotal`           |  string   | not null              |
| `UnderTotal`          |  string   | not null              |
| `Details`             |   text    | not null              |
| `userId`              |   integer | not null              |
| `createdAt`           | datetime  | not null              |
| `updatedAt`           | datetime  | not null              |

- Sequelize `belongsTo` `Users` 
- Sequelize `hasMany` `Portfolio` association
