[Interface design](https://drive.google.com/file/d/1z6ShUwjFClwcV6DfrBMGOlxB_mYWQZ14/view?usp=share_link)

This app is for children and parents, it can help to organize children, to make habits for doing needed work, and to make some schedule of good stuff. It will be an entertainment process for the achievement of goals written by children. It will be good practice for children to decide their tasks and goals.


As an admin I want to have the possibility to add a new Task, edit, delete  and evaluate it. 
As an admin I want to have the possibility to add a new Goal,  edit, delete  and evaluate it. 
As an admin I want to have the possibility to move some Goal up and down.
As an admin I want to have the possibility to add some Bonus.


As a user  I want to have the possibility to add a new Task, edit and delete it.
As a user  I want to have the possibility to add a new Goal, edit and delete it.
As a user I want to have the possibility to move some Goal up and down.


In first l registration I have to indicate name of the Child and name of the Parent. The Parent creates a password for the next logging as admin. 

App has two buttons for log in - the first has the name of Child, the second  - name of Parent. When I press the Parent button for login, I have to type the password.

In the Task column we have 7 edit fields, and Add, Edit, Done, and Delete buttons. Next to each Task is an edit field for marks. When I put the mouse in one Task field, I can type text without validation or choose the Task from the list of saved previous tasks.
 
When admin makes the Task as done, value is added to the value of the first Goal, the field is cleaned and moved down. 

Next to each Goal is the edit field for value made by Parent as the second number. The first number is the sum that indicates how many marks have been added for completing this Goal. When the Goal is completed, it moves to the next column Prizes which has three possible successful Goals. Parent can delete this Prize after the real conclusion.

Admin can choose some bonuses, when pressed, value is added to sum of the first Goal value.

When I want to edit or delete some Task or Goal, I have to choose it and then press the needed button for edit or delete.

For all text edit fields, we can type max 40 symbols, for all numbers fields only numbers, max of 5 symbols. 

### **High level domain model:**
1. User
2. RoleUser
3. Task
4. Goal
5. Prize

### **System operations:**

* User[] FindAllUsers(filter, User id)
* User FindUserById(User id)
* User CreateUser(User user)
* User EditUser(User user, User id)
* Boolean DeleteUser(User id)
_________

* Role GetRoleUser(User id)
* Role SetRoleUser(Role role, User id)
_______

* Task[] FindAllTasks(filter, User id)
* Task FindTaskById(Task id)
* Task CreateTask(Task task)
* Task UpdateTask(Task task, Task id)
* Boolean DeleteTask(Task id)
______

* Goal[] FindAllGoals(filter, User id)
* Goal FindGoalById(Goal id)
* Goal CreateGoal(Goal goal)
* UpdateGoal(Goal goal, Goal id)
* Boolean DeleteGoal(Goal id)
______________
* Prize[] FindAllPrizes(filter, Prize id)
* Prize FindPrizeById(Prize id)
* Prize CreatePrize(Prize prize)
* UpdatePrize(Prize ), Prize id)
* Boolean DeletePrize(Prize id)
