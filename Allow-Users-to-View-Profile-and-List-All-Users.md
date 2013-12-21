This tutorial was made using Rails 4 and Devise 3

This tutorial will show you how to list all of the users on one page. I will also show you how to allow the user to view their own profile.

<h3>List all of the Users</h3>
First create a users controller. You can type to generate files for a users controller:

    rails generate controller Users home

Next in the **"app/views/users/home.html.erb"** file you can add this to list all of the users by their username and email.

    <% @users = User.all %>
    <% @users.each do |user| %>
      <%= user.username %><br/>
      <%= user.email %><br/>
    <% end %>

Then you will need to edit the route within **"config/routes.rb"**. We will change it so that you can type '/users' to view the users.

Delete the route for users/home and add this:

    match '/users',   to: 'users#home',   via: 'get'

<h3>Allow Users to View Their Profile</h3>
First go to the users controller in **"app/controllers/users_controller.rb"** and Add a show method.

    def show
      @user = current_user
    end

We need to create a show file in **"app/views/users/show.html.erb"** You can add this to the file:

    <h1><%= @user.username %></h1>

This will show the user's username. 

The route for the show should also be edited. In **"config/routes.rb"** add:

    match '/users/:username',     to: 'users#show',       via: 'get'

This will render the show.html.erb page when 'users/username' is typed in the browser. In order for devise to recognize the show method we have just created, you must add this in the routes also:

    devise_for :users, :path_prefix => 'd'
    resources :users, :only =>[:show]

Now your users can be seen at /d/users/username