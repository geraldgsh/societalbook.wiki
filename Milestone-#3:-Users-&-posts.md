## Milestone 3: Users & posts

Create models with associations and implement all requested features for users and posts. Add authentication with Devise as described in requirements.

Remember about unit and integrations tests!

## Gravatar Setup

Gravatar stands for Globally Recognized Avatar. It is globally recognized because millions of people and websites use them. Most popular applications like WordPress have built-in support for Gravatar. When a user leaves a comment (with email) on a site that supports Gravatar, it pulls their Globally Recognized Avatar from Gravatar servers. Then that picture is shown next to the comment. This allows each commenter to have their identity through out the world wide web.

[source](https://www.wpbeginner.com/beginners-guide/what-is-gravatar-and-why-you-should-start-using-it-right-away/)

For the purpose of this project, Gravatar will be used for added aesthetics.

```ruby
# app/helpers/users_help.rb

module UsersHelper

  # Returns the Gravatar for the given user.
  def gravatar_for(user, size: 80)
    gravatar_id = Digest::MD5::hexdigest(user.email.downcase)
    gravatar_url = "https://secure.gravatar.com/avatar/#{gravatar_id}?s=#{size}"
    image_tag(gravatar_url, alt: user.name, class: "gravatar")
  end
end
```

```erb
# app/views/microposts/_feed.html.erb
.
.
  <figure class="media-left">
    <p class="image is-64x64">
      <%= link_to gravatar_for(current_user, size: 50)%>
    </p>
  </figure>
.
.
```

# Micropost functionality

1. Generate a Post model via rails and make the corresponding migration as follows:

## Generate/Setup micropost model & DB tables

```sh
$ rails generate model micropost content:text
Running via Spring preloader in process 3891
invoke  active_record
create    db/migrate/20191205215847_create_microposts.rb
create    app/models/micropost.rb
invoke    test_unit
create      test/models/micropost_test.rb
create      test/fixtures/microposts.yml
```
```ruby
#db/migrate/timestamp_create_microposts.rb
class CreateMicroposts < ActiveRecord::Migration[6.0]
  def change
    create_table :microposts do |t|
      t.text :content

      t.timestamps
    end
  end
end
```
```sh
$ rails db:migrate
== 20191205204514 AddNameToUsers: migrating ===================================
-- add_column(:users, :name, :string)
   -> 0.0016s
== 20191205204514 AddNameToUsers: migrated (0.0016s) ==========================

== 20191205215847 CreateMicroposts: migrating =================================
-- create_table(:microposts)
   -> 0.0585s
== 20191205215847 CreateMicroposts: migrated (0.0585s) ========================
```
```ruby
# app/models/micropost.rb

class Micropost < ApplicationRecord
  belongs_to :user
  has_many :comments, dependent: :destroy
  has_many :likes, dependent: :destroy
  validates :content, length: { maximum: 255 }, presence: true
end
```

2. After the post model is generated we need to map the routes for the post actions.

```ruby
# config/routes.rb

Rails.application.routes.draw do
.
.
  resources :microposts, only: %i[create destroy index show]
.
.
```

3. Microposts controllers is generated to interact between model and view

```sh
$ rails generate controller microposts
create  app/controllers/microposts_controller.rb
invoke  erb
create    app/views/microposts
invoke  test_unit
create    test/controllers/microposts_controller_test.rb
invoke  helper
create    app/helpers/microposts_helper.rb
invoke    test_unit
invoke  assets
invoke    scss
create      app/assets/stylesheets/microposts.scss
```

4. Generate a DB table to Associate microposts to user via migration:

```sh
$ rails g migration add_user_id_to_microposts user:references
invoke  active_record
create    db/migrate/20191205235313_add_user_id_to_microposts.rb
$ rails db:migrate
== 20191205235313 AddUserIdToMicroposts: migrating ============================
== 20191205235313 AddUserIdToMicroposts: migrated (0.0000s) ===================
```

```ruby
# db/migrate/timestamp_add_user_id_to_micropost.rb

class AddUserIdToMicroposts < ActiveRecord::Migration[6.0]
  def change
    add_reference :microposts, :user, null: false, foreign_key: true
  end
end
```

5. Setup Micropost controller for model to interact with view

```ruby
class MicropostsController < ApplicationController
  before_action :find_post, except: [:new, :create, :index]
  before_action :authenticate_user!, only: [:new, :create, :edit, :update, :destroy]

  def index
    @posts = Micropost.all
    @post = Micropost.new
  end

  def show
  end

  def edit
  end

  def update
    @post.update(content: params[:post][:content])
    redirect_to @post
  end

  def new
    @post = current_user.posts.build
  end

  def create
    puts "#$$$$$$$$$$$$$$ #{current_user}"
    @post = current_user.microposts.create(content: params[:micropost][:content])
    redirect_to microposts_url
  end

  def destroy
    @post.destroy
    redirect_to root_path
  end

  def find_post
    @post = Micropost.find(params[:id])
  end
end
```

5. Generate & setup User model
```sh
$ rails generate model user
      invoke  active_record
      create    db/migrate/20191212161226_create_users.rb
      create    app/models/user.rb
      invoke    test_unit
      create      test/models/user_test.rb
      create      test/fixtures/users.yml
```
```ruby
# db/migrate/timestamp_devise_create_users.rb

# frozen_string_literal: true

class DeviseCreateUsers < ActiveRecord::Migration[6.0]
  def change
    create_table :users do |t|
      ## Database authenticatable
      t.string :email,              null: false, default: ""
      t.string :encrypted_password, null: false, default: ""

      ## Recoverable
      t.string   :reset_password_token
      t.datetime :reset_password_sent_at

      ## Rememberable
      t.datetime :remember_created_at

      ## Trackable
      # t.integer  :sign_in_count, default: 0, null: false
      # t.datetime :current_sign_in_at
      # t.datetime :last_sign_in_at
      # t.inet     :current_sign_in_ip
      # t.inet     :last_sign_in_ip

      ## Confirmable
      # t.string   :confirmation_token
      # t.datetime :confirmed_at
      # t.datetime :confirmation_sent_at
      # t.string   :unconfirmed_email # Only if using reconfirmable

      ## Lockable
      # t.integer  :failed_attempts, default: 0, null: false # Only if lock strategy is :failed_attempts
      # t.string   :unlock_token # Only if unlock strategy is :email or :both
      # t.datetime :locked_at


      t.timestamps null: false
    end

    add_index :users, :email,                unique: true
    add_index :users, :reset_password_token, unique: true
    # add_index :users, :confirmation_token,   unique: true
    # add_index :users, :unlock_token,         unique: true
  end
end
```

```ruby
# app/model/user.rb

class User < ApplicationRecord
  # Include default devise modules. Others available are:
  # :confirmable, :lockable, :timeoutable, :trackable and :omniauthable
  devise :database_authenticatable, :registerable,
         :recoverable, :rememberable, :validatable
  has_many :microposts
  has_many :likes, dependent: :destroy
  validates :name, presence: true, length: { maximum: 50 }
  validates :email, presence: true, format: { with: URI::MailTo::EMAIL_REGEXP }, uniqueness: true
  validates :password, presence: true, length: { minimum: 6 }, allow_nil: true
end
```


6. Generate & setup users controller
```sh
$ rails generate controller users
      create  app/controllers/users_controller.rb
      invoke  erb
      create    app/views/users
      invoke  test_unit
      create    test/controllers/users_controller_test.rb
      invoke  helper
      create    app/helpers/users_helper.rb
      invoke    test_unit
      invoke  assets
      invoke    scss
      create      app/assets/stylesheets/users.scss`
```
```ruby
# app/controller/users_controller.rb

class UsersController < ApplicationController
  def show
  end

  def edit
  end
end

# app/controllers/users/registrations_controller.rb

class Users::RegistrationsController < Devise::RegistrationsController
  before_action :configure_sign_up_params, only: [:create]
  before_action :configure_account_update_params, only: [:update]

  # GET /resource/sign_up
  def new
    super
  end

  # POST /resource
  def create
    super
  end

  # GET /resource/edit
  def edit
    super
  end

  # PUT /resource
  def update
    super
  end

  # DELETE /resource
  def destroy
    super
  end

  # GET /resource/cancel
  # Forces the session data which is usually expired after sign
  # in to be expired now. This is useful if the user wants to
  # cancel oauth signing in/up in the middle of the process,
  # removing all OAuth session data.
  def cancel
    super
  end

  # protected

  # If you have extra params to permit, append them to the sanitizer.
  def configure_sign_up_params
    devise_parameter_sanitizer.permit(:sign_up, keys: %i[name email password password_confirmation])
  end

  # If you have extra params to permit, append them to the sanitizer.
  def configure_account_update_params
    devise_parameter_sanitizer.permit(:account_update,
                                      keys: %i[name email password password_confirmation current_password])
  end

  # The path used after sign up.
  # def after_sign_up_path_for(resource)
  #   super(resource)
  # end

  # The path used after sign up for inactive accounts.
  # def after_inactive_sign_up_path_for(resource)
  #   super(resource)
  # end
end
```

# Rspec test Setup

Ensure rspec-rails present in both the :development and :test groups of your app’s Gemfile:
```sh
# Run against the latest stable release
group :development, :test do
  gem 'rspec-rails', '~> 4.0'
end

```

Then, in your project directory:
```sh
# Download and install
$ bundle update
$ bundle install
$ bundle update rspec-rails

# Generate boilerplate configuration files
# (check the comments in each generated file for more information)
$ rails generate rspec:install
      create  .rspec
      create  spec
      create  spec/spec_helper.rb
      create  spec/rails_helper.rb
```

Create boilerplate specs with rails generate after coding is complete

```sh
# RSpec also provides its own spec file generators
$ rails generate rspec:model user
      create  spec/models/user_spec.rb
```

# spec/models/user_spec.rb
```ruby
require 'rails_helper'

RSpec.describe User, type: :model do
  before :each do
    User.create(name: 'test', email: 'test@test.com', password: "foobar", password_confirmation: "foobar")
  end

  describe '#name' do
    before :each do
      User.create(name: 'test', email: 'test@test.com', password: "foobar", password_confirmation: "foobar")
    end
    it 'doesnt take user without the name' do
      user = User.new
      user.name = nil
      user.valid?
      expect(user.errors[:name]).to include("can't be blank")

      user.name = 'test'
      user.valid?
      expect(user.errors[:name]).to_not include("can't be blank")
    end
  end

  describe '#email' do
    it 'validates for presence of email adress' do
      user = User.new
      user.name = 'test3334'
      user.email = ''
      user.valid?
      expect(user.errors[:email]).to include("can't be blank")

      user.email = 'test3334@gmail.com'
      user.valid?
      expect(user.errors[:email]).to_not include("can't be blank")
    end

    it 'validates for format of email adress' do
      user = User.new
      user.name = 'test9999'
      user.email = 'testtest..com'
      user.valid?
      expect(user.errors[:email]).to include('is invalid')

      user.email = 'test9999@gmail.com'
      user.valid?
      expect(user.errors[:email]).to_not include('is invalid')
    end

  it 'validates email uniquness' do
      user = User.new
      user.name = 'test'
      user.email = 'test@test.com'
      user.password = 'foobar'
      user.valid?
      expect(user.errors[:email]).to include('has already been taken')

      user.name = 'test33'
      user.email = 'testgen@test.com'
      user.password = '123456'
      expect(user.valid?).to eql(true)
    end
  end

  describe '#password' do
    it 'validates the presence of password' do
      user = User.new
      user.name = 'test12'
      user.email = 'test12@test.com'
      user.password = ''
      user.valid?
      expect(user.errors[:password]).to include("can't be blank")

      user.password = '123456'
      expect(user.valid?).to eql(true)
    end

    it 'validates the password confirmation' do
      user = User.new
      user.name = 'test13'
      user.email = 'test13@test.com'
      user.password = '1234567'
      user.password_confirmation = '123456'
      user.valid?
      expect(user.errors[:password_confirmation]).to include("doesn't match Password")

      user.password = '123456'
      expect(user.valid?).to eql(true)
    end

    it 'validates the password length' do
      user = User.new
      user.name = 'test12'
      user.email = 'test12@test.com'
      user.password = ''
      user.valid?
      expect(user.errors[:password]).to include("is too short (minimum is 6 characters)")

      user.password = '123456'
      expect(user.valid?).to eql(true)
    end
  end
end

```

```sh
$ bundle exec rspec spec/models
```

# Micropost rspec test

1. This test should be in a file called micropost_spec.tb inside the spec/modles folder as shows bellow:
```ruby
require 'rails_helper'

RSpec.describe Micropost, type: :model do
  before :each do
    @user = User.create(name: 'test', email: 'test@test.com', password: 'foobar')
  end
  describe 'content' do
    it 'should not be empty' do
      @micropost = @user.microposts.build(content: '')
      expect(@micropost.valid?).to eql(false)
      expect(@micropost.errors.messages[:content]).to include("can't be blank")
    end
    it 'should not be longer than 255' do
      @micropost = @user.microposts.build(content: 'A' * 256)
      expect(@micropost.valid?).to eql(false)
      expect(@micropost.errors.messages[:content]).to include('is too long (maximum is 255 characters)')
    end
    it 'should have an author' do
      @micropost = Micropost.new(content: 'A' * 10)
      expect(@micropost.valid?).to eql(false)
      expect(@micropost.errors.messages[:user]).to include('must exist')
    end
  end
end
```
Then we need to execute the test
```sh
$ bundle exec rspec spec/models
..........

Finished in 0.58586 seconds (files took 0.76588 seconds to load)
10 examples, 0 failures
``` 

# Milestone 4: Comments & likes

Create models with associations and implement all requested features for comments and likes.

Remember about unit and integrations tests!

1. Generate & setup comment model & DB
```sh 
$ rails generate model comment
      invoke  active_record
      create    db/migrate/20191212163355_create_comments.rb
      create    app/models/comment.rb
      invoke    test_unit
      create      test/models/comment_test.rb
      create      test/fixtures/comments.yml
```

```ruby
# app/model/comment.rb

class Comment < ApplicationRecord
  belongs_to :user
  belongs_to :micropost
  validates :replay, presence: true, length: { maximum: 255 }
end
```

```ruby 
# db/migrate/timestamp_create_comments.rb

class CreateComments < ActiveRecord::Migration[6.0]
  def change
    create_table :comments do |t|
      t.integer :user_id
      t.integer :micropost_id
      t.text :replay

      t.timestamps
    end
  end
end
```

```ruby
# app/models/comment.rb

class Comment < ApplicationRecord
  belongs_to :user
  belongs_to :micropost
  validates :replay, presence: true, length: { maximum: 255 }
end
```

** Run rails db:migrate command

2. Generate & setup comment controller

```sh
$ rails generate controller comments
      create  app/controllers/comments_controller.rb
      invoke  erb
      create    app/views/comments
      invoke  test_unit
      create    test/controllers/comments_controller_test.rb
      invoke  helper
      create    app/helpers/comments_helper.rb
      invoke    test_unit
      invoke  assets
      invoke    scss
      create      app/assets/stylesheets/comments.scss
```
```ruby
# app/controllers/comments_controller.rb

class CommentsController < ApplicationController
  before_action :set_post, only: %i[edit update destroy]
  before_action :authenticate_user!

  def create
    #current_user
    #current micropost
    #create comment for that
    #save it
    @post = Micropost.find(params[:comment][:micropost_id])
    @comments = @post.comments
    @comment = @post.comments.build(comment_params)
    if @comment.save
      redirect_back(fallback_location: microposts_path)
    else
      flash[:alert] = "Check the comment form"
			redirect_to root_path
    end
  end

  def destroy
  end

  def edit
  end

  def update
  end

  private
    def comment_params
      params.require(:comment).permit(:user_id, :micropost_id, :replay)
    end

    def set_post
      @comment = Comment.find(params[:id])
    end

end

```