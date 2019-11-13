**Components:**
* `Root`
  * `App`
    * `NavBar`
    * (main components)
    * `Footer`
These routes will be defined in `App` and will render certain components between `NavBar` and `Footer`
*  /
  * `splash`
* `/login`
  * `LoginForm`
* `/signup`
  * `SignupForm`
* `/users/:userId`
  * `ProfileComponent`
  * `ReservationIndex`
     * `ReservationIndexItem`
  * `ReservationForm`
     * `update/destroy`
  * only available when logged in
* `/restaurants`
  * `RestaurantIndex`
* `/restaurants/:id`
  * `RestarauntShow`
    * `ReviewCreateForm`
    * `ReviewIndex`
    * restaurant component will render the review form
    * restaurant component will show index of reviews




