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
created_at | datetime | not null
updated-at | datetime | not null
