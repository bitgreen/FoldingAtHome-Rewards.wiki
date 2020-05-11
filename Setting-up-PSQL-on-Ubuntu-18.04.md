```bash
sudo apt-get update
sudo apt-get install postgresql postgresql-contrib -y
su - postgres
```
The server user will be switched from root to postgres. You can access the Postgres shell by running:
`psql`

```
createuser --interactive --pwprompt
  Enter name of role to add: username 
  Enter password for  new role:  
  Enter it again:  
  Shall the new role be a superuser?  (y/n) y
```

#### (only required if you want to view the data from an external device)
```bash
nano /etc/postgresql/10/main/postgresql.conf
```
change the following from `#listen_addresses = 'localhost'` to `listen_addresses =  '*'`
```bash
nano /etc/postgresql/10/main/pg_hba.conf
```
Modify the following section:
```
#IPv4 local connections:
host    all             all             127.0.0.1/32            md5
```
To this:
```
#IPv4 local connections:
host    all             all 0.0.0.0/0 md5
```
Allow port 5432 through the firewall before restarting postgresql
```bash 
sudo ufw allow 5432/tcp
sudo systemctl restart postgresql
```


# running postgre-setup
```
sudo apt-get jq cowsay -y
./postgre-setup.sh
``` 