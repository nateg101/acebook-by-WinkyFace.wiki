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
4. add AuthenticateUser command
``` ruby
class AuthenticateUserCommand < BaseCommand
  private

  attr_reader :email, :password

  def initialize(email, password)
    puts "IN authenticate#init"
    @email = email
    @password = password
  end

  def user
    @user ||= User.find_by(email: email)
  end

  def password_valid?
    user&.authenticate(password)
  end

  def payload
    if password_valid?
      @result = JwtService.encode(contents)
    else
      errors << { invalid: 'Invalid credentials' }
    end
  end

  def contents
    {
      user_id: user.id,
      exp: 24.hours.from_now.to_i
    }
  end

end
```
5. Add DecodeAuthenticationCommand
``` ruby
class DecodeAuthenticationCommand < BaseCommand
  private

  attr_reader :headers

  def initialize(headers)
    @headers = headers
    @user = nil
  end

  def payload
    return unless token_present?
    @result = user if user
  end

  def user
    @user ||= User.find_by(id: decoded_id)
    @user || errors << { token: 'Invalid Token' }
  end

  def token_present?
    token.present? && token_contents.present?
  end

  def token
    return authorization_header.split(' ').last if authorization_header.present?
    errors << { token: 'Missing Token' }
    nil
  end

  def authorization_header
    headers['Authorisation']
  end

  def token_contents
    @token_contents ||= begin
      decoded = JwtService.decode(token)
      errors.add(:token, I18n.t('decode_authentication_command.token_expired')) unless decoded
      decoded
    end
  end

  def decoded_id
    token_contents['user_id']
  end

end 
```
6. add Rails helpers to User model for password and validations
``` ruby
class User < ApplicationRecord
  has_secure_password
  validates :email, presence: true, uniqueness: true
  validates :username, presence: true, uniqueness: true
  validates :password, presence: true, length { in: 6..20 }
```
7. add JWT service for token creation
``` ruby
class JwtService

  def self.encode(payload, jwt=JWT)
    jwt.encode(payload, Rails.application.secrets.secret_key_base, 'HS256')
  end

  def self.decode(token, jwt=JWT)
    body, = jwt.decode(token,
                       Rails.application.secrets.secret_key_base,
                       true,
                       algorithm: 'HS256')
    HashWithIndifferentAccess.new(body) ## allows access to the hash values with either symbol or string
  rescue JWT::ExpiredSignature
    nil
  end

end
```
8. Add password_digest to users
``` ruby 
class AddPasswordDigestToUsers < ActiveRecord::Migration[5.1]
  def change
    add_column :users, :password_digest, :string
  end
end
```