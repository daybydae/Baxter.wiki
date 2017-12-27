## Functional Component Hierarchy
  * Root
     * App
         * NavBar
         * MainPage
         * Footer

## NavBar
   * NavBar
      * Components:
         * SessionButtonsContainer 
         * SessionButtons

**Note**: All other components are rendered inside of MainPage

## Session
 * SessionFormContainer + SessionForm
   * Route: /#/login and /#/signup

## Sitters
 * SitterIndexContainer + SitterIndex
   * Route: /#/feed
   * Components:
      * SitterIndexItem

## Booking
 * BookingsFormContainer + BookingsForm
   * Route: /#/users/users[:id]/feed
   * Components:
      * BookingsIndexItem
