##State model

## Welcome

An (anonymous) user has just landed. We do not know what this user can do here.

__Url:__ `/`

## 404

Could not retrieve content.

__Url:__ `/404`

## 404

Could not retrieve content.

__Url:__ `/404`

## 401

Unauthorized error.

__Url:__ `401`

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

Abstract state. Redirects to default branch if not specified.
Open a project in view or edit mode depending on access rights.

__Url:__ `/project/:serverId/:projectId`

### Project.Commits

Commit history back from attribute specified. If no attribute, opens default branch.

__Url:__ `/project/:serverId/:projectId/commits/:branchNameOrCommitHash`

### Project.Commits

Commit history back from attribute specified. If no attribute, opens default branch.

__Url:__ `/project/:serverId/:projectId/commits/:branchNameOrCommitHash`

### Project.Branches

List all branches

__Url:__ `/project/:serverId/:projectId/branches

### Project.Commit

Open branch.

Abstract. Redirects to root if no object specified.

Shows diff of commit specified. If no attribute, opens default branch.

__Url:__ `/project/:serverId/:projectId/commit/:branchNameOrCommitHash`

### Project.View

__Url:__ `/project/:serverId/:projectId/view/:branchNameOrCommitHash/:objectPath`

### Project.edit

__Url:__ `/project/:serverId/:projectId/edit/:branchNameOrCommitHash/:objectPath`

