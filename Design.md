### Scope

The scope of this document is to list and detail the major design decision of the virtual-assistant project. This includes design patterns, class structures, and use-cases.

### Design Patterns

For implementing user flows, we use the *callback* pattern, as it is default in nodejs.
Another nodejs default is the use of Singleton "classes"(modules). We implement this in the Google API client module.
We also use the express module-s builtin support for the Middleware pattern to implement different user flows.

### Class Diagram

> NOTE: Since we are using nodejs and python as our primary languages for the project, there aren't many classes used, so a module diagram will be used instead.

[[img/class.png]]

### Sequence Diagram

The below diagram shows the basic flow.
A few things to note:
> Additional steps may be included for certain request types.
> In case of a action, the assistant might open another app, or display a image/video to the user.
> Some request-response pairs might be stored in a database for faster retrieval.
> A different search endpoint might be used for certain types of requests. (Example: Video requests will be search using the youtube API) 

[[img/Scenario.png]]