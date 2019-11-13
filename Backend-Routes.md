# **HTML**
* `GET /`  `StaticPagesController#root`

# **API Endpoints**

**`users`**
* `POST` `/api/users` - allows users to sign up
* `GET` `/api/users/:id` - shows current users shows page
   * user show page will have show,create,update, and delete for bookings
* `GET` `/api/reservations/:user_id` - shows the users reservations


**`session`**
* `POST` `/api/session` -login user
* `DELETE` `/api/session` -logout user

**`restaurants`**
* `GET` `/api/restaurants` -restaurant index
* `GET` `/api/restaurants/:id` -restaurant show
   * restaurant show will render review form 
   * restaurant show will render the reviews index

**`reservations`**
* `POST` `/api/reservations` - reserve a table
* `PATCH` `/api/reservations/:id` - reservations edit
* `DELETE` `/api/reservations/:id` - cancel reservations


**`reviews`**
* `POST` `/api/reviews` - create review
* `PATCH` `/api/reviews/user_id` - edit a review
* `DELETE` `/api/reviews/user_id` - delete a review

