Remove rvm/ and its subdirectories
rvm implode

Remove gem
gem uninstall rvm

So other cleanup:
Edit your PATH to remove  traces of rvm ;  check .bashrc, .profile, .bash_profile
rm ~/.rvmrc