The best approach to develop your own WebYast module is to run WebYast directly from Git sources.

Downloading and Installing WebYast
----------------------------------

1. Create your own fork of the WebYast Git repository, use [this link](https://github.com/webyast/webyast/fork).

1. Download your copy using `git clone git@github.com:<your_github_login>/webyast.git`

1. Install all WebYast dependencies, the easiest way is just installing WebYast from RPMs in parallel to the Git checkout as the RPMs will pull all needed packages and set permissions properly.

1. Install additional development packages:
`zypper in rubygem-mocha rubygem-gettext rubygem-factory_girl_rails rubygem-restility rubygem-nokogiri`

1. Set the permissions to allow you using the YaST DBus service, run `/usr/sbin/grantwebyastrights --action grant --user <your_login>` as *root*.


Running WebYast from Git
------------------------

1. Go to `webyast/` subdirectory in your Git checkout: `cd webyast/webyast`

1. Run database migrations: `RAILS_ENV=development rake db:migrate`

1. Run `rails server` to start WebYast locally
*(Note: WebYast will use by default port 3000, if it is already in use add `--port` option and specify a different port number.)*

1. Connect to [http://localhost:3000](http://localhost:3000) from a browser, you should see the WebYast login screen.

Structure of a Plugin
---------------------

`TODO`

Writing Tests
-------------

`TODO`

Packaging
---------

`TODO`


Documentation
-------------

- [Programming Ruby](http://www.ruby-doc.org/docs/ProgrammingRuby/) - A nice introduction to Ruby
- [Ruby Documentation](http://www.ruby-doc.org/) - Ruby core and standard libraries, see the version specific documentation, e.g. [Ruby 1.8.7](http://www.ruby-doc.org/core-1.8.7/), [Ruby 1.9.3](http://www.ruby-doc.org/core-1.9.3/) or [Ruby 2.0](http://www.ruby-doc.org/core-2.0/)
- [Ruby on Rails Guides](http://guides.rubyonrails.org/) - RoR introduction
- [Ruby on Rails API](http://apidock.com/rails/browse) - RoR API description
- [Haml](http://haml.info/) - alternative view template format, WebYast supports both Erb and Haml
- [jQuery API](http://api.jquery.com/) - JavaScript framework