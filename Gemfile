source 'https://rubygems.org'

gemspec

gem "fat_free_crm", git: 'https://github.com/fatfreecrm/fat_free_crm.git', branch: "master"
gem 'responds_to_parent2', git: 'https://github.com/fatfreecrm/responds_to_parent.git' # Forked as https://github.com/zendesk/responds_to_parent/pull/7 never landed
gem 'acts_as_commentable', git: 'https://github.com/fatfreecrm/acts_as_commentable.git'

group :development, :test do
  gem "jquery-rails" # jquery-rails is used by the dummy application
  gem "factory_bot_rails"
  gem "byebug" unless ENV["CI"]
end
