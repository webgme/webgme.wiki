##State model

## Welcome

An (anonymous) user has just landed. We do not know what this user can do here.

__Url:__ `/`

## Auth

Abstract state. Redirects to Auth.Login.

__Url:__ `auth`

### Auth.Login

Login form.

__Url:__ `auth/login`

Redirects to Dashboard when successful.

### Auth.Register

Registration form.

__Url:__ `auth/register`

### Auth.PasswordReset

__Url:__ `auth/passwordReset`

### Auth.Logout

Redirects to Welcome.

__Url:__ `auth/logout`

## Dashboard

__Url:__ `/dashboard`

Access/manage projects and account.

### Dashboard.Account

Account information

__Url:__ `/dashboard/account`

### Dashboard.Account.Edit

Edit Account information/connect account at remote servers.

__Url:__ `/dashboard/account/edit`

### Dashboard.Projects

Show/manage projects (grouped by server)

__Url:__ `/dashboard/projects`

### Dashboard.Projects.CreateNew

__Url:__ `/dashboard/projects/:serverId/createNew`

### Dashboard.Projects.Show

Shows project meta data

__Url:__ `/dashboard/projects/:serverId/:projectId`

### Dashboard.Projects.Edit

Edit project meta data

__Url:__ `/dashboard/projects/:serverId/:projectId/edit`

### Dashboard.Projects.Destroy

Destroy project

__Url:__ `/dashboard/projects/:serverId/:projectId/destroy`

## Project

Open a project.

__Url:__ `/project/:serverId/:projectId`


