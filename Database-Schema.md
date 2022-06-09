Schema of the PostgresQL database

## Users
column name | data type | details
-- | -- | --
id | integer | not null, primary key
username | string(100) | not null, unique
password | string.binary | not null
isOwner | boolean | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* username must have unique values

## RestaurantShelfs
column name | data type | details
-- | -- | --
id | integer | not null, primary key
name | string | not null
status | boolean | not null
userId | integer | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* userId references users.id

## Restaurants
column name | data type | details
-- | -- | --
id | integer | not null, primary key
name | string(255) | not null
description | text | not null
ownerId | integer | unique
restaurantShelfId | integer | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* ownerId references users.id
* restaurantShelfId references restaurantShelfs.id



## MenuItems
column name | data type | details
-- | -- | --
id | integer | not null, primary key
name | string | not null
description | text | not null
restaurantId | integer | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* restaurantId references restaurants.id


## Reviews
column name | data type | details
-- | -- | --
id | integer | not null, primary key
restaurantId | integer | not null
userId | integer | not null
review | text | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* restaurantId references restaurants.id
* userId references users.id
