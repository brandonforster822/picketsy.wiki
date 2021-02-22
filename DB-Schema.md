# `USERS`

| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| `id` | Integer| Pk, not null   |
| `username` | varchar | not null, unique |
| `email` | varchar | not null, unique      |
| `hashedPassword` | varchar | not Null|

* Sequelize `hasMany` `Reviews` association
* Sequelize `hasMany` `Listings` association

# `LISTINGS`

| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| `id` | integer | Pk, not null |
| `name` | varchar | not null |
| `userId` | integer | not null |
| `description` | text | not null |
| `imgLink` | varchar | allow null |
| `category` | varchar | not null |

* Sequelize `belongsTo` `Users` association
* Sequelize `hasMany` `Reviews` association

# `REVIEWS`
| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| `id` | integer | Pk, not null |
| `comment` | text | not null |
| `rating` | integer | not null |
| `userId` | integer | not null |
| `listingId` | integer | not null |

* Sequelize `belongsTo` `Users` association
* Sequelize `belongsTo` `Listings` association
