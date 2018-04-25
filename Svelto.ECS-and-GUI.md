It's simple to get confused when it's time to develop GUIs. GUIs are probably the most awkward part to develop in a game. Especially because game developers are often not web or desktop application developers, they may not know many of the vast amount of principles and theories behind the development of GUIs. For example, the Inversion of Control Container was initially designed and makes much more sense to be used for GUI based applications.

It would be a big mistake to think that libraries like NGUI, UnityGUI and so on are GUI frameworks. The are only libraries to render, but not manage, GUIs.

There isn't much available for Unity in this sense, many more or less frameworks are present on github and some examples are:

* https://github.com/AvaloniaUI/Avalonia (seems cool)
* https://github.com/chromealex/Unity3d.UI.Windows
* http://www.noesisengine.com/ (ugh super expensive, probably because it includes the renderer as well)

Knowing that MVVM is possibly the best pattern for GUI development, Svelto.ECS can get very close to it if used in the right way. Remember that the pattern alone is not enough to have a complete GUI framework, it would need also:

* data binding
* view serialization (like xaml)
* view states (same view with different states)
* view hierarchy (relationship between views)
* data injection
* a service layer

in Svelto.ECS this how you can map the single entities:

* the implementors are your views. In Unity, when implementors are monobehaviour, they hold your GUI elements
* the Entity Components are your models. They old the transient data of your views
* The engines are your ModelView (presenter), they hold the logic of the GUI
* DispatchOnSet and DispatchOnChange is used as databinding. Either the view or the presenter can change the same data through the entity component. I.E.: when the engine (presenter) changes the data of the component (model), the implementor (view) that is listening to the dispatch on set, can change the text in the label.
* if you have a Service Layer, the engines can trigger service request to load data from external data sources. The service request return the data through a DTO (Data Transfer Object), which is used to initialize or set the values of entity components (models).
* of course view state, view serialization and view hierarchy is up to you to manage at this moment.
