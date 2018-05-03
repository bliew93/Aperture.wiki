Schema

## users
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
username        | string    | not null, indexed, unique
password_digest | string    | not null
avatar_img      | string    | not null
session_token   | string    | not null, indexed, unique
location_id     | integer   | not null, indexed

## follows
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
user_id         | integer   | not null, indexed, unique
followee_id     | integer   | not null, indexed

## photos
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
user_id         | integer   | not null, indexed, unique
image_url       | string    | not null (stored in AWS S3)
body            | string    | not null
category        | string    | not null, indexed
views           | integer   | not null
location_id     | integer   | not null
heart           | boolean   | not null, default: false

## location
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
location_name   | string    | not null
longitude       | integer   | not null 
latitude        | integer   | not null






