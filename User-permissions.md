The user permissions can be found in the `admin_permissions` table. 

In the MWB Partners Admin web app, the permissions are as follows:
* `is_admin`: the user has access to all organizations and centers.<br>
The main menu contains `Dashboard`, `Mentors`, `Students`, and `Centers`.

* `is_org_manager`: the user has access to his/her organization (according to the `manager_id` field from the `organizations` table) and associated centers.<br>
If `has_mentors` for that organization is true in the `organizations` table, the main menu contains `Dashboard` and `Mentors`.<br>
If `has_mentors` is false in the `organizations` table, the main menu contains `Dashboard`, `Students`, and `Centers`.

* `is_center_manager`: the user has access to his/her center, according to the `manager_id` field in the `organizations_centers` table.<br>
The main menu contains `Dashboard`, `Students`, and `Centers`.