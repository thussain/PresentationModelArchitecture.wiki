# About this Document
The wiki outlines a typical high level application architecture and attempts to motivate UI architects to think beyond MVC pattern and solve emerging development complexities in large codebases. The repository provides a reference implementation of a modern architectural pattern, PresentationModel, to address the discussed issues.

# Architectural Goal: time-to-market
Though a high level architecture (see next section) provides a solution to meet functional requirements, it does not provide enough detail on the following objectives that impact time-to-market:
* **Modifiability** – Developers should be able to modify existing functionality quickly and confidently (i.e. without side effects)
* **Testability** – Complex responsibilities of the user interface can be made to demonstrate their faults through testing. [*At least 40% of the cost of developing well-engineered systems is taken up by testing*](http://moustafarefaat.com/moustafapws/softarcreview.aspx)
* **Performance** – Application performance does not impact developer productivity (at least not directly) however getting to market fast with poor performing application will be a total failure. Hence the User Interface should respond to user request in acceptable time limits. This includes generating and rendering views, a step in workflow and completing a transaction.
There are various other quality attributes such as Security, Availability and Scalability. However they generally do not have a significant impact on time-to-market.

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


# Development Complexities of Interactive User Interface
There are three big issues for building and maintaining “interactive” user interface development:

![UI Complexities](https://github.com/thussain/PresentationModel-using-YUI3/raw/master/docs/images/UIComplexities.png)
* **State** – the current data snapshot of your user interface. Based on the state, a specific user action (such as clicking a button) will have different results. The more states a view has the more complex user interface code is. 
* **Logic** – Any piece of code that modifies the view (such as enabling a checkbox) is presentation logic. Furthermore, it actively uses view State to make its decisions. 
* **Synchronization** – User interface co-ordinates synchronization of data between UI elements (such as text boxes and tables) and business objects (Model). 

*For the remainder of this wiki, these complexities are referred as “big three”.*

What about the actual display? Isn’t that complex? Display here refers to the layout (Vertical, Side-by-side etc) and widgets (textbox, checkbox, labels, tables etc). Display is not that complicated! Writing an html input tag for a textbox is a simple piece of code. Even enabling/disabling the textbox is one simple API or CSS class modification. Widgets in use have their APIs tested by the widget provider. What needs testing is the logic that will decide when the textbox should be enabled or disabled.
So in order to boost and maintain development productivity we must simplify:
* coding and maintaining presentation state, logic and synchronization
* separate humble pieces of code (Display) from complex ones (the big three)
* further separate the big three from each other so that they can unit tested

The above three are the *guiding principles* for the “View” architecture defined below.


