# Frontend Routes and Components

* `/`
  * Splash/Landing Page
* `/signup`
  * SessionForm
* `/login`
  * SessionForm
* `/home`
  * Topbar
  * Sidebar
  * UsersTasksDueList
  * UsersTasksItem
  * UsersProjectsList
  * UsersProjectItem
* `/projects/:projectId`
  * Topbar
  * Sidebar
  * `/projects/:projectId/list`
    * ListHeader
    * ListTable
    * ListProjectSection
    * ListProjectTask
    * ListProjectSubtask
    * ListProjectTaskForm
  * `/projects/:projectId/board`
    * BoardHeader
    * BoardBoards
    * BoardProjectSection
    * BoardProjectTask
    * BoardProjectSubtask
    * BoardProjectTaskForm
    * BoardProjectSubtaskForm
* `/profile`
  * UsersTasksIndex
  * UsersTasksItem
  * UsersTasksForm
  * ProfileComponent