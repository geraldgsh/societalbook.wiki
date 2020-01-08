Deploys should be made from the master branch. Deploy your app to Heroku as described in requirements and add a link to your Heroku app in the README file.

So you've developed an impressive rails APP that showcases a gallery of images. Its time to unveil it on the worldwide web via Heroku. Image uploads in a local development environment are currently defaulted to local psql. In production environment (Heroku), a cloud storage service stores images.
 
By popular choice, AWS S3 cloud service would be suitable to host your images. They offer a free plan, but to sign up it requires a credit/debit card. In my experience setting AWS up for image-handling was challenge. If one does not exercise extreme caution; API key and secret will get exposed on Github.  Unscrupulous bots are on the prowl for these credentials to exploit compute resources. Hence raking up a hefty bill.

Since Heroku does not host pictures, Heroku's addon cloud service  Cloudinary does. It offers a solution to web application’s entire image management pipeline. Cloudinary offers comprehensive APIs and administration capabilities. It is easy to integrate with any web application, existing or new on Heroku. Cloudinary provides URL and HTTP based APIs. Which helps integrates with any Web development framework. As opposed to setting up a separate Cloudinary account. By the end of this article, users will upload pictures over your rails app on Heroku. On the back-end, images uploads to or deleted from Cloudinary. Your rails app displays images hosted on Cloudinary via API exchange. The best part is that Cloudinary will not ask for your credit card to sign up for 10GB free storage.

**Author’s Assumptions**
The following assumptions are being made:
* You are using Heroku to host your rails app
* Heroku CLI is installed on your machine
* Your rails app have been pushed to Heroku.

# 1. Cloudinary local and cloud setup

Edit your Gemfile, add the following line.

```ruby
# ./gemfile

gem ‘carrierwave’
gem ‘cloudinary’
```

Run "run bundle install" to install inserted gems.
Login Herokuapp page and click on the app as illustrated below;

![Addon](https://github.com/geraldgsh/societalbook/blob/development/doc/addon.jpg?raw=true)

Navigate to "Resources".

Find & select Heroku Cloudinary in search box as illustrated below;

![](https://github.com/geraldgsh/societalbook/blob/development/doc/cloudinary.jpg?raw=true)

Select "Start Plan" for free usage and click provision.

![](https://github.com/geraldgsh/societalbook/blob/master/doc/select.JPG?raw=true)

You are now redirected to the Cloudinary admin page. Notice generated credentials. Copy cloud name, API key, API secret & Environment Variable.

![](https://github.com/geraldgsh/societalbook/blob/development/doc/CL_admin.jpg?raw=true)

To hide API key and secret, while the resides in Github, we use config variables. First, navigate to settings and click on config vars. Input credentials (CL_ID, CL_key, Cloudinary_URL) as illustrated below; 

![](https://github.com/geraldgsh/societalbook/blob/development/doc/CL_credentials.jpg?raw=true)

Create a cloudinary.yml file in your ‘config’ folder. Copy and paste the template into new file. Substitute Cloud_name for actual cloud name found in Cloudinary admin dashboard. This configuration specifies credentials as well as other attributes. 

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

Create an initializer cloudinary.rb as below. When rails server starts up, configuration below will take affect.

```ruby
Cloudinary.config do |config|
  config.cloud_name = 'cloud_name'
  config.api_key = ENV["CL_ID"]
  config.api_secret = ENV["CL_KEY"]
  config.secure = true
  config.cdn_subdomain = true
end
```

Assuming you have built the image upload feature [learn enough tutorial](https://www.learnenough.com/ruby-on-rails-4th-edition-tutorial/user_microposts#sec-micropost_images). Setup uploader for Cloudinary as below;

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

For image upload forms, emulate the following erb form on front-end view;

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

For image display, emulate the following erb tag on front-end view;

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

Now that you are done, push rails app to Heroku and test it. 

# 2. Generate content

To fully show off Societalbook, content is required. Hence, for convenience, a DB seed was created;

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

After completing the first built of our rails app application, I decided to take it out for a spin. Using Ruby commands that were initially tested on rails console, I built a seed file to populate the database. There were 2 reasons to seed the database. The first was to get an aesthetic feel of the app filled with data. The second was to see how would the app would scale visually with a huge amount of data.

After filling the database with 161 users, 60 blog post and 49 relationships, one of the pages span vertically to the height of Eiffel tower. You can imagine scrolling a page for a long time. So I went sourcing for a holistic solution to chunk views into a single page. I found Pagy.

Pagy is a recent pagination library for Ruby on Rails. It was developed with performance in mind, with the ease to set up on a new or existing Ruby on Rails application. Also because I used Bulma CSS framework and Pagy was developed to with it.
With the exponential data growth in mind, Pagy is the cream of the crop with it comes to performance and lite resource usage. In comparison to other known pagination gems, Pagy leads the way.

**Speed**

![](https://hackernoon.com/photos/CSjHTjmBSwMMZZW21aGcmbMSADC3-w73332k1)

**Memory Utilization**

![](https://hackernoon.com/photos/CSjHTjmBSwMMZZW21aGcmbMSADC3-w559s32go)

**Simplicity**

![](https://hackernoon.com/photos/CSjHTjmBSwMMZZW21aGcmbMSADC3-l65n432uq)

**Efficiency**

![](https://hackernoon.com/photos/CSjHTjmBSwMMZZW21aGcmbMSADC3-jr5pk32l8)

Each dot in the visualization above represents the resources that Pagy consumes for one full rendering. The other gems consume hundreds of times as much for the same rendering.

In this tutorial, we will see how to build a custom pagination component with Rails for paginating large data-sets. We will build a paginated view of array and non-array data-sets.

![](https://hackernoon.com/photos/CSjHTjmBSwMMZZW21aGcmbMSADC3-r55rr32ae)

The only prerequisite is to ensure your Rails app is complete enough to view stored data-sets.
Start by editing your Gemfile by adding the following line.

```ruby
gem 'pagy'
```

Rails offer standard spots to place initialization code (i.e /config/initializer). In the rare event that your application needs to run some code before Rails itself is loaded, add a new file called pagy.rb. In the configuration file add the following lines.

```ruby 
# config/initializer/pagy.rb

require 'pagy/extras/bulma'
require 'pagy/extras/array'

```

Extras don't define any new module or class, they just re-open the Pagy class and modules, adding the extra methods as they were part of the loaded pagy gem. This neatly separates the core code from the optional extras, still keeping its usage as simple as it were part of the core.

"Pagy::Backend" provides a generic pagination method (pagy) that works with ActiveRecord out of the box. Include the method in ApplicationController so it's reflected on all other controllers.

```ruby
# app/controllers/ApplicationController.rb

class ApplicationController < ActionController::Base
  include Pagy::Backend
end
```

"Pagy::Frontend" module provides a few methods to deal with the navigation aspect of the pagination. Include this method in ApplicationHelper.

```ruby
# app/helper/ApplicationHelper.rb

module ApplicationHelper
  include Pagy::Frontend
end
```

Identify which instance variable that handles the display of data-sets you wish to paginate. In my case, instance variables are as follows.

```ruby
# app/controllers/user_controllers.rb

class UsersController < ApplicationController
  def show
    .
    .
    @friends = @user.friends
  end

  def index
    .
    .
    @nofriends = User.all_except(current_user)
  end
.
.
  def friends
    .
    @friends = @user.friends
  end
end
```

Edit these instance variables with Pagy attributes as below.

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

On the Frontend in ERB file, add the following render for navigation link at the end of the block you want to paginate.

```erb
At the bottom of 
# app/views/users/users.html.erb

<%= pagy_bulma_nav(@pagy).html_safe %>
``` 

```erb
# app/views/micrpost/friends.html.erb

<%= pagy_bulma_nav(@pagy).html_safe %>
```

There are instances when the code above does not paginate array output from an instance variable. Example below shows a rails console query that has square brackets denoting as an array.

![](https://hackernoon.com/photos/CSjHTjmBSwMMZZW21aGcmbMSADC3-yd6329x)

The example below shows a rails console query that is not an array. Evidently, it does not have square brackets

![](https://hackernoon.com/photos/CSjHTjmBSwMMZZW21aGcmbMSADC3-vqzz32z9)

In my case I need to paginate array out from "@nofriends = User.all_except(current_user), page: params[:page], items: 9". Thankfully Pagy has a render code for arrays.

```erb
At the bottom of 
# app/views/users/friends.html.erb

<%= pagy_bulma_nav(@pagy_a).html_safe %>
``` 

After completing the steps above, refresh your rails app and try it out. Pagy is not only limited to Bulma CSS framework, but it also supports bootstrap, semantics, etc. 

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

