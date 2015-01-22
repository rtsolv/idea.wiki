#### 2.3 The Microposts resource
**words**
- I recommend comparing the elements of the Microposts resource with the ```analogous(유사한)``` user elements from Section 2.2;
- The RESTful structure of Rails applications is best absorbed```(absorb:흡수하다, 받아들이다)``` by this sort of repetition of form

##### 2.3.1 A micropost minitour
**important**
- ```rails generate scaffold Micropost content:text user_id:integer```
- ```bundle exec rake db:migrate```
- the ```resources :microposts``` routing rule maps micropost URLs to actions in the Microposts controller
- Listing 2.9: The Microposts controller in schematic form. *app/controllers/microposts_controller.rb*

##### 2.3.2 Putting the micro in microposts
**important**
- Listing 2.10
- Figure 2.14

##### 2.3.3 A user has_many microposts
**words**
- we can ```examine(조사하다)```the ```implications(결과)``` of the user-micropost association by using the console
- We first invoke the console with rails console at the command line, and then ```retrieve(되찾아오다)``` the first user from the database using User.first

**important**
- Listing 2.11
- Listing 2.12
- rails console
  - >> first_user = User.first
  - >> first_user.microposts
  - >> micropost = first_user.microposts.first
  - >> micropost.user

##### 2.3.4 Inheritance hierarchies
**important**
- class User < ActiveRecord::Base
- class Micropost < ActiveRecord::Base
- Figure 2.16
- ```class UsersController < ApplicationController```
- ```class MicropostsController < ApplicationController```
- ```class ApplicationController < ActionController::Base```
- Figure 2.17


##### Deploying the toy app
**important**
- git push heroku
- heroku run rake db:migrate

[[Chapter 3 Mostly static pages]]