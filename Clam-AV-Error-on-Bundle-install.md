If you get the following error when you bundle install:

```
Fetching clamav 0.4.1
Installing clamav 0.4.1 with native extensions
Gem::Ext::BuildError: ERROR: Failed to build gem native extension.

    current directory: /Users/cam156/.rbenv/versions/2.3.3/lib/ruby/gems/2.3.0/gems/clamav-0.4.1/ext/clamav
/Users/cam156/.rbenv/versions/2.3.3/bin/ruby -r ./siteconf20180313-51478-u4j8nm.rb extconf.rb
checking for clamav.h... no
*** extconf.rb failed ***
Could not create Makefile due to some reason, probably lack of necessary
libraries and/or headers.  Check the mkmf.log file for more details.  You may
need configuration options.

Provided configuration options:
	--with-opt-dir
	--without-opt-dir
	--with-opt-include
	--without-opt-include=${opt-dir}/include
	--with-opt-lib
	--without-opt-lib=${opt-dir}/lib
	--with-make-prog
	--without-make-prog
	--srcdir=.
	--curdir
	--ruby=/Users/cam156/.rbenv/versions/2.3.3/bin/$(RUBY_BASE_NAME)
	--with-clamav-dir
	--without-clamav-dir
	--with-clamav-include
	--without-clamav-include=${clamav-dir}/include
	--with-clamav-lib
	--without-clamav-lib=${clamav-dir}/lib

To see why this extension failed to compile, please check the mkmf.log which can be found here:

  /Users/cam156/.rbenv/versions/2.3.3/lib/ruby/gems/2.3.0/extensions/x86_64-darwin-17/2.3.0-static/clamav-0.4.1/mkmf.log

extconf failed, exit code 1

Gem files will remain installed in /Users/cam156/.rbenv/versions/2.3.3/lib/ruby/gems/2.3.0/gems/clamav-0.4.1 for inspection.
Results logged to /Users/cam156/.rbenv/versions/2.3.3/lib/ruby/gems/2.3.0/extensions/x86_64-darwin-17/2.3.0-static/clamav-0.4.1/gem_make.out

An error occurred while installing clamav (0.4.1), and Bundler cannot continue.
Make sure that `gem install clamav -v '0.4.1'` succeeds before bundling.
```

Then run this command:

```
gem install clamav -- --with-clamav-include=/usr/local/Cellar/clamav/0.99.2_1/include --with-clamav-lib=/usr/local/Cellar/clamav/0.99.2_1/lib --with-cppflags=-I/usr/local/opt/openssl/include
```

solution found here: https://github.com/eagleas/clamav/issues/8