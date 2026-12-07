# frozen_string_literal: true

source 'https://rubygems.org'

ruby RUBY_VERSION

DECIDIM_VERSION = { git: 'https://github.com/openpoke/decidim.git', branch: 'release/0.31-stable' }.freeze

gem 'decidim', DECIDIM_VERSION
gem 'decidim-file_authorization_handler', '~> 0.31.6.1'
gem 'decidim-initiatives', DECIDIM_VERSION
gem 'decidim-cdtb', '~> 0.5.5'
gem 'decidim-decidim_awesome', github: 'decidim-ice/decidim-module-decidim_awesome', branch: 'release/0.31-stable'

gem 'geocoder'
gem 'sassc'

# Needed to fix: NameError: uninitialized constant WickedPdf
gem 'wicked_pdf'

gem 'daemons'
gem 'delayed_job_active_record'
gem 'whenever', require: false

gem 'figjam', '~> 2.0.1'
gem 'puma-daemon', '~> 0.5.0', require: false
gem 'uglifier', '>= 4.0.0'

group :development, :test, :staging do
  gem 'bootsnap'
  gem 'byebug', platform: :mri
  gem 'decidim-dev', DECIDIM_VERSION
  gem 'brakeman', require: false
end

group :development, :test do
  gem 'letter_opener_web'
end
