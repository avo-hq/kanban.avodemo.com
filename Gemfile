source "https://rubygems.org"

# Bundle edge Rails instead: gem "rails", github: "rails/rails", branch: "main"
gem "rails", "~> 8.1.4"
# json 3 reads a JSON column that repeats a key as nil, and older Avo 4 releases could write those.
gem "json", "< 3"
# The original asset pipeline for Rails [https://github.com/rails/sprockets-rails]
gem "sprockets-rails"
# Use sqlite3 as the database for Active Record
gem "sqlite3", ">= 1.4"
# Use the Puma web server [https://github.com/puma/puma]
gem "puma", ">= 5.0"
# Use JavaScript with ESM import maps [https://github.com/rails/importmap-rails]
gem "importmap-rails"
# Hotwire's SPA-like page accelerator [https://turbo.hotwired.dev]
gem "turbo-rails"
# Hotwire's modest JavaScript framework [https://stimulus.hotwired.dev]
gem "stimulus-rails"
# Build JSON APIs with ease [https://github.com/rails/jbuilder]
gem "jbuilder"
# Use Redis adapter to run Action Cable in production
# gem "redis", ">= 4.0.1"

# Use Kredis to get higher-level data types in Redis [https://github.com/rails/kredis]
# gem "kredis"

# Use Active Model has_secure_password [https://guides.rubyonrails.org/active_model_basics.html#securepassword]
# gem "bcrypt", "~> 3.1.7"

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem "tzinfo-data", platforms: %i[ windows jruby ]

# Reduces boot times through caching; required in config/boot.rb
gem "bootsnap", require: false

# Use Active Storage variants [https://guides.rubyonrails.org/active_storage_overview.html#transforming-images]
# gem "image_processing", "~> 1.2"

group :development, :test do
  # See https://guides.rubyonrails.org/debugging_rails_applications.html#debugging-with-the-debug-gem
  gem "debug", platforms: %i[ mri windows ], require: "debug/prelude"

  # Static analysis for security vulnerabilities [https://brakemanscanner.org/]
  gem "brakeman", require: false

  # Omakase Ruby styling [https://github.com/rails/rubocop-rails-omakase/]
  gem "rubocop-rails-omakase", require: false
end

group :development do
  gem "annotaterb"
  # Use console on exceptions pages [https://github.com/rails/web-console]
  gem "web-console"
end

group :test do
  # Use system testing [https://guides.rubyonrails.org/testing.html#system-testing]
  gem "capybara"
  gem "selenium-webdriver"
end

gem "avo", "> 4.0.10"

source "https://packager.dev/avo-hq/" do
  gem "avo-dashboards"
  gem "avo-menu"
  gem "avo-advanced_search"
  gem "avo-authorization"
  gem "avo-record_reordering"
  gem "avo-scopes"
  gem "avo-custom_controls"
  gem "avo-dynamic_filters"
  gem "avo-nested"
  gem "avo-kanban"
end

# avo-dynamic_filters 4.5 configures Ransack at boot without requiring it, so development fails without this.
gem "ransack"
gem "devise", "~> 5.0"
gem "progressbar", "~> 1.13"
gem "dotenv-rails", "~> 2.8", ">= 2.8.1"
gem "factory_bot_rails", "~> 6.2"
gem "faker", "~> 3.1", ">= 3.1.1"

gem "tailwindcss-rails", "~> 3.0"

gem "pagy"
gem "whenever"

# gem "rorvswild", "~> 1.10"
