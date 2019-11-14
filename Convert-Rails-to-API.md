# Remove Devise
1. Remove gems from Gemfile
``` ruby
gem 'devise'
gem 'devise-token_authenticatable', '~> 1.1.0'
gem 'omniauth', '~> 1.9.0'
gem 'omniauth-github', github: 'intridea/omniauth-github'
```
2. Remove Devise actions from ApplicationController
``` ruby
  before_action :configure_permitted_parameters, if: :devise_controller?

  def configure_permitted_parameters
    devise_parameter_sanitizer.permit(:sign_up, keys: [:username])
  end
```
3. Remove Devise options from User model
``` ruby
  devise :database_authenticatable, :token_authenticatable, :registerable, :omniauthable,
         :recoverable, :rememberable, :validatable, password_length: 6..20

  def self.from_omniauth(auth)
    where(provider: auth.provider, uid: auth.uid).first_or_create do |user|
      user.provider = auth.provider
      user.uid = auth.uid
      user.email = auth.info.email
      user.username = auth.info.email.split('@')[0]
      user.password = Devise.friendly_token[0, 20]
      user.save!
    end
  end
```
4. delete Devise initializer
5. remove Devise routes
``` ruby
  devise_for :users, :controllers => { :omniauth_callbacks => "callbacks" }

  devise_scope :user do
    get '/:id' => 'posts#index', as: 'user'

  end
```
6. remove Devise test helpers from _spec/rails_helper.rb_
``` ruby
  config.include Devise::Test::ControllerHelpers, type: :controller
```
7. remove Devise columns from users database
``` ruby
class RemoveDeviseColumnsFromUsers < ActiveRecord::Migration[5.1]
  def change
    remove_column :users, :encrypted_password
    remove_column :users, :reset_password_token
    remove_column :users, :reset_password_sent_at
    remove_column :users, :remember_created_at
    remove_column :users, :provider
    remove_column :users, :uid
    remove_column :users, :authentication_token
    remove_column :users, :authentication_token_created_at
  end
end
```
# Add Token Authentication
1. generate AuthsController - `rails g controller auths` 
2. add `bcrypt`  and `jwt` gems to Gemfile
``` ruby
gem 'bcrypt', '~> 3.1.7'
gem 'jwt'
```
3. Add BaseCommand class
``` ruby
class BaseCommand
  attr_reader :result

  def self.call(*args)
    new(*args).call
  end

  def call
    @result = nil
    payload
    self
  end

  def success?
    errors.empty?
  end

  def errors
    @errors ||= []
  end

  private

  def initialize(*_)
    not_implemented
  end

  def payload
    not_implemented
  end

end
```