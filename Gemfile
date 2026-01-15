source 'https://rubygems.org'

gem 'rails', '~> 7.2.3'
gem 'sprockets-rails'
gem 'pg', '~> 1.1'
gem 'puma', '>= 5.0'

gem 'turbo-rails'
gem 'stimulus-rails'

# gem 'redis', '>= 4.0.1'

gem 'tzinfo-data', platforms: %i[ windows jruby ]

gem 'bootsnap', require: false

# Use Active Storage variants [https://guides.rubyonrails.org/active_storage_overview.html#transforming-images]
# gem 'image_processing', '~> 1.2'

group :development, :test do
  gem 'debug', platforms: %i[ mri windows ], require: 'debug/prelude'

  gem 'brakeman', require: false

  gem 'rubocop-rails-omakase', require: false
end

group :development do
  gem 'web-console'
end

group :test do
  gem 'capybara'
  gem 'selenium-webdriver'
end
