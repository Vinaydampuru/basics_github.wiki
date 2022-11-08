# UVM Configuration Database

Using uvm_config_db, is a base class which is derived from uvm_resource_db used to create a variable in the Database and set a value for that variable in any testbench components and the variables can be get into other testbench components without knowing their existence in the hierarchy.  
It’s almost like making some class variables global or public. Any testbench component can place handles and get handles to objects. In the database, handles are identified by assigned ‘type’ and ‘name’.  

There are two uvm_config_db functions, set() and get().  

Any verification component using set() will set the variable into db and can also give permission and visibility of the variable for any one of the verification components.  
The variable can be shared globally or made available to one or more specific testbench components.  
Verification components using get() check if there is a shared handle matching the used parameters. The get() function defines the object type, the name and hierarchical path to the object searched for.  

**syntax**:

`uvm_config_db#(type)::method(uvm_component cntxt, string inst_name, string field_name, type value);`  

where, **contxt** and **inst_name** are used to give the scope for the variable who have the permission to access the variable from db.  
       **field_name** is used to give a variable name which is going to be stored into db.  
       **value** is when it is **set()** method then it is the value for the variable declared.  
       **value** is when it is **get()** method then it is the variable where the value from db has to be stored.  

All the functions in uvm_config_db#(T) are static, so they must be called using the :: operator.  

**For example**:  

`uvm_config_db#(int)::set(this, "*", "A",10);`  

The parameter value "int" identifies the configuration type as an int property.  

## set() method  

Create a new or update an existing configuration setting for **field_name** in **inst_name** from **cntxt**. The setting is made at **cntxt**  
If the **cntxt** is **"null"** then we need to add the full name of cntxt to the inst_name for giving scope.  
If the **cntxt** is **"this"** then no need of adding the full name of cntxt to the inst_name for giving scope.  

The **cntxt** hierarchy is used to determine the setting's precedence in the database. Settings from hierarchically higher levels have higher precedence. A precedence setting starts from uvm_top, and each hierarcical level below the top is decremented by 1.  

**syntax**:  

`static function void set(uvm_component cntxt, string inst_name, string field_name, T value);`  

## get() method

Get the value from **field_name** which is in **inst_name**, using component **cntxt** as the starting search point.  
**inst_name** is an explicit instance name relative to **cntxt** and may be an empty string if the **cntxt** is the scope of that instance.  
**field_name** is the specific field in the scope that is being searched for.  

**syntax**:

`static function bit get(uvm_component cntxt, string inst_name, string field_name, inout T value);`  

## exists() method  

Before setting a new **field_name** into db it Check if the **field_name** is available in **inst_name**, using component **cntxt** as the starting search point. The function returns 1 if a config parameter exists and 0 if it doesn't exist.  

**syntax**:  

`static function bit exists(uvm_component cntxt, string inst_name, string field_name, bit spell_chk=0);`  

**code snippet**:  
```

```

**output**:  



**Github lab link**:

**Github log_file link**:



If the run-time ~+UVM_CONFIG_DB_TRACE~ command line option is specified, all configuration DB accesses (read and write) are displayed.
