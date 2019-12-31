Deploys should be made from the master branch. Deploy your app to Heroku as described in requirements and add a link to your Heroku app in the README file.

Uploaded pictures are currently defaulted to be stored on PSQL local DB storage. Since Heroku do not host pictures on its cloud storage, an alternative cloud storage has chosen. Cloudinary is a cloud service that offers a solution to a web application’s entire image management pipeline. Easily upload images to the cloud. Cloudinary offers comprehensive APIs and administration capabilities and is easy to integrate with any web application, existing or new. Cloudinary provides URL and HTTP based APIs that can be easily integrated with any Web development framework. Hence, user will be upload picture over Societalbook app on Heroku as an intermediary to Cloudinary. While our rails app displays images hosted on Cloudinary via API exchange. Below are guides for setup. 

# 1. Cloudinary local and cloud setup

Add carrierwave gem and cloudinary gem in your gemfile

```ruby
# ./gemfile

gem ‘carrierwave’
gem ‘cloudinary’
```

Run "run bundle install" to install nearly inserted gems

Login herokuapp page and click on the app as illustrated below;

![Addon](https://github.com/geraldgsh/societalbook/blob/development/doc/addon.jpg?raw=true)

Navigate to "Resources".

Find & select Heroku Cloudinary in search box as illustrated below;

![](https://github.com/geraldgsh/societalbook/blob/development/doc/cloudinary.jpg?raw=true)

You'll be redirected to Cloudinary admin page. Copy credentials (i.e cloud name, API key, API secret, Environment Variable).

![](https://github.com/geraldgsh/societalbook/blob/development/doc/CL_admin.jpg?raw=true)

To ensure API keys and secrete are not exposed openly while codebase is publicly hosted on github, we store them on Heroku's config variables. First, navigate to settings and click on config vars and input credentials (CL_ID, CL_key, Cloudinary_URL) as illustrated below;

![](https://github.com/geraldgsh/societalbook/blob/development/doc/CL_credentials.jpg?raw=true)

Create cloudinary.yml on your ‘config’ folder config variables from below. The app will use YAML file to obtain variable values from Heroku's config vars.  

```ruby
# config/cloudinary.yml

---
development:
  cloud_name: cloud_name
  api_key: <%= ENV["CL_ID"] %>
  api_secret: <%= ENV["CL_KEY"] %>
  enhance_image_tag: true
  static_file_support: false
production:
  cloud_name: cloud_name
  api_key: <%= ENV["CL_ID"] %>
  api_secret: <%= ENV["CL_KEY"] %>
  enhance_image_tag: true
  static_file_support: true
test:
  cloud_name: cloud_name
  api_key: <%= ENV["CL_ID"] %>
  api_secret: <%= ENV["CL_KEY"] %>
  enhance_image_tag: true
  static_file_support: false
```

Create an initiaizer cloudinary.rb as below;

```ruby
Cloudinary.config do |config|
  config.cloud_name = 'cloud_name'
  config.api_key = ENV["CL_ID"]
  config.api_secret = ENV["CL_KEY"]
  config.secure = true
  config.cdn_subdomain = true
end
```

Assuming you've created image upload feature by following steps in [learn enough tutorial](https://www.learnenough.com/ruby-on-rails-4th-edition-tutorial/user_microposts#sec-micropost_images), setup uploader for cloudinary as below;

```ruby
# app/uploader/picture.rb

class PictureUploader < CarrierWave::Uploader::Base
  include CarrierWave::MiniMagick
  include Cloudinary::CarrierWave
  
  # Specify dimensions for images to resize to for appropriate display fit
  version :standard do
    process :resize_to_fill => [400, 400, :north]          
  end

  # Cloudinary will be utilized in production (Heroku) while local psql stored us utilized in development and testing environment.
  if Rails.env.production?
    include Cloudinary::CarrierWave
    CarrierWave.configure do |config|
      config.cache_storage = :file
    end
  else
    storage :file
  end

  # Cloudinary public file path to upload and display pictures
  def store_dir
    "uploads/#{model.class.to_s.underscore}/#{mounted_as}/#{model.id}"
  end
  
  # Only files with extension jpg jpeg, gif and png will be uploaded
  def extension_whitelist
    %w[jpg jpeg gif png]
  end
end
```

For image upload forms, implement the following erb form on frontend view;

```erb
# app/views/micropost/_form.html.erb

<%= form_with(model: @post, local: true) do |form| %>
.
.
<span class="picture">
  <%= form.file_field :picture, accept: 'image/jpeg,image/gif,image/png' %>
</span>
.
.
<% end %>
```

For image display, implement the following erb tag on frontend view;

```erb
# app/views/micropost/_feed.html.erb

<% @feeds.each do |p| %>
.
.
<%= image_tag p.picture.url if p.picture? %>
.
.
<% end %>
```

# 2. To fully show off Societalbook, content is required. Hence, for convenience, a DB seed was created;

```ruby
# db/seeds.db

User.create!(name:  "Batman",
  email: "batman@email.com",
  password:              "password",
  password_confirmation: "password")

User.create!(name:  "Robin",
  email: "robin@email.com",
  password:              "password",
  password_confirmation: "password")

159.times do |n|
name  = Faker::Name.name
email = "friend-#{n+1}@email.com"
password = "password"
User.create!(name:  name,
    email: email,
    password:              password,
    password_confirmation: password)
end

users = User.order(:created_at).take(6)
50.times do
content = Faker::Lorem.sentence(word_count: 15)
users.each { |user| user.microposts.create!(content: content) }
end

# Following relationships
users = User.all
user  = users.first
person = users[2..50]
friends = users[3..40]
person.each { |friendme| Friendship.create(user_id: user.id, friend_id: friendme.id, status: false) }
person.each { |friendme| friendme.confirm_friend(user) }
person.each { |friendme| Friendship.create(user_id: friendme.id, friend_id: user.id, status: true) }
```

Seed populate 3 type of content;

a. Users
 - 161 users were created.

b. Micropost content
 -  Generated 50 micrposts by first 6 users

c. Friendships
- Batman friended 49 users.

Seed your local DB by first resetting it;

```sh
$ rails db:reset
```

Then seed it with;

```sh
rails db:seed
```

** Note: If logs are showing validation error because duplicates, it meant "rails db:reset" have done the job of purging, rebuilding and seeding the database.

Seed your remote heroku DB by first resetting it;

```sh
heroku pg:reset
```
Migrate it;
```sh
$ heroku run rails db:migrate
```

Seed it;
```sh
$ heroku run rails db:seed
```

# 3. Pagination with Pagy Bulma

Since Societalbook have been seeded with too many content for one page to hold, pagination is required. For this we use pagy. Setup up are as follows;

Add the pagy gem to your Gemfile

```sh
gem 'pagy'
```

Add the pagy.rb configuration file to your app:

```ruby 
# config/initializer/pagy.rb

require 'pagy/extras/bulma'
require 'pagy/extras/array'

```

Include the backend in ApplicationController in Rails:

```ruby
# app/controllers/ApplicationController.rb

class ApplicationController < ActionController::Base
  include Pagy::Backend
end
```

Include the frontend in some helper in ApplicationHelper:

```ruby
# app/helper/ApplicationHelper.rb

module ApplicationHelper
  include Pagy::Frontend
end
```

Use the pagy method for array and non array in some action within controllers as illustrated below;

```ruby
# app/controllers/user_controllers.rb

class UsersController < ApplicationController
  def show
    @user = User.find(params[:user_id])
    @pagy, @friends = pagy(@user.friends, items: 3) 
  end

  def index
    @users = User.all
    @pagy, @nofriends = pagy(User.all_except(current_user), page: params[:page], items: 9)
  end
.
.
  def friends
    @user = User.find(params[:user_id])
    @pagy_a, @friends = pagy_array(@user.friends, items: 9)
  end
end
```

For the views nest the following for non-array object where erb tag ends;

```erb
At the bottom of 
# app/views/users/users.html.erb

<%= pagy_bulma_nav(@pagy).html_safe %>
``` 

```erb
# app/views/micrpost/friends.html.erb

<%= pagy_bulma_nav(@pagy).html_safe %>
```

For the views nest the following for array object where erb tag ends;
```erb
At the bottom of 
# app/views/users/friends.html.erb

<%= pagy_bulma_nav(@pagy_a).html_safe %>
``` 

# 4. Useful Heroku administrative commands

```sh
$ git push heroku heroku:master
```

Reset remote heroku db
```sh
$ heroku pg:reset
$ heroku run rails db:reset
```

Migrate remote heroku db
```sh
$ heroku run rails db:migrate
```

Seed remote heroku rb
```sh
$ heroku run rails db:seed
```

To access Heroku rails console
```sh
$ heroku run erb
```

To check environment variables while in heroku rails console
```sh
ENV.keys
ENV.size
```

Check ps. You’ll see that the web process uses your new command specifying Puma as the web server.
```sh
$ heroku ps
```

Check heroku logs with the following command;
```sh
$ heroku logs
````

You can also get the full stream of logs by running the logs command with the --tail flag option like this:
```sh
$ heroku logs --tail
````

To restart dyno;
```sh
heroku restart
```

