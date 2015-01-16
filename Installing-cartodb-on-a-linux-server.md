###Server

1. Configure a vps with linux Ubuntu 12.04 (Precise) LTS Bare OS

2. Copy the content of https://github.com/mtwestra/cartodb-linux to the root directory

3. Run `install-cartodb.sh`

4. Halfway, the install script stalls at the postgres prompt. To get out, type 'exit' followed by enter

5. At the end of the install script, the system parts are started.

Starting only the rails app:
```
cd /usr/local/src/cartodb
bundle exec rails s -d -p 3000
````
### Checking if all the processes run:
* postgres
`sudo service postgresql status`

* redis
`redis-cli ping` responds with 'PONG', will run on port 6379

or: `ps -ef|grep redis-server`
redis-server
* sql api
list node processes: `ps -ef|grep node` (don't get confused by the grep process item itself)

* windshaft
list node processes: `ps -ef|grep node` (don't get confused by the grep process item itself)

* rails app

###Browser

1. The settings use user=monkey and subdomain=monkey. This means that the server expects to run from `http://monkey.localhost.lan:3000/`. To accomplish this, add an entry to /etc/hosts to forward this address to your VPS, for example: 

`xx.xxx.xx.xxx monkey.localhost.lan`

2. Go to `http://monkey.localhost.lan:3000/dashboard` in the browser, and use the username and password as set in the settings file (in this case, both are 'monkey'). You should be able to login to the cartodb dashboard now.


### pgAdmin
You can use pgAdmin3 to connect to the guest, to see what is going on in the postgresql database. Settings:
```
name: whatever you like
host: your vps name
port: 5432
Maintenance database: postgres
username: postgres
password: empty (no really, empty)
```

### Configuration
Configure the application constants:

`mv config/app_config.yml.sample config/app_config.yml`

`vim config/app_config.yml`

Configure your postgres database connection details:

`mv config/database.yml.sample config/database.yml`

`vim config/database.yml`