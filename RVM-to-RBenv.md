1. If RVM is installed, remove it, otherwise goto step 2.

    remove rvm: `rvm implode`

    remove some residual files: `sudo rm /etc/rvmrc ~/.rvmrc /etc/profile.d/rvm.sh && rm -rf ~/.rvm`
    
    remove any rvm references: `vi ~/.bash_profile ~/.bashrc`    

    remove any rvm references: `sudo vi /ect/profile`

    shutdown your terminal

2. Install rbenv and setup environment

   Follow instructions at [https://github.com/sstephenson/rbenv](https://github.com/sstephenson/rbenv)

3. Install ruby and bundler (the version is an example, `rbenv install --list` for complete list)
    ```
    rbenv install 2.0.0-p353
    rbenv global 2.0.0-p353
    rbenv rehash
    gem install bundler
    rbenv rehash
    ```

4. [Optional] You will need to run bundle exec before each command.  You may locally alias your commands to         include bundle exec, but you need to remember to use bundle exec on the servers.
You can add these lines to your ~/.bash_aliases
   ```
   alias be="bundle exec"
   alias rake="be rake"
   alias rails="be rails"
   alias rspec="be rspec"
   alias cap="be cap"
   ```

Or you can try using binstubs, [https://github.com/sstephenson/rbenv/wiki/Understanding-binstubs](https://github.com/sstephenson/rbenv/wiki/Understanding-binstubs)