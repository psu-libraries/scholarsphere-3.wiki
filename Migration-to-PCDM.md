This is very WIP.

* Gemfile
  * sufia master
  * remove hydra-collections
  * remove any pinned versions of Hydra-based gems
  * use `kaminari_route_prefix` instead of jcoyne's fork of Kaminari
* app/models
  * basically, just make these look like .internal_test_app in Sufia
  * rename your GenericFile class to FileSet
* bundle exec rails g curation_concerns:work GenericWork
  * this may fail on `config/initializers/curation_concerns.rb`
  * copy from Sufia's .internal_test_app as needed

# Testing Setup

Can't recommend strongly enough that you use factories via FactoryGirl. If you're not, you may want to consider refactoring your current test suite to use them.