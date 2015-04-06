right now this page only collects notes regarding the upcoming socket.io refactoring:
- each room should represent a branch
- two level rooms are needed (one for the project and a sub-room for the branch)
- we have to fix the reconnection issues (right now the socket.io:manager is not used at all, but we could gain from it)
