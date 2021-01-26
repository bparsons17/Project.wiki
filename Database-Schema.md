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


## `Profile`

| column name    | data type | details               |
| :------------- | :-------: | :-------------------- |
| `id`           |  integer  | not null, primary key |          
| `userId`       | integer   | not null              |
| `createdAt`    | datetime  | not null              |
| `updatedAt`    | datetime  | not null              |

- Sequelize `belongsTo` `Users`
- Sequelize `hasMany` `Bets`

## `Bets`

| column name           | data type | details               |
| :-------------        | :-------: | :-------------------- |
| `id`                  |  integer  | not null, primary key |
| `teams`               |  string   | not null              |
| `homeTeamMoneyline`.  |  string   | not null              |
| `awayTeamMoneyline`.  |  string   | not null              |
| `homeTeamSpread`      |  string   | not null              |
| `awayTeamSpread`      |  string   | not null              |
| `OverTotal`           |  string   | not null              |
| `UnderTotal`          |  string   | not null              |
| `Details`             |   text    | not null              |
| `profileId`           |   integer | not null              |
| `createdAt`           | datetime  | not null              |
| `updatedAt`           | datetime  | not null              |

- Sequelize `belongsTo` `Users` 
- Sequelize `belongsTo` `Profile` association
