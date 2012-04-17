Take picture of whiteboard in E-20 Paterno and work from there.

## # Development vs Production
ENV["RAILS_ENV"] defines the Rails environment (production, development, test, and so on) that Rails will run under.

The default environment is **development**.  This uses the config/environments/development.rb file to determine server settings.

The main difference between production and development is that the pages are usually not cached (config.cache_classes = false) in the development configuration file.  
This allows **pages to be reloaded without a server restart in development** mode.