![image](https://user-images.githubusercontent.com/49614279/197382818-4b64b56a-e662-4157-b892-036e2f2705b6.png)

Task could be in different states:
##### Moderation
After creation, moderator checks the task description, approved or reject the content.
In the case of "approved" task is going to be published and goes into "Published" state. In the other case it's will be closed.
##### Published
After publishing task waiting for his master and could goes just into the "In progress" state.
##### In Progress
If repaired was failed by cancelling an appointment, for example, or task could be too difficult for the master, task state returns into "Published" state.
In case of successful repair, task state updates to "Fixed" state
##### Fixed
If everyone is happy with the repair, then task will be closed. Otherwise, state will be returned to "In progress".