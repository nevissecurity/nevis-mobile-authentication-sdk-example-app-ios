source "https://rubygems.org"

gem "fastlane", "~> 2"

group :development do
	gem "rubocop", "~> 1.93.0", require: false
end

plugins_path = File.join(File.dirname(__FILE__), "fastlane", "Pluginfile")
eval_gemfile(plugins_path) if File.exist?(plugins_path)
