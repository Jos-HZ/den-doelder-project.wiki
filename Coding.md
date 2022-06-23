## Coding conventions:
For the coding conventions within this project we use the indicated laravel convention unless stated otherwise, the laravel conventions can be found on the laravel docs page

## Add CRUD module:
in this project, there are four roles: Administrative assistant, transport driver, production worker, and admin for each of these roles, there is a folder for views and controllers, the routes are also divided for the roles.
Suppose you want to create a CRUD module for the administrative assistant to create an order.

## Views:
Your views for this CRUD are still in the default location, just because a teacher has to be able to do it you put them in the folder production worker, within that folder all views are sorted by subject, so you create a folder "_transport-driver_", and in that folder, you find all the views.


## Controllers:
Controllers are done in the same way as the views, there is a folder per role, in this folder you put controller "_ProductionWorkerController_" so it stays organized.

## Routes:
Routes: routes are done in a similar way, they are sorted by name, when you create a new one it is on the following format: "name+subject_name" with a link to the controller of the subject under the folder.
