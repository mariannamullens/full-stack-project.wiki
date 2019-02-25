Note: there are a few modals that I'm not sure how to fold into some of these frontend views. Mostly the Add Bill view on /dashboard, /friends/:id, and /all.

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
  * `Header`
  * `LeftNav`
    * `FriendsIndex`
      * `FriendsIndexItem`
    * `CreateFriendForm`
  * `MiddlePanel`
    * `FriendHeader`
    * `BillIndex`
      * `BillIndexItem`
  * `RightPanel`
* `/all`
  * `Header`
  * `LeftNav`
    * `FriendsIndex`
      * `FriendsIndexItem`
    * `CreateFriendForm`
  * `MiddlePanel`
    * `BillHeader`
    * `BillIndex`
      * `BillIndexItem`
  * `RightPanel`
* `/activity`
  * `Header`
  * `LeftNav`
    * `FriendsIndex`
      * `FriendsIndexItem`
    * `CreateFriendForm`
  * `MiddlePanel`
    * `ActivityHeader`
    * `ActivityIndex`
      * `ActivityIndexItem`
  * `RightPanel`
