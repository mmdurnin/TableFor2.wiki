This project's components will be organized in the following structure:
* `Root`
  * `App`
    * `Header`
    (main components)
    * `Footer`

Main components are as follows:
* `"/"`
  * `SearchForm`
  * `CitiesIndex`
  * `SignUpForm`
  * `SignInForm`

* `"/restaurateur"`
  * `RestaurateurIndex`

* `"/restaurateur/new`
  * `NewRestaurateurForm`

* `"/:city/restaurants"`
  * `SearchForm`
  * `FilterSearchForm`
  * `RestaurantsIndex`

* `"/:city/restaurants/:name"`
  * `ReservationForm`
  * `RestaurantDetail`
  * `ReviewsIndex`

* `"/profile"`
  * `SavedRestaurantsIndex`
  * `ReviewsIndex`
  * `ReservationsIndex` 