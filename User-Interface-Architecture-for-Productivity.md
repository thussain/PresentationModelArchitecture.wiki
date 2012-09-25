# Purpose
The wiki outlines a typical high level application architecture and attempts to motivate UI architects to think beyond MVC pattern and solve emerging development complexities in large codebases. The repository provides a reference implementation of a modern architectural pattern, PresentationModel, to address the discussed issues.

# **High Level Architecture -** ***MVC***
A typical user interface architecture complies with a Model-View-Controller triad architecture. The Controller is responsible for decoupling View from the Model and vice versa. View is responsible for displaying and enabling interactive user interface(s) for a specific workflow (i.e. one View per workflow). Model is responsible for providing View (workflow) agnostic data and operations on the domain entities. For enterprise applications, CRUD workflows are considered as primary use cases.

![High Level Architecture](https://github.com/thussain/PresentationModel-using-YUI3/raw/master/docs/images/HighLevelArchitecture.png)


## **Roles & Responsibilities**
* **Controller**
    * Serves requested resources by View
    * Retrieves Model requested by the View
    * Serves new View for the requested workflow
    * Gate keeping: 
        * Access validation for requested service (Model, Resources etc)
        * Sanitizes input parameters
        * (De)serialization of input/output
* **Model**
    * Encapsulates Domain Model
    * Authenticates operations (CRUD) on Domain Model
* **View**
    * Creating and rendering Widgets to display Model(s) in appropriate format
    * Internationalization: display various values such as text, dates and currencies according to user locale
    * Workflow navigation
    * Maintains View State
    * Presentation logic to for interactive experience
    * Notifying Controller when user switches to a different Workflow

## MVC-1, MVC-2, MVC-3,...MVC-N
Above explains *how I have used MVC*. Have you used it *exactly* the same way? Search the web for MVC images and you will find various different diagrams. Additionally, with the evolution of single-page apps, some client-side MVC frameworks have emerged. How does `controller` provides gatekeeping on client-side? These are not MVC frameworks but rather modifications to the original MVC and they solve different set of problems in UI architectures. 

**[MVC from Wikipedia](http://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)**

![MVC from Wikipedia](http://upload.wikimedia.org/wikipedia/commons/f/fd/MVC-Process.png)
