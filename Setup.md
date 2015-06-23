## Environment Setup
### Ubuntu 14.04
0. Install prerequisites
    - Run in terminal:
    ````
    sudo apt-get install autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g-dev libncurses5-dev libffi-dev libgdbm3 libgdbm-dev
    ````

1. Install rbenv, Ruby, Rails
    ````
    git clone https://github.com/sstephenson/rbenv.git .rbenv
    echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
    echo 'eval "$(rbenv init -)"' >> ~/.bashrc
    exec $SHELL

    git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
    echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bashrc
    exec $SHELL

    git clone https://github.com/sstephenson/rbenv-gem-rehash.git ~/.rbenv/plugins/rbenv-gem-rehash

    rbenv install 2.2.2
    rbenv global 2.2.2
    ruby -v
    gem install rails -v 4.2.1
    gem install bundler
    ````

2. Install Posgres
    - Run:
    ````
    sudo apt-get update
    sudo apt-get install libpq-dev postgresql postgresql-contrib
    gem install pg
    ````

3. Create a database for WhyVote
    - On Ubuntu, you must create the Postgres user "whyvote" in order to create a database:
    ````
    sudo -u postgres createuser --superuser $USER
    createdb whyvote_development
    ````

4. Install NodeJS and Java (more dependencies)
    - Run these commands in the terminal:
    ````
    sudo apt-get install nodejs
    sudo apt-get install openjdk-7-jdk
    apt-cache search jdk
    echo 'export JAVA_HOME=/usr/lib/jvm/java-7-openjdk' >> ~/.bashrc
    echo 'export PATH=$PATH:/usr/lib/jvm/java-7-openjdk/bin' >> ~/.bashrc
    ````

5. Install/Setup Rubymine (optional, recommended)
    - [RubyMine](https://www.jetbrains.com/student/) is free for students, but you have to provide them with proof (I think a transcript will do)
    - Can get by with the trial version for now
    ````
    cd ~/Downloads
    sudo mkdir -p /opt/RubyMine
    sudo tar -zxvf **YOUR_RUBY_ZIP_FILE** --strip-components 1 -C /opt/RubyMine
    sudo chown -R root:root /opt/RubyMine
    sudo /opt/RubyMine/bin/rubymine.sh &
    ````
    - Go to `Tools > Bundler > Install` to install project dependencies

6. Migrate database
    - In RubyMine, go to `Tools > Run Rake Task` and type `db:migrate`
    - May need to reload rake tasks.


### OSX
1. Install Homebrew
    - If you have [MacPorts](https://www.macports.org/), that's fine too
    - Otherwise, follow the instructions on [Homebrew](http://brew.sh/)


2. Install rbenv
    - Allows us to be flexible with our Ruby versions
    - By default OSX has Ruby installed, but we won't be using that
    - In your terminal, run:
    ````
    brew update
    brew install rbenv ruby-build
    eval "$(rbenv init -)"
    ````
    - Add rbenv to your `PATH`. You can do this by adding `export PATH=$HOME/.rbenv/bin:$PATH` to your `~/.profile` file


3. Install Ruby and Rails
    - Once rbenv is installed, install ruby by entering this into the terminal:
    ````
    rbenv install 2.2.2
    rbenv global 2.2.2
    ````
    - Then to install rails, run `sudo gem install rails -v 4.2.1`


4. Install Posgres
    - Go to [Postgres.app](http://postgresapp.com/) and follow the Quick Installation Guide
    - Then in your terminal, run:
    ````
    sudo ARCHFLAGS="-arch x86_64" gem install pg -- --with-pg-config=/Applications/Postgres.app/Contents/Versions/9.4/bin/pg_config
    ````
    - NOTE: We're assuming you're installing v.9.4


5. Create a database for WhyVote
    - Assuming all went well in step 4, and that you have Postgres in your `PATH`, run `createdb whyvote_development` in your terminal


6. Install Rubymine (optional, recommended)
    - [Rubymine](https://www.jetbrains.com/student/) is free for students, but you have to provide them with proof (I think a transcript will do)