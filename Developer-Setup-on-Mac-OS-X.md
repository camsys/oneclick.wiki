## Prerequisites
+ git
+ postgres
+ postgis
+ nodejs (optional)

Install all of your prequisites using [homebrew](http://brew.sh/)
`brew install git postgres postgis`

You can optionally download and install [nodejs](https://nodejs.org/en/download/)

## Install Ruby
Install rbenv
```
brew install rbenv ruby-build
```

Add rbenv to bash so that it loads every time you open a terminal
```
echo 'if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi' >> ~/.bash_profile
source ~/.bash_profile
```

Install Ruby
```
rbenv install 2.1.7
rbenv global 2.1.7
ruby -v
```

## Install Postgres
Log into Postgres
```psql postgres```

Once you're logged in, create the one click databases
```
create database oneclick;
create database oneclick_test;
```

Finally exit Postgres
```
\q
```
