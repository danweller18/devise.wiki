This tutorial was made using Rails 4 and Devise 3

We can begin by adding a username as a string into the database.

    $ rails generate migration add_username_to_users username:string:uniq
Next  you have to migrate the database.

    $ rake db:migrate
This will add the username into the database.

    ==  AddUsernameToUsers: migrating =============================================
    -- add_column(:users, :username, :string)
    -> 0.0012s
    ==  AddUsernameToUsers: migrated (0.0018s) ====================================

In order to get the username to work you need to add strong parameters to the application controller. You can find this in **“app/controllers/application_controller.rb”**

    class ApplicationController < ActionController::Base
      before_filter :configure_permitted_parameters, if: :devise_controller?

      protected

      def configure_permitted_parameters
        devise_parameter_sanitizer.for(:sign_up) { |u| u.permit(:username, :email, :password, :password_confirmation, :remember_me) }
        devise_parameter_sanitizer.for(:sign_in) { |u| u.permit(:username, :email, :password, :remember_me) }
      end
    end

This will whitelist all of the parameters that you list. This is a very good feature to use because we only want to allow the user to sign up and sign in using these parameters.


You can optionally add this line to whitelist the account settings.

    devise_parameter_sanitizer.for(:account_update) {|u| u.permit(:username, :email, :password, :password_confirmation, :current_password)}

Next we will generate the username for the admin model.

    $ rails generate migration add_username_to_admin username:string:uniq
Then we have to migrate the username to the database.

    $ rake db:migrate
    ==  AddUsernameToAdmin: migrating =============================================
    -- add_column(:admins, :username, :string)
    -> 0.0015s
    ==  AddUsernameToAdmin: migrated (0.0019s) ====================================
The devise views must be edited in order for the username field to appear in the sign_in and sign_up forms. Add this line of code to the following files.<br>
<b>"app/views/devise/sessions/new.html.erb"</b><br>
<b>"app/views/devise/registrations/new.html.erb"</b><br>
<b>"app/views/devise/registrations/edit.html.erb"</b>

    <div><%= f.label :username %><br />
    <%= f.text_field :username %></div>
This will allow the username field for the User and the Admin.

I used this page as a guide to help write this: [How To: Allow users to sign in using their username or email address](https://github.com/plataformatec/devise/wiki/How-To:-Allow-users-to-sign-in-using-their-username-or-email-address)

Next I would recommend looking at <a href= "https://github.com/ravensfan55222/devise/wiki/Allow-Users-and-Admin-to-Sign-In-with-Username-or-Email">Allow Users and Admin to Sign In with Username or Email</a>