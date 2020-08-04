# Welcome to the the-godmother wiki!

## Set-up notes

### Key environment variables
* config - set sign-up period
* role = 3 makes you a godmother

### Observations
* email address sending does currently not work
* email address confirmation link needs to be collected from logs

### Prerequisites

- Ruby >= 2.7.1
- [Ruby Gems](https://rubygems.org)
- [Ruby Bundler](https://bundler.io)
- [Sqlite](https://sqlite.org/index.html)

## Setup with Docker

You can use Docker to easily build and run the container.  If we want to add, say, PostgreSQL, it's easily added to the docker-compose.yaml (lots of good info at: https://docs.docker.com/compose/rails/)

1. Clone this repo
1. docker-compose build
1. docker-compose up
1. In another window:
    1. docker-compose run web rake db:create
    1. docker-compose run web bin/rails db:migrate RAILS_ENV=development 
1. In order to get things working as an admin I needed to:
    1. Browse to the running service and create a new mentor
    1. Steal the verification link URL from the logs (i.e. http://localhost:3000/verify_email/vyVpSqHmS6cGbyJvw2bEVc7J ) and browse there
    1. Make your user an admin with password 'password'
        1. docker-compose run web sqlite3 /myapp/db/development.sqlite3 
        1. update people set role=3 where id=1;
        1. update people set password_digest='$2y$12$d8W0ST9bWsiNCs.m22v0GefVMFcCBLBL/5r8tj7zSjLH28I6rJli2' where id=1;
        1. update people set name='MyName' where id=1;
1. Browse to /people and login with your email address and password 'password'




