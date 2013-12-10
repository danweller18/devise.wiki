This tutorial will show you show to allow users and admin to edit their account without providing a password. This will also allow you to update one parameter at a time. 

This tutorial is made using Rails 4 and Devise 3.

<h3>Update User Account Without Password</h3>

First you should override Devise's registrations controller. This file should be **"app/controllers/registrations_controller.rb"**

