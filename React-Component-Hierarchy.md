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
            * State: session

**Note**: All other components are rendered inside of MainPage

## Session
   * SessionFormContainer + SessionForm
      * Route: /#/login and /#/signup
         * State: errors.login

## Sitters
   * SitterIndexContainer + SitterIndex
   * Route: /#/feed
   * State: sitters, users
   * Components:
      * SitterIndexItem
         * State: sitters[:id], users[:id], ui *SitterShowContainer

   * Route: /#/feed
   * State: sitters, users
   * Components:
      * SitterIndexItem
         * State: sitters[:id], users[:id], ui *SitterShowContainer

   * Route: /#/feed
   * State: sitters, users
   * Components:
      * SitterIndexItem
         * State: sitters[:id], users[:id], ui *SitterShowContainer

## Messaging
   * MessagesFormContainer + MessagesForm
   * Route: /#/users/users[:id]/feed
   * State: messages, users
   * Components:
      * MessagesIndexItem
         * State: messages[:id], users[:id], ui 