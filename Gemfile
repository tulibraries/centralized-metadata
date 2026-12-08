source "https://rubygems.org"
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

# Bundle edge Rails instead: gem "rails", github: "rails/rails", branch: "main"
gem "rails", "~> 8.1"

gem "active_model_serializers"
gem "api-pagination", "~> 7.1"
gem "cgi", ">= 0.4.2"
gem "json", "~> 2.21"
gem "kaminari", "~> 1.3"
gem "mutex_m"
gem "nokogiri", "1.19.7"
gem "okcomputer"
gem "ostruct"
gem "pg"
gem "propshaft"
gem "puma"
gem "rake"
gem "rswag"
gem "traject"
gem "unf_ext", "0.0.9.1"

# Use JavaScript with ESM import maps.
gem "importmap-rails"

# Use Dart Sass to build application CSS.
gem "dartsass-rails"

# Build JSON APIs with ease [https://github.com/rails/jbuilder]
# gem "jbuilder"

# Use Redis adapter to run Action Cable in production
# gem "redis", "~> 4.0"

# Use Kredis to get higher-level data types in Redis [https://github.com/rails/kredis]
# gem "kredis"

# Use Active Model has_secure_password [https://guides.rubyonrails.org/active_model_basics.html#securepassword]
# gem "bcrypt", "~> 3.1.7"

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem "tzinfo-data", platforms: %i[ mingw mswin x64_mingw jruby ]

# Reduces boot times through caching; required in config/boot.rb
gem "bootsnap", require: false

# Use Active Storage variants [https://guides.rubyonrails.org/active_storage_overview.html#transforming-images]
# gem "image_processing", "~> 1.2"

# Use Rack CORS for handling Cross-Origin Resource Sharing (CORS), making cross-origin AJAX possible
# gem "rack-cors"

group :development, :test do
  # See https://guides.rubyonrails.org/debugging_rails_applications.html#debugging-with-the-debug-gem
  gem "byebug", platform: :mri
  gem "capybara"
  gem 'database_cleaner-active_record'
  gem "debug", platforms: %i[ mri mingw x64_mingw ]
  gem "pry-rails"
  gem "rspec-rails"
  gem "simplecov", require: false
  gem "simplecov-lcov", require: false
end

group :development do
  # Speed up commands on slow machines / big apps [https://github.com/rails/spring]
  # gem "spring"
end
