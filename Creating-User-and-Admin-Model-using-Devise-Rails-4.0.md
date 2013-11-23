In this tutorial I will show you how to install Devise. I decided to make this tutorial because it is hard to find a good resource for installing Devise on Rails 4.0. This tutorial will NOT teach you the basics of Ruby on Rails. It is intended to help those who have a basic understanding of Ruby on Rails.

If you would like a good place to start learning Ruby on Rails, read and complete
http://ruby.railstutorial.org/ruby-on-rails-tutorial-book by Michael Hartl

Other good resources are:<br>
Devise Github page https://github.com/plataformatec/devise<br>
Railscasts http://railscasts.com/

In this tutorial I will be using the following gems

    Rails 4.0
    Devise 3.2
    PostgresSQL 9.1

Using PostgreSQL is optional. If you would like to use it then you can follow the railscast to learn how to set it up. http://railscasts.com/episodes/342-migrating-to-postgresql

This tutorial will show you how to create two models within devise. We will create a User and Admin model.
<h2>Installing Devise</h2>
First we will install devise.

    $ gem install devise
This will install devise. After that we need to add devise into your Gemfile. This can be done by typing

    $ gem 'devise'

within your Gemfile. Your Gemfile is within your application's root folder. Next run the generator by using the command

    $ rails generate devise:install
<h2>Generating a User Model</h2>
Next you should create a model called user.

    $ rails generate devise user
Rails will create a user model and configure it with Devise modules. It will also create a migration file located in <b>"db/migrate/devise_create_users.rb"</b>. Run the command

    $ rake db:migrate
When you run db:migrate, rails will create a table called users. It will display

    ==  DeviseCreateUsers: migrating ==============================================
    -- create_table(:users)
    -&gt; 0.0071s
    -- add_index(:users, :email, {:unique=&gt;true})
    -&gt; 0.0009s
    -- add_index(:users, :reset_password_token, {:unique=&gt;true})
    -&gt; 0.0012s
    ==  DeviseCreateUsers: migrated (0.0101s) =====================================
Now the the model has been successfully generated. You can see the changes devise has made by visiting these addresses in your browser.

http://localhost:3000/users/sign_up<br>
http://localhost:3000/users/sign_in

You can add <pre><% if user_signed_in? %></pre>
to the template. This will help to let us know whether devise is working or not. We can also add the link paths. This will allow us to get working links within our page.
<pre>new_user_session_path</pre>
will allow you to login and it will create a new session until you logout.
<pre>edit_user_registration_path</pre>
will allow us to change our password and delete our account.
<pre>destroy_user_session_path</pre>
will allow you to logout and it will destroy your current session.

Here is part of my header file which can be found in <b>"app/views/layouts/_header.html.erb"</b><br>
     
    <ul class="nav pull-right">
      <li><%= link_to "Home",         root_path %></li>
      <li><%= link_to "Help",         help_path %></li>
      <li><%= link_to "Admin",        new_admin_session_path %></li>
      <% if user_signed_in? %>
        <li id="fat-menu" class="dropdown">
          <a href="#" class="dropdown-toggle" data-toggle="dropdown">
            Account <b class="caret"></b>
          </a>
          <ul class="dropdown-menu">
            <li><%= link_to "Profile", edit_user_registration_path %></li>
            <li><%= link_to "Settings", '#' %></li>
            <li class="divider"></li>
            <li>
              <%= link_to "Logout", destroy_user_session_path, :method => :delete %>
            </li>
          </ul>
        </li>
        <li> <%= link_to "Logout", destroy_user_session_path, :method => :delete %></li>
      <% else %>
        <li><%= link_to "Sign in", new_user_session_path %></li>
      <% end %>
    </ul>

