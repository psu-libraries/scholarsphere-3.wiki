Rack middleware is a way to filter a request and response coming into your application.  This can beuseful to see what request are completeing or not completing within a timely manner.

Here is a presentation about middleware: http://railscasts.com/episodes/151-rack-middleware

This example was adapted from here: http://rubyforge.org/pipermail/mongrel-unicorn/2011-December.txt

To run with middleware you need to complete two step: 
1.  Create a middleware class
2.  Register the class as middleware


***

**1) Create a Middleware class and locate it within config/initializers**
The one below would be located in config/initializers/log_before_timeout.rb
```
class LogBeforeTimeout < Struct.new(:app)
 
  def call(env)
    path = env["PATH_INFO"]
    qs = env["QUERY_STRING"] and path = "#{path}?#{qs}"
    env["rack.logger"].warn "START #{path}"
    app.call(env)
  ensure
    env["rack.logger"].warn "FINISH #{path}"
  end
end
```

***

2) Register the middleware in config/application.rb
Add a line to the application.rb to define your middleware class for use.

```
 module ScholarSphere
   class Application < Rails::Application
    config.middleware.use 'LogBeforeTimeout'
```
