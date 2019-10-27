This tutorial was made using Rails 4 and Devise 3

This tutorial will show you how to list all of the users on one page. I will also show you how to allow the user to view their own profile.

<h3>List all of the Users</h3>
First, create a users controller. You can type to generate files for a users controller:

    rails generate controller Users index

Next in the **"app/views/users/index.html.erb"** file you can add this to list all of the users by their username and email.

    <% @users = User.all %>
    <% @users.each do |user| %>
      <%= user.username %><br/>
      <%= user.email %><br/>
    <% end %>

Then you will need to edit the route within **"config/routes.rb"**. We will change it so that you can type '/users' to view the users.

Delete the route for users/home and add this:

    match '/users',   to: 'users#index',   via: 'get'

<h3>Allow Users to View Their Profile</h3>

First, go to the users controller in **"app/controllers/users_controller.rb"** and Add a show method. This will allow you to include the username in the routes.

    def show
      @user = User.find_by_username(params[:id])
    end

We need to create a show file in **"app/views/users/show.html.erb"** You can add this to the file:

    <h1><%= @user.username %></h1>

This will show the user's username. 

The route for the show should also be edited. In **"config/routes.rb"** add:

    match '/users/:id',     to: 'users#show',       via: 'get'

This will render the show.html.erb page when 'users/username' is typed in the browser. In order for devise to recognize the show method we have just created, you must add this in the routes also:

    devise_for :users, :path_prefix => 'd'
    resources :users, :only =>[:show]

Now your users can be seen at /users/username. If you want to allow only the admin to view the page, you include in your **"app/controllers/users_controller.rb"**

    before_filter :authenticate_admin!, :except => [:show]

This will redirect you to the admin sign_in page if you are not signed in as the admin when trying to view the page. 