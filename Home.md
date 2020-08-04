Welcome to the the-godmother wiki!

## Set-up notes

Key environment variables: 
* config - set sign-up period
* role = 3 makes you a godmother

Observations:
* email address sending does currently not work
* email address confirmation link needs to be collected from logs

### Mike's notes from setting up the docker file
Getting The-Godmother to Run:
* I used Ruby 2.7.1
* I deleted the gemlock file in order to allow "install" to install 
  *  in config/environments/development.rb: 
        config.x.basic.registration_open = true
*  I needed to manually update my user in the SQLite ( assuming your userid is 1) :

       sqlite3 db/development.sqlite3 

    `update people set role=3 where id=1;`

    `update people set password_digest='y2$d8W0ST9bWsiNCs.m22v0GefVMFcCBLBL/5r8tj7zSjLH28I6rJli2' where id=1;`

    (that's "password" in a 12-round bcrypt....)


