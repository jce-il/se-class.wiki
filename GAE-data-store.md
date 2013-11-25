This tutorial is used as a tutorial for the GAE Data Store. As always, a better tutorial is provided by the same company that provides the Datastore, Google, [here](https://developers.google.com/appengine/docs/java/datastore/)

## The DataStore
DataStore, in general, is a generalization of the Database concept.
A DataStore stores objects, and not just lines. That means that the DataStore will need to use some [Serialization](http://he.wikipedia.org/wiki/%D7%A1%D7%A8%D7%99%D7%90%D7%9C%D7%99%D7%96%D7%A6%D7%99%D7%94) In order to store and get objects from itself.
## Persistence Manager
The Persistence Manager is a class responsible for the **structure** of your database.
The Persistence Manager should be unique per Data Store used (since we use only 1 DataStore at the moment, it should be a singleton)
Code example for the Persistence Manager:
<code>
  package dbManager;

  import javax.jdo.JDOHelper;

  import javax.jdo.PersistenceManagerFactory;

  public final class PMF {
      private static final PersistenceManagerFactory pmfInstance =
          JDOHelper.getPersistenceManagerFactory("transactions-optional");

      private PMF() {}

      public static PersistenceManagerFactory get() {
          return pmfInstance;
      }
  }
</code>
## Preparing the classes

## Preparing the connection to the DataStore

## Using the DataStore 