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

   * Route: /#/sitters/:sitterId
   * State: sitters[:id], users[:id], ui
   * Components:
      * Messages
         * State: sitters[:id], users[:id], messages, ui *SitterMessagesFormContainer

   * Route: /#/sitters/:sitterId/messages
   * State: sitters[:id], users[:id], ui

## Messaging
 * MessagesFormContainer + MessagesForm
   * Route: /#/users/users[:id]/feed
   * State: messages, users
   * Components:
      * MessagesIndexItem
         * State: messages[:id], users[:id], ui 