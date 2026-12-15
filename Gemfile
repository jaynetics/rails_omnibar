source 'https://rubygems.org'

# Specify your gem's dependencies in rails_omnibar.gemspec
gemspec

group :development, :test do
  gem 'actionmailer', '>= 6.0' # needed for devise
  gem 'activeadmin', '~> 4.0.0.beta13' # to test activeadmin integration
  gem 'activerecord', '>= 6.0' # only needed for #use_record_search
  gem 'importmap-rails' # needed for activeadmin
  gem 'capybara', github: 'teamcapybara/capybara' # use published gem after #2865 is fixed
  gem 'csv' # needed for activeadmin, standalone on Ruby >= 3.4
  gem 'debug'
  gem 'devise', '~> 5.0' # to test auth feature
  gem 'factory_bot_rails', '~> 6.0'
  gem 'puma', '~> 6.0'
  gem 'rake', '~> 13.2'
  gem 'rspec-rails', '~> 6.0'
  gem 'selenium-webdriver', '~> 4.22'
  gem 'sqlite3', '~> 2.1'
end
