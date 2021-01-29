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
- Sequelize `hasOne` `Profile` association
- Sequelize `hasMany` `Bets` association


## `Profile`

| column name    | data type | details               |
| :------------- | :-------: | :-------------------- |
| `id`           |  integer  | not null, primary key |          
| `userId`       | integer   | not null              |
| `createdAt`    | datetime  | not null              |
| `updatedAt`    | datetime  | not null              |

- Sequelize `belongsTo` `Users`
- Sequelize `belongs to many` `Bets`

## `Bets`

| column name           | data type | details               |
| :-------------        | :-------: | :-------------------- |
| `id`                  |  integer  | not null, primary key |
| `player`              |  string   | not null              |
| `over`                |  string   | not null              |
| `under`               |  string   | not null              |
| `details`             |   text    | not null              |
| `createdAt`           | datetime  | not null              |
| `updatedAt`           | datetime  | not null              |

- Sequelize `Bet.belongsToMany(models.Profile, columnMapping)  through: 'Profile_Bet',
      foreignKey: 'betId',
      otherKey: 'profileId'`
