1. **What does ```app = Flask(__name__)``` do?**<br/>
* ```Flask``` is a Python class datatype. In other words, ```Flask```  is the prototype used to create instances of web application. Therefore, this line of code creates an instance of ```Flask``` class for our web named ```app```.<br/>
2. ```app.config["TEMPLATES_AUTO_RELOAD"] = True```<br/>
* **```config```** is an attribute of the **```Flask```** object. It is a subclass of a ```dict``` and can be modified just like any dictionary.<br/>
* The ```TEMPLATES_AUTO_RELOAD``` is a configuration values when set to ```True``` will automatically reload the templates when they are changed. If not set, it will be enabled in debug mode.<br/>
2. ```db.execute``` always returns an array, e.g. with rows[0]["cash"], even though only one "cash" value associated with a user is selected, in order to access that first row, we need to access the first row of the array "rows" before going to the index of "cash" in order to get that value. <br/>
```rows = db.execute(SELECT cash FROM users WHERE id = :id", id=session["userid"])```

