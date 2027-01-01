# frozen_string_literal: true

source "https://rubygems.org"

# Specify your gem's dependencies in atrea_control.gemspec
gemspec

gem "pry"
gem "rake", "~> 13.0"
gem "rspec", "~> 3.13"
gem "rubocop", "~> 1.88", require: false
gem "rubocop-rspec", "~> 3.10", require: false
group :test do
  # 1.4+ requires Ruby >= 3.4, CI still tests 3.3
  gem "simplecov", "~> 1.3.3", require: false
  gem "webmock", "~> 3.26"
end
