# NURSE TASK MANAGEMENT SYSTEM
>This is a task management system for nurses in hospitals and clinics in Ghana. This software is designed to help nurses go by their daily activities with ease and be able to keep track of tasks assigned to them.


## FUNCTIONAL REQUIREMENTS

### 1. UPDATE TASK
>This requirement is to allow the nurses to update a particular task. The title, description, status, start date and end date of a particular task can be updated by a nurse. There is a constraint on the updating of a task. A task can be updated only by the user/nurse that created it.

SEQUENCE DIAGRAM
![Update Task Sequence Diagram](http://cs.ashesi.edu.gh/~csashesi/class2016/fredrick-abayie/softwareegineering/projectimg/Update%20task%20sequence%20siagram_Update%20Task.png)

### 2. ARCHIVE TASK
>This requirement is to allow the nurses to archive a particular task. The archiving of a task does not mean the nurse cannot access that particular task. But rather its is labelled as archived in the database. The nurse will however see archived tasks when the archived tasks button is clicked then a list of all tasks achieved will be displayed.

SEQUENCE DIAGRAM
![Archive Task Sequence Diagram](http://cs.ashesi.edu.gh/~csashesi/class2016/fredrick-abayie/softwareegineering/projectimg/Archive%20task%20sequence_Archive%20Task.png)

### 3. VIEW TASKS
>This requirement is to allow the nurses to view a list of all their tasks.The nurse has access to this view when he or she logs in.

SEQUENCE DIAGRAM
![View Tasks Sequence Diagram](http://cs.ashesi.edu.gh/class2016/david-tandoh/se/viewtask.png)

### 4. VIEW NURSES
>This requirement is to allow the supervisors to view the details of all the nurses on the system. 


SEQUENCE DIAGRAM
![Add Nurse Sequence Diagram](http://cs.ashesi.edu.gh/class2016/david-tandoh/se/viewnurses.png)

### 5. ADD NURSE
>This requirement is to allow the supervisors to add new nurses to the system.The supervisor enters the nurses details into a form and submits the nurse's details.


SEQUENCE DIAGRAM
![Add Nurse Sequence Diagram](http://cs.ashesi.edu.gh/class2016/david-tandoh/se/addnurse.png)

### 6. ADD TASK
>This requirement is to allow the supervisors to add new Task to the system.The supervisor enters the task details into a form and submits the task details.

SEQUENCE DIAGRAM
![View Tasks Sequence Diagram](http://cs.ashesi.edu.gh/~csashesi/class2016/julateh-mulbah/pictures/ADDTASK.jpg)

###7. Delete TASK
>This requirement is to allow the supervisors to delete a task from the system.The supervisor enters the task id into the delete task text field.

SEQUENCE DIAGRAM
![View Tasks Sequence Diagram](http://cs.ashesi.edu.gh/~csashesi/class2016/julateh-mulbah/pictures/DELETETASK.jpg)

###8. Delete NURSE
>This requirement is to allow the supervisors to delete a nurse from the system.The supervisor enters the nurse id into the delete nurse text field and click delete.

SEQUENCE DIAGRAM
![View Tasks Sequence Diagram](http://cs.ashesi.edu.gh/~csashesi/class2016/julateh-mulbah/pictures/DELETE%20NURSE.jpg)

###9. Search Task
>This requirement is to allow the users search for a task of the nurses from the system.The users will enter the detail such as the nurse id into the search nurse text field and click search.Upon that click it should display the searched text or display unsuccessful search if the search is invalid.

SEQUENCE DIAGRAM
![Search Task Sequence Diagram](http://cs.ashesi.edu.gh/class2016/david-tandoh/se/Search%20Task%20Sequence%20Diagram.jpg)

###10.  Task Detail
>This requirement is to allow the users preview a task of the nurses from the system.The users will enter the detail such as the task id into the detail  text field and click Task Detail.Upon that click it should display the task details such as as task title, user first name, users surname, users picture, start
date and end date of task, or display failed to load preview if the information is invalid.

![Task Detail Sequence Diagram](http://cs.ashesi.edu.gh/class2016/david-tandoh/se/Task%20Detail%20Sequence%20Diagram.jpg)

###11. Search Created Task
>This requirement is to allow the users search for a created task by the nurses from the system.The users will enter the detail such as the task name or nurse id into the search created text field and click search.Upon that click it should display the searched text or display unsuccessful search if the search is invalid.

SEQUENCE DIAGRAM
![Search Task Sequence Diagram](http://cs.ashesi.edu.gh/class2016/david-tandoh/se/SearchCreatedTask%20Sequence%20Diagram.jpg)


## NON-FUNCTIONAL REQUIREMENTS

### 1. LOGIN
>This is a non-functional requirement for the nurse task management system. This enables security in the system. Also a constraint for user of the system. Only users with login details will be allowed access to the >system to protect user personal data.

SEQUENCE DIAGRAM
![Login Sequence Diagram](http://cs.ashesi.edu.gh/~csashesi/class2016/fredrick-abayie/softwareegineering/projectimg/Login%20sequence_Login.png)

[Download Project](http://cs.ashesi.edu.gh/~csashesi/class2016/fredrick-abayie/softwareegineering/)