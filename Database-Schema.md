Schema of the PostgresQL database

## Users
column name | data type | details
-- | -- | --
id | integer | not null, primary key
username | string(100) | not null, unique
password | string.binary | not null
restaurantShelfId | integer | not null
restaurantOwnerId | integer | not null
created_at | datetime | not null
updated-at | datetime | not null
* username must have unique values

## Restaurants
column name | data type | details
-- | -- | --
id | integer | not null, primary key
name | string(255) | not null
ownerId | integer 
created_at | datetime | not null
updated-at | datetime | not null
* ownerId references users.restaurantOwnerId

## MenuItems
column name | data type | details
-- | -- | --
id | integer | not null, primary key
name | string | not null
description | text | not null
restaurantId | integer | not null
created_at | datetime | not null
updated-at | datetime | not null
* restaurantId references restaurants.id


## RestaurantShelfs
column name | data type | details
-- | -- | --
id | integer | not null, primary key
name | string | not null
restaurantId | integer | not null
userId | integer | not null
status | boolean | not null
created_at | datetime | not null
updated-at | datetime | not null
* restaurantId references restaurants.id

## Reviews
column name | data type | details
-- | -- | --
id | integer | not null, primary key
restaurantId | integer | not null
userId | integer | not null
review | text | not null
created_at | datetime | not null
updated-at | datetime | not null
* restaurantId references restaurants.id
* userId references users.id
