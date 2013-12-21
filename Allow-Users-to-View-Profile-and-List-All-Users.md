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
We need to create a show file 
