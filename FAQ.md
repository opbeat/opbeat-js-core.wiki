# Route change definition

We rely on router libraries (such as ui.router or ngRoute if you're using AngularJS) to detect route changes. This is of course after the framework (e.g. AngularJS) has loaded in the page and has initialised your application. Furthermore we keep track of async tasks (such as XHR) during a route change, so we consider a route change as finished only when all of the tasks related to it are finished.

