# Welcome to the the-godmother wiki!

## Set-up notes

### Key environment variables
* config - set sign-up period
* role = 3 makes you a godmother

### Observations
* email address sending does currently not work
* email address confirmation link needs to be collected from logs

### Prerequisites for development

It is recommended to use Docker to work with the project.

1. Clone this repo.
1. Copy `master.key` to `config/master.key`. Ask a friendly admin for the key :)
1. Build and start the services: `docker-compose up --build`. You don't need the `--build` argument, if you already created the image.
1. In another window, create a new godmother user: `docker compose exec web rake godmother:create`
1. Browse to `http://localhost:3000/people` and login with your email address and password.

### Production setup (tbd.)
1. Add production credentials to encrypted file `config/credentials.yml.enc`. Edit this file using the development container and the following command: `EDITOR=vim rails credentials:edit`.
1. Clone this repo.
1. Run `cp -n .env.example .env` and set production db credentials. The credentials need to match those in `config/credentials.yml.enc`.
1. Build and start the services: `docker-compose up -f docker-compose.production.yml --build -d`.
1. Create a new godmother user: `docker compose exec web rake godmother:create`.
