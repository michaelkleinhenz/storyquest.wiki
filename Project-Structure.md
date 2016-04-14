StoryQuest is a compound system consisting of an editor based on web technology and a series of clients based on various technologies based on the specific target platform technologies. This document describes the basic technology and architecture of the various components.

# Editor

The editor itself consists of two distinct components: the frontend, based on HTML5 and the backend, based on a nodeJS service container. The frontend is a pure HTML5 application running in all current browsers and based on AngularJS. It communicates to the nodeJS backend with stateless REST calls. The communcation doesn't use any HTTP states to keep the system scalable.

The backend is based on nodeJS and provides the REST endpoints and the static hosting for the AngularJS frontend. The backend also authenticates requests based on a filter chain and a custom state mechanism.

Data is stored on the filesystem (for the project content data) and in a CouchDB (for the user data and project metadata). The project data is at all times synced to the filesystem to allow parallel manual editing of projects. One of the design goals was to enable editing projects via the web editor and an offline development environment in parallel.

All project data is stored in a project-specific directory under the `projects` directory. 


 

| First Header  | Second Header |
| ------------- | ------------- |
| `client-android`  | Content Cell  |
| `editor`  | Content Cell  |


| First Header  | Second Header |
| ------------- | ------------- |
| `client-android`  | Content Cell  |
| `editor`  | Content Cell  |