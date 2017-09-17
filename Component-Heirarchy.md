# React Component Heirarchy

## Functional Component Heirarchy

 * Root
   * App
     * Navigation Bar
     * Sidebar
        * Projects
          * Tasks
        * Teams
     * Tasks
     * User Profile

# Session

* SessionFormContainer + SessionForm
* Route: /#/login and /#/signup
* State: errors.login

# Navigation Bar

## Navigation Bar

* Components:
  * SessionButtonContainer, SessionButton
  * State: session

# Sidebar

## Sidebar

* Components:

  * ProjectIndexContainer, ProjectIndex 
  * State: ui, projects[id], users[id]
  * Route: /#/projects/:id


