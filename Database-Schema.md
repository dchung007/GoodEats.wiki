Schema of the PostgresQL database


column name | data type | details
-- | -- | --
id | integer | not null, primary key
username | string | not null,
email | string | not null, indexed, unique
created_at | datetime | not null
updated-at | datetime | not null

* index on email, unique: true
* userId references users table
* fauxTweetId references fauxtweets table
* fauxCommentId references fauxcomments table
* Unique index on [userId, fauxTweetId]
* Unique index on [userId, fauxCommentId]

## Users
column name | data type | details
-- | -- | --
id | integer | not null, primary key
username | string | not null,
password | string | not null
restaurantShelfId | integer | not null
restaurantOwnerId | boolean
created_at | datetime | not null
updated-at | datetime | not null


## Restaurant
column name | data type | details
-- | -- | --
id | integer | not null, primary key
name | string | not null
created_at | datetime | not null
updated-at | datetime | not null

## MenuItem
column name | data type | details
-- | -- | --
id | integer | not null, primary key
name | string | not null
description | text | not null
created_at | datetime | not null
updated-at | datetime | not null

## RestaurantShelf
column name | data type | details
-- | -- | --
id | integer | not null, primary key
name | string | not null
restaurantId | integer | not null
status | boolean | not null
created_at | datetime | not null
updated-at | datetime | not null

## Reviews
column name | data type | details
-- | -- | --
id | integer | not null, primary key
restaurantId | integer | not null
userId | integer | not null
review | text | not null
created_at | datetime | not null
updated-at | datetime | not null