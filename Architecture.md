In a nutshell, the architecture of the project is as follows:

* Each page has one or more properties whose type is that of a [repository](http://martinfowler.com/eaaCatalog/repository.html) interface.
* We configure the Autofac DI container to use property injection to populate the page properties with a concrete
  implementation of the relevant repository interface
* The page surface has an `ObjectDataSource` component. We add a handler for its `ObjectCreating` event to wire the component to the relevant property (this is the only bit of boilerplate required. Theoretically, it's possible to subclass the `ObjectDataSource` to introspect its parent and do the wire-up itself.)

What does this give us?

* Because we're using an `ObjectDataSource`, we can test the front-end using any old CLR object, not necessarily one from a database

Note that in this application, intended for a driving school employing a couple of dozen people at most, the repositories are injected directly into the page. For a larger scale application, a services layer between the front-end and data layer could be added using WCF or similar. Also, by injecting the repository objects directly, we're kind of assuming that all operations carried out through the UI are basic CRUD; we really need a set of "business objects" in between in which to implement more complex logic (for example, making a lesson appointment will probably involve some fairly elaborate logic to check for availablility, etc.)


###Caveats

I never got to try this in any kind of production environment; it occurred to me years after working with Webforms was A Thing for me. Classic [esprit de l'escalier](https://en.wikipedia.org/wiki/L%27esprit_de_l%27escalier)