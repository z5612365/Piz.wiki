
## PostgreSQL
https://www.postgresql.org/download/linux/ubuntu/

### Install
```
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | \
  sudo apt-key add -
sudo apt-get update
```

`
apt-get install postgresql-9.6
`

## Psycopg
(Python Connect PostgreSQL Tool)

http://initd.org/psycopg/download/

`mkvirtualenv myenv --python=python3.5`

`pip3.5 install psycopg2`


## virtualenvwrapper
(To manage python development environments)
### Install
`sudo pip3.5 install virtualenvwrapper`

`mkdir $HOME/.local/virtualenvs`

`gedit ~/.bashrc` add this stuff
```
export VIRTUALENV_USE_DISTRIBUTE=1                                                           
export WORKON_HOME=$HOME/.local/virtualenvs              
if [ -e $HOME/.local/bin/virtualenvwrapper.sh ];then                                                                                                        
    source $HOME/.local/bin/virtualenvwrapper.sh                                                                                                         
else if [ -e /usr/local/bin/virtualenvwrapper.sh ];then                                                                                                     
    source /usr/local/bin/virtualenvwrapper.sh                                                                                                        
    fi                                                                                                                                                     
fi                                                                                                                                                          
export PIP_VIRTUALENV_BASE=$WORKON_HOME                                                                                                                     
export PIP_RESPECT_VIRTUALENV=true
```

run virtualenvwrapper: `source ~/.bashrc`

### Instruction

* create env： `mkvirtualenv [env name]`
* remove env： `rmvirtualenv [env name]`
* run env： `workon [env name]`
* exit env: `deactivate`
* list all env： `workon` or `lsvirtualenv -b`










