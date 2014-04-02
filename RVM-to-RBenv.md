1. Remove RVM
    Go to Home directory
    ```
    rvm implode
    sudo rm /etc/rvmrc ~/.rvmrc /etc/profile.d/rvm.sh
    ```
    `edit ~/.bash_profile ~/.bashrc` and remove any rvm references    

    `sudo vi /ect/profile` and remove any rvm rerences

    shutdown your terminal

1. Install RBenv
    ```
    brew update
    brew install rbenv ruby-build
    ```

    `vi ~/.bashrc` add to the end `eval "$(rbenv init -)"`

    ```
    . ~/.bashrc
    rbenv install ruby 2.0.0-p353
    rbenv rehash
    gem install bundler
    rbenv rehash
    rbenv global 2.0.0-p353
    ```

3. [Optional] You will need to run bundle exec before each command.  You may locally alias your commands to         include bundle exec, but you need to remember to use bundle exec on the servers.
You can add these lines to your ~/.bash_aliases
   ```
   alias be="bundle exec"
   alias rake="be rake"
   alias rails="be rails"
   alias rspec="be rspec"
   alias cap="be cap"
   ```  