* Root
    * App
        * NavBar
        * Main Component
        * Footer

* /login
    * SessionForm
* /signup
    * SessionForm

* /groups
    * results of search performed from main Component

* /groups/:groupid
    * detailed information regarding a specific groupid
    * group members component hidden unbless current_user = group member
* /groups/:groupid/:eventid
    * information about a specific event for a group

* /users/:userId
    * displays public user profile if current_user != userId
    * displays personal profile is self
        * includes joined groups and upcoming events