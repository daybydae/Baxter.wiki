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

 * ProfileIndexContainer + SitterIndex
   * Route: /#/sitters/:sitterId
   * Components:
      * SitterIndexItem

 * SitterShowContainer + SitterShow
   * Route: /#/sitters/:sitterId

## Bookings
 * BookingsFormContainer + BookingsForm
   * Route: /#/users/users[:id]/feed
   * Components:
      * BookingsIndexItem
