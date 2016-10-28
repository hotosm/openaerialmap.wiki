Marked in repo as OAM Version 2 milestone. This page will be kept up to date on scope and key goals for the next phase of work. Discussions around key goals and progress will be separated out into a ticket and marked here.

Development Seed will be leading out much of this work but will list specific goals and tasks where other contributors are leading out. 

### OAM core: 

* Documentation for setting up, configuring and managing a local OAM instance
* Develop Docker or scripts to support configuration and deployment (of all components)
* Allow imagery to be indexed from local filestore and geonode
  - sample imagery: http://52.64.9.136/search/?keywords__slug__in=imagery&limit=100&offset=0

### Other OAM improvements:

* Upload local files (web-based uploading)
* Develop additional metadata elements for OAM Catalog
* Base layer switcher for OAM Browser

### Imagery Request App

* UX / UI (using OAM design system)
* User stories: 
  - User management using auth0 (discovery and implementation)
As a collection planner, create a new task via map drawing or file upload. Each task also has metadata. CRUD for tasks. Assign tasks to surveyors.
  - As a surveyor provide updates on tasks assigned to him/her
  - As an anonymous user be able to see all the tasks and their progress
* Support different background layers (enable a comparison)