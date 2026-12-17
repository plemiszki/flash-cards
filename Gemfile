source 'https://rubygems.org'

git_source(:github) do |repo_name|
  repo_name = "#{repo_name}/#{repo_name}" unless repo_name.include?("/")
  "https://github.com/#{repo_name}.git"
end

ruby '4.0.10'

gem 'rails'
gem 'pg'

gem 'activerecord_json_validator'
gem 'bootstrap-sass'
gem 'clearance'
gem 'cloudinary'
gem 'dotenv'
gem 'httparty'
gem 'jbuilder'
gem 'jquery-rails'
gem 'jquery-ui-rails'
gem 'pry-rails'
gem 'puma'
gem 'redis'
gem 'sassc-rails'
gem 'sidekiq'
gem 'uglifier'
gem 'vite_rails'

group :test do
  gem 'rspec-rails'
end

group :development, :test do
  gem 'dotenv-rails'
end

group :development do
  gem 'listen'
end

group :production do
  gem 'rails_12factor'
end

gem 'tzinfo-data', platforms: [:mingw, :mswin, :x64_mingw, :jruby]
