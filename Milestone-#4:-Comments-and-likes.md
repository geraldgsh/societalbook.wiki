Create models with associations and implement all requested features for comments and likes.

Remember about unit and integrations tests!

# 1. Generate & setup comment model & DB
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

# 2. Generate & setup comments controller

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

** Run rails db:migrate command

# 3. Generate & setup like model & DB
```sh
$ rails generate model like
      invoke  active_record
      create    db/migrate/20191212164601_create_likes.rb
      create    app/models/like.rb
      invoke    test_unit
      create      test/models/like_test.rb
      create      test/fixtures/likes.yml
```

```ruby
# app/model/like.rb

class Like < ApplicationRecord
  belongs_to :micropost
  belongs_to :user

  validates :user_id, uniqueness: { scope: :micropost_id }
end
```

```ruby
# db/migrate/timestamp_create_likes.rb

class CreateLikes < ActiveRecord::Migration[6.0]
  def change
    create_table :likes do |t|
      t.references :user
      t.references :micropost

      t.timestamps
    end
  end
end
```

# 4. Generate & setup likes controller

```sh
$ rails generate controller likes
      create  app/controllers/likes_controller.rb
      invoke  erb
      create    app/views/likes
      invoke  test_unit
      create    test/controllers/likes_controller_test.rb
      invoke  helper
      create    app/helpers/likes_helper.rb
      invoke    test_unit
      invoke  assets
      invoke    scss
      create      app/assets/stylesheets/likes.scss
```

```ruby
class LikesController < ApplicationController
  before_action :find_post
  before_action :find_like, only: [:destroy]
  
  def create
    if already_liked?
      flash[:notice] = "You can't like more than once"
    else
      @post.likes.create(user_id: current_user.id)
    end
    redirect_to microposts_path
  end

  def destroy
    if !(already_liked?)
      flash[:notice] = "Cannot unlike"
    else
      @like.destroy
    end
    redirect_to microposts_path
  end

  private

  def find_post
    @post = Micropost.find(params[:micropost_id])
  end

  def find_like
    @like = @post.likes.find(params[:id])
  end

  def already_liked?
    Like.where(user_id: current_user.id, micropost_id:
    params[:micropost_id]).exists?
  end
end
```

# 5. Setup views for comments & likes

* add font awesome
```erb
# views/layouts/application.html.erb

<!DOCTYPE html>
<html>
  <head>
    <title>Societalbook</title>
    <%= csrf_meta_tags %>
    <%= csp_meta_tag %>

    <%= stylesheet_link_tag 'application', media: 'all', 'data-turbolinks-track': 'reload' %>
    <%= javascript_pack_tag 'application', 'data-turbolinks-track': 'reload' %>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.11.2/css/fontawesome.css" rel="stylesheet">
    
  </head>

  <body>
    <div class="container">
      <%# <%= render 'layouts/nav' %>
      <%= render "partials/nav"%>
        <% if notice %>
          <p class="notification is-success">
            <button class="delete"></button>
            <%= notice %>
          </p>
        <% end %>
        <% if alert %>
          <p class="notification is-danger">
            <button class="delete"></button>
            <%= alert %>
          </p>
        <% end %>
      <%= yield %>
    </div>
  </body>
  <script type="text/javascript">
    document.addEventListener('DOMContentLoaded', () => {
        (document.querySelectorAll('.notification .delete') || []).forEach(($delete) => {
        $notification = $delete.parentNode;
        $delete.addEventListener('click', () => {
          $notification.parentNode.removeChild($notification);
        });
      });
    });
  </script>
</html>
```
```erb
# app/views/micropost/_feed.html.erb
<% @posts.each do |p| %>
<article class="media">
  <figure class="media-left">
    <p class="image is-64x64">
      <%= link_to gravatar_for(current_user, size: 50)%>
    </p>
  </figure>
  <div class="media-content">
    <div class="content">
      <p>
        <strong><%= p.user.name %></strong>
        <br>
        <%= p.content %>
      </p>
    </div>
    <nav class="level is-mobile">
      <div class="level-left">
        <a class="level-item">
          <span class="icon is-small"><%=fa_icon "reply-all"%></span>
        </a>
        <a class="level-item">
          <span class="icon is-small"><%=fa_icon "retweet"%></span>
        </a>
        <a class="level-item">
          <span class="icon is-small">
          <% pre_like = p.likes.find { |like| like.user_id == current_user.id} %>
          <% if pre_like %>
            <%= link_to fa_icon("thumbs-down"), micropost_like_path(p.id, pre_like), method: :delete %>
          <% else %>
            <%= link_to fa_icon("thumbs-up"), micropost_likes_path(micropost_id: p.id), method: :post %>
          <% end %>              
          </span>
          <p><%= p.likes.count %> <%= (p.likes.count) == 1 ? 'Like' : 'Likes'%></p>
        </a>
      </div>
    </nav>

    <% @comments.each do |c| %>
    <% if p.id == c.micropost_id %>
      <div class="media-right">
        <button class="micropost delete"></button>
      </div>
      <article class="media">
        <figure class="media-left">
          <p class="image is-64x64">
            <%= link_to gravatar_for(current_user, size: 50)%>
          </p>
        </figure>
        <div class="media-content">
          <div class="content">
            <p>
              <strong><%= c.user.name %></strong>
              <br>
              <%= c.replay %>
            </p>
          </div>
          <nav class="level is-mobile">
            <div class="level-left">
              <a class="level-item">
                <span class="icon is-small"><%=fa_icon "reply-all"%></span>
              </a>
              <a class="level-item">
                <span class="icon is-small"><%=fa_icon "retweet"%></span>
              </a>
              <a class="level-item">
                <span class="icon is-small"><%=fa_icon "thumbs-down"%></span>
              </a>
            </div>
          </nav>
        </div>
        <div class="media-right">
          <button class="micropost delete"></button>
        </div>

      </article>
    <%end%>
    <%end%>
    <%= form_with(model: @comment, local: true) do |c| %>

      <div class="field">
        <%= c.hidden_field :user_id, value:current_user.id%>
        <%= c.hidden_field :micropost_id, value:p.id%>
        <%= c.label :replay, "What is your comment ?", class: "label" %>
        <%= c.text_area :replay, class: "textarea", rows: "2", placeholder: 'Add a comment...' %>
      </div>

      <div>
        <%= c.submit "Save", class: "button is-dark is-fullwidth" %>
      </div>
    <% end %>
  </div>
</article>
<%end%>

```
```erb
# app/views/micropost/_form.html.erb
<%= form_with(model: @post, local: true) do |form| %>
  <div class="field">
    <%= form.label :content, "What's on your mind ?", class: "label" %>
    <%= form.text_area :content, class: "textarea", placeholder: 'Add a micropost...' %>
  </div>
  <div>
    <%= form.submit "Save", class: "button is-dark is-fullwidth" %>
  /div>
<% end %>

```
```erb
# app/views/micropost/_post.html.erb

```
```erb
# app/views/microposts/edit.html.erb
<div class="small-container center-block">
  <%= render "microposts/form" %>
</div>
```
```erb
# app/views/microposts/index.html.erb
<div class="hero">
  <div class="hero-body">
    <div class="container">
      <% if signed_in? %>
        <div class="columns">
          <div class="column is-one-third">
            <section class="micropost_form">
              <%= render "form" %>
            </section>
          </div>
          <div class="column is-two-third">
            <h3>Micropost Feed</h3>
            <%= render "feed" %>
          </div>
        </div>
      <%end%>
    </div>
  </div>
</div>
```
```erb
# app/views/microposts/new.html.erb
<div class="columns is-mobile">
  <div class="column is-half is-offset-one-quarter">
    <%= render "microposts/form" %>
  </div>
</div>
```
```erb
# app/views/microposts/show.html.erb
<div>
  <%= @post.content %>
</div>

<div>
  <%= link_to "Delete Post", @post, method: :delete%>
</div>
```
```erb
# app/views/partials/error_messages.html.erb

<% if object.errors.any? %>
  <div id="error_explanation">
    <div class="alert alert-danger">
      The form contains <%= pluralize(object.errors.count, "error") %>.
    </div>
    <ul>
    <% object.errors.full_messages.each do |msg| %>
      <li><%= msg %></li>
    <% end %>
    </ul>
  </div>
<% end %>
```
```erb
# app/views/partials/_nav.erb
<nav class="navbar" role="navigation" aria-label="main navigation">
  <div class="navbar-brand">
    <a class="navbar-item" href="#">
      <p>SocietalBook</p>
    </a>

    <a role="button" class="navbar-burger burger" aria-label="menu" aria-expanded="false" data-target="navbarBasicExample">
      <span aria-hidden="true"></span>
      <span aria-hidden="true"></span>
      <span aria-hidden="true"></span>
    </a>
  </div>

  <div id="navbarBasicExample" class="navbar-menu">
    <div class="navbar-start">

      <%= link_to 'Home', root_path, class: "navbar-item"%>

      <%= link_to 'Micropost', microposts_path, class: "navbar-item"%>

      <div class="navbar-item has-dropdown is-hoverable">
        <a class="navbar-link">
          More
        </a>

        <div class="navbar-dropdown">
          <a class="navbar-item">
            Option 1
          </a>
          <a class="navbar-item">
            Option 2
          </a>
          <a class="navbar-item">
            Option 3
          </a>
          <hr class="navbar-divider">
          <a class="navbar-item">
            Need help?
          </a>
        </div>
      </div>
    </div>

    <div class="navbar-end">
      <div class="navbar-item">
        <div class="buttons">
          <% if user_signed_in? %>
        			<%= link_to 'Sign out', destroy_user_session_path, class: "button is-primary", method: :delete %>
          <% else %>
              <strong>
                <%= link_to 'Sign up', new_user_registration_path, class: "button is-primary" %>
              </strong>
              <strong>
                <%= link_to 'Sign in', new_user_session_path, class: "button is-light" %>
              </strong>
        	<% end %>
        </div>
      </div>
    </div>
  </div>
</nav>

```