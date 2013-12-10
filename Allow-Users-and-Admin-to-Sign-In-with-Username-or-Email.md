This tutorial will show you how the user can login with their username or email. If you have not read my tutorial on [how to add a username](https://github.com/ravensfan55222/devise/wiki/Adding-a-Username-to-the-User-&-Admin-model) then please do so. 

This tutorial was made using Rails 4 and Devise 3

<h3>Login to user model with username or email</h3>

First we can create a virtual login attribute. In the <b>"app/models/user.rb"</b> file you should add
    
    attr_accessor :login
This looks similar to the Rails 3 attr_accessible. However they are not the same. [Here is a good explanation to understand them](http://stackoverflow.com/questions/3136420/difference-between-attr-accessor-and-attr-accessible).
<br><br>
Next you have to tell devise to use the login attribute. Modify the <b>"config/initializers/devise.rb"</b> to have

    config.authentication_keys = [ :login ]
<br>
Next you want to overwrite devise's find_for_database_authentication method. In <b>"app/models/user.rb"</b> you need to insert

    def self.find_first_by_auth_conditions(warden_conditions)
      conditions = warden_conditions.dup
      if login = conditions.delete(:login)
        where(conditions).where(["username = :value OR lower(email) = lower(:value)", { :value => login }]).first
      else
        where(conditions).first
      end
    end

You will also want to create validations for the username. In <b>"app/models/user.rb"</b> you should add something like this:

    validates :username, presence: true, length: {maximum: 255}, uniqueness: { case_sensitive: false }, format: { with: /\A[a-zA-Z0-9]*\z/, message: "may only contain letters and numbers." }

Adding <b>presence: true</b> means that the user must submit a username. The length must be less than 255 characters. <b>Uniqueness: { case_sensitive: false }</b> will accept the username with lower or uppercase. The <b>format: { with: /\A[a-zA-Z0-9]*\z/, message: "may only contain letters and numbers."</b> command checks that your username only contains letters and numbers.
<br><br>
At this point you should already have devise views. If you do not then you can get them by running

    rails generate devise:views
<br>
Next we have to modify the views to show the login attribute. In <b>"app/views/devise/sessions/new.html.erb"</b><br>Delete

    <p><%= f.label :email %><br />
    <%= f.email_field :email %></p>
Add

    <p><%= f.label :login %><br />
    <%= f.text_field :login %></p>

In <b>"app/views/devise/registrations/new.html.erb"</b><br>Add

    <p><%= f.label :username %><br />
    <%= f.text_field :username %></p>

In <b>"app/views/devise/registrations/edit.html.erb"</b><br>Add

    <p><%= f.label :username %><br />
    <%= f.text_field :username %></p>
<br>
Now you should change the login label from "<b>invalid: email or password</b> to <b>invalid: login or password</b> This can be found in <b>"config/locales/devise.en.yml"</b>
<br>
<h3>Use login with reset password and confirmation keys</h3>
You need to edit <b>"config/initializers/devise.rb"</b>

    config.reset_password_keys = [ :login ]
    config.confirmation_keys = [ :login ]

Next we have to modify the views for the login attribute. In <b>"app/views/devise/passwords/new.html.erb"</b><br>Delete

    <p><%= f.label :email %><br />
    <%= f.email_field :email %></p>
Add

    <p><%= f.label :login %><br />
    <%= f.text_field :login %></p>

In <b>"app/views/devise/confirmations/new.html.erb"</b><br>Delete

    <p><%= f.label :email %><br />
    <%= f.email_field :email %></p>
Add

    <p><%= f.label :login %><br />
    <%= f.text_field :login %></p>

<h3>Login to admin model with username or email</h3>

To start we should add a virtual login attribute. In the <b>"app/models/admin.rb"</b> file you should add
    
    attr_accessor :login
Next you want to overwrite devise's find_for_database_authentication method. In <b>"app/models/admin.rb"</b> you need to insert

    def self.find_first_by_auth_conditions(warden_conditions)
      conditions = warden_conditions.dup
      if login = conditions.delete(:login)
        where(conditions).where(["username = :value OR lower(email) = lower(:value)", { :value => login }]).first
      else
        where(conditions).first
      end
    end
You can add validations for the username. In <b>"app/models/admin.rb"</b> you should add something like this:

    validates :username, presence: true, length: {maximum: 255}, uniqueness: { case_sensitive: false }, format: { with: /\A[a-zA-Z0-9]*\z/, message: "may only contain letters and numbers." }

The views should already be configured when we configured them in the earlier section of this tutorial. 

I used this page as a guide to help write this: [How To: Allow users to sign in using their username or email address](https://github.com/plataformatec/devise/wiki/How-To:-Allow-users-to-sign-in-using-their-username-or-email-address)

Next I would recommend looking at [Allow Users and Admin to Update Their Account Without Providing a Password](https://github.com/ravensfan55222/devise/wiki/Allow-Users-and-Admin-to-Update-Their-Account-Without-Providing-a-Password)