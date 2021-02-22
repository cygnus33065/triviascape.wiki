![Database Schema](https://github.com/cygnus33065/triviascape/blob/main/TriviascapeSchema.png)

# `USERS`

| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| `id` | Integer| Pk, not null   |
| `username` | varchar | not null, unique |
| `email` | varchar | not null, unique      |
| `hashedPassword` | varchar | not Null|

* Sequelize `hasMany` `Decks` association

# `Decks`
| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| `id` | Integer | Pk, not null |
| `name` | varchar(256) | not null |
| `userId` | Integer | not null |
| `categoryId` | Integer | not null |

* Sequelize `belongsTo` `User` association
* Sequelize `hasOne` `SubCategory` association
* Sequelize `hasMany` `Questions` association

# `Categories`
| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| `id` | Integer | Pk, not null |
| `name` | varchar(50) | not null |

* Sequelize `hasMany` `SubCategories` association

# `SubCategories`
| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| `id` | Integer | Pk, not null |
| `name` | varchar(50) | not null |
| `categoryId` | Integer | not null |

* Sequelize `belongsTo` `Categories` association
* Sequelize `hasOne` `Decks` association

# `Questions`
| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| `id` | Integer | Pk, not null |
| `question` | Text | not null |
| `answer` | Test | not null |
| `deckid` | Integer | not null |

* Sequelize `belongsTo` `Decks` association
