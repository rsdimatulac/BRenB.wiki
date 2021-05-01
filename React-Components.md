# React Components

### Frontend components are organized as follows:

* `Root`
  * `App`
    - `Navbar`
    - `Main`
    - `Footer`

### The following routes, defined in `App`, will render components between `Navbar` and `Footer` except `SearchPage`.

* `/`
    * `HomePage`

* `/search`
    * `SearchPage`

* `/listings/:id`
    * `ShowPage`

* `/bookings`
    * `BookingPage`

* `/users/:id`
    * `ProfilePage`

* `/undefinedRoutes`
    * `PageNotFound`

#### Login and Signup Forms are modals which can be accessed on the Navbar dropdown menu.