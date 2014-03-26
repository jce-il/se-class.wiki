This tutorial is used as a tutorial for the GAE Data Store. As always, a better tutorial is provided by the same company that provides the Datastore, Google, [here](https://developers.google.com/appengine/docs/java/datastore/)

## The DataStore
DataStore, in general, is a generalization of the Database concept.
A DataStore stores objects, and not just lines. That means that the DataStore will need to use some [Serialization](http://he.wikipedia.org/wiki/%D7%A1%D7%A8%D7%99%D7%90%D7%9C%D7%99%D7%96%D7%A6%D7%99%D7%94) In order to store and get objects from itself.
## Persistence Manager
The Persistence Manager is a class responsible for the **structure** of your database.
The Persistence Manager should be unique per Data Store used (since we use only 1 DataStore at the moment, it should be a singleton)
Code example for the Persistence Manager:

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
## Preparing the classes
Classes should help the persistence manager with telling him which properties are important, and which aren't. In addition, in order to use search in the future, some property should be defined as the key.

Example code:

    package dbManager;

    import javax.jdo.annotations.PersistenceCapable;
    import javax.jdo.annotations.IdentityType;
    import javax.jdo.annotations.Persistent;
    import javax.jdo.annotations.PrimaryKey;

This line allows us to work with the Persistence Manager on that class

        @PersistenceCapable(identityType = IdentityType.APPLICATION)
        public class SomeKindOfDataClass
        {
	
This line tell the persistence that this field is the primary key of this class. This means that this key is unique in the database.

	    @PrimaryKey
	    public String someNameID;
This line tell the persistence manager to save the next field

	    @Persistent
	    public String someField;
	    
	    public SomeKindOfDataClass(//constructor arguments) 
	    {
	    	super();
	    	//some constructor actions
	    }

    }
Note that the class is a regular class. it can have other fields, and methods as well.
## Preparing the connection to the DataStore
Usually, we have one datastore, or one database. In that case it is recommended that your project will have a singleton class that can connect to your database.
Example code for connection to the DataStore:

    package dbManager;

    import javax.jdo.PersistenceManager;

    import com.google.appengine.api.datastore.DatastoreService;
    import com.google.appengine.api.datastore.DatastoreServiceFactory;
    public final class DataStoreDatabaseManager
     {
     	DatastoreService datastore = DatastoreServiceFactory.getDatastoreService();
     	PersistenceManager pm = PMF.get().getPersistenceManager();
     	private DataStoreDatabaseManager() {}
     	private static DataStoreDatabaseManager instance = null;
    	public static DataStoreDatabaseManager getInstance()
     	{
    		if (instance == null)
	     		instance = new DataStoreDatabaseManager();
     		return instance;
    	}

    }
## Inserting data to the DataStore
Simply enough, you can use the PMF to insert data into your DataStore:

    MyClass c = new MyClass();
    c.key = "a";
    c.TheField = "b";
    PMF.get().getPersistenceManager().makePersistent(c);

However, that would be not object oriented. Do those actions inside the Database Manager, and thus you will be able to switch to other types of databases easily.

## Getting data from the DataStore 
The syntax for querying the datastore is not unique, and can be done in many ways. The following will give a short code example for querying all the classes of type "MyClass" with their field "TheField" equals "TheValue](

    PersistenceManager pm = PMF.get().getPersistenceManager();
    javax.jdo.Query query = pm.newQuery(MyClass.class);
    query.setFilter("TheField== valueParameter");
    query.declareParameters("String valueParameter");
    List<MyClass> list = (List<MyClass>) query.execute("theValue");

And the <code>list</code> variable will contain all the classes fitting that condition

Use the query inside the DataBase manager or some data manager, and not throughout your code.
## Watching your data when debugging
Usually when debugging, your server is deployed to http://localhost:8888.
Once the server is deployed locally, you can watch your data in http://localhost:8888/_ah/admin by clicking the DataStore Viewer.


## Common Issues
### Not having JDO
Instructions about where to get JDO can be found (here)[https://developers.google.com/appengine/docs/java/datastore/jdo/overview].
