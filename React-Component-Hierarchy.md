## Functional Component Hierarchy
  * Root
     * App
         * NavBar
         * MainPage
         * Footer

## NavBar
   * NavBar
      * Components:
         * SessionButtonsContainer + SessionButtons

**Note**: All other components are rendered inside of MainPage

## Session
 * SessionFormContainer + SessionForm
   * Route: /#/login and /#/signup

## Sitters
 * SitterIndexContainer + SitterIndex
   * Route: /#/feed
   * State: sitters, users
   * Components:
      * SitterIndexItem

   * Route: /#/sitters/:sitterId
   * State: sitters[:id], users[:id], ui
   * Components:
      * Messages

   * Route: /#/sitters/:sitterId/messages

## Messaging
 * MessagesFormContainer + MessagesForm
   * Route: /#/users/users[:id]/feed
   * State: messages, users
   * Components:
      * MessagesIndexItem
