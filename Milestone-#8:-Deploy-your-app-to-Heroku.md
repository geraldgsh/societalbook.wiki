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

Create cloudinary.yml on your ‘config’ folder

```ruby
# config/cloudinary.yml

---
development:
  cloud_name: hjheixx60
  api_key: <%= ENV["CL_ID"] %>
  api_secret: <%= ENV["CL_KEY"] %>
  enhance_image_tag: true
  static_file_support: false
production:
  cloud_name: hjheixx60
  api_key: <%= ENV["CL_ID"] %>
  api_secret: <%= ENV["CL_KEY"] %>
  enhance_image_tag: true
  static_file_support: true
test:
  cloud_name: hjheixx60
  api_key: <%= ENV["CL_ID"] %>
  api_secret: <%= ENV["CL_KEY"] %>
  enhance_image_tag: true
  static_file_support: false

```