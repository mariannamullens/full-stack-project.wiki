* `Root`
  * `App`
    * Contextual content goes here

`Header` cannot be a top level component because it is not displayed on the Signup page.

* `/`
  * `Header`
    * `LoginForm`
  * `Splash`
  * `SplashFooter`
* `/signup`
  * `SignupForm`
* `/dashboard`
  * `Header`
  * `LeftNav`
    * `FriendsIndex`
      * `FriendsIndexItem`
    * `CreateFriendForm`
  * `Dashboard`
    * `DashboardHeader`
    * `OweIndex`
      * `OweIndexItem`
    * `OwedIndex`
      * `OwedIndexItem`
  * `RightPanel`
* `/friends/:id`
    * `FriendHeader`
    * `BillIndex`
      * `BillIndexItem`
  * `RightPanel`
* `all`
    * `BillHeader`
    * `BillIndex`
      * `BillIndexItem`
  * `RightPanel`
