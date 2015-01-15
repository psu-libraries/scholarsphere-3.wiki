Steps to get ScholarSphere to run in the fedora-4/develop branch.

Update your fedora.yml to look like this. Notice the new base_path setting!

    development:
      user: fedoraAdmin
      password: fedoraAdmin
      url: http://127.0.0.1:8983/fedora/rest
      base_path: /dev
    test:
      user: fedoraAdmin
      password: fedoraAdmin
      url: http://localhost:8983/fedora/rest
      base_path: /test
    production:
      user: _USER_
      password: _PASSWORD_
      url: http://_HOST_:_PORT_/_fedora_production_instance_
      base_path: _BASE_PATH_


Getting your jetty properly configured. Notice the scholarsphere:jetty:config task which works around a potential bug in hydra-core:

    bundle exec rake jetty:stop
    bundle exec rake jetty:clean
    bundle exec rake scholarsphere:jetty:config 
    bundle exec rake jetty:start


Make sure you migrate your database (for both, development and test)

    bundle exec rake db:migrate
    bundle exec rake db:test:prepare

