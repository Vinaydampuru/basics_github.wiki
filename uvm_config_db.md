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
`include "uvm_macros.svh"
import uvm_pkg::*;

class driver extends uvm_driver;
   `uvm_component_utils(driver)

   int base_start_value;
   string name;

   function new(string name = "driver",uvm_component parent = null);
      super.new(name,parent);
   endfunction:new

   function void build_phase(uvm_phase phase);
      super.build_phase(phase);
      //----------------------------CHECKING IN DB---------------------------------
      if(uvm_config_db#(int)::exists(this,"","sample"))
      begin:BEGIN_IF_EXIST_1
         //----------------------------GETTING FROM DB--------------------------------
         if(uvm_config_db#(int)::get(this,"","sample",base_start_value))
         begin:BEGIN_IF_GET_1
            `uvm_info(get_type_name,"getting value from sample",UVM_LOW)
            `uvm_info(get_type_name,$sformatf("base_start_value = %0d",base_start_value),UVM_LOW)
         end:BEGIN_IF_GET_1
         else
         begin:BEGIN_ELSE_GET_1
            `uvm_error(get_type_name,"The base start value was not getting from sample")
         end:BEGIN_ELSE_GET_1
         //----------------------------GETTING FROM DB--------------------------------
      end:BEGIN_IF_EXIST_1
      else
      begin:BEGIN_ELSE_EXIST_1
         //----------------------------GETTING FROM DB--------------------------------
         if(uvm_config_db#(int)::get(this,"","base_value",base_start_value))
         begin:BEGIN_IF_GET_2
            `uvm_info(get_type_name,"getting value from base value",UVM_LOW)
            `uvm_info(get_type_name,$sformatf("base_start_value = %0d",base_start_value),UVM_LOW)
         end:BEGIN_IF_GET_2
         else
         begin:BEGIN_ELSE_GET_2
            `uvm_error(get_type_name,"The base start value was not getting from base value")
         end:BEGIN_ELSE_GET_2
         //----------------------------GETTING FROM DB--------------------------------
      end:BEGIN_ELSE_EXIST_1
      //----------------------------CHECKING IN DB---------------------------------
      
      //----------------------------GETTING FROM DB--------------------------------
      uvm_config_db#(string)::get(this,"","my_name",name);
      `uvm_info(get_type_name,$sformatf("[dri] name = %0s",name),UVM_LOW)
      //----------------------------GETTING FROM DB--------------------------------
   endfunction:build_phase
endclass:driver

class environment extends uvm_env;

   `uvm_component_utils(environment)
  
   driver dri;
   string avengers,name;

   function new(string name = "environment",uvm_component parent = null);
      super.new(name,parent);
   endfunction:new

   function void build_phase(uvm_phase phase);
      super.build_phase(phase);
      dri = driver::type_id::create("dri",this);
      //----------------------------CHECKING IN DB---------------------------------
      if(uvm_config_db#(int)::exists(null,"uvm_test_top","base_value"))
      begin:BEGIN_IF
         //----------------------------SETTING TO DB----------------------------------
         uvm_config_db#(int)::set(this,"dri","sample",30);
         `uvm_info(get_type_name,"sample value set successfully",UVM_LOW)
         //----------------------------SETTING TO DB----------------------------------
      end:BEGIN_IF
      else
      begin:BEGIN_ELSE
         //----------------------------SETTING TO DB----------------------------------
         uvm_config_db#(int)::set(this,"dri","base_value",20);
         `uvm_info(get_type_name,"base value set successfully",UVM_LOW)
         //----------------------------SETTING TO DB----------------------------------
      end:BEGIN_ELSE
      //----------------------------CHECKING IN DB---------------------------------

      //----------------------------SETTING TO DB----------------------------------
      uvm_config_db#(string)::set(this,"dri","my_name","kumar");
      `uvm_info(get_type_name,"my name set successfully",UVM_LOW)
      //----------------------------SETTING TO DB----------------------------------
 
      //----------------------------GETTING FROM DB--------------------------------
      if(uvm_config_db#(string)::get(this,"","captain",avengers))
         `uvm_info(get_type_name,$sformatf("avengers = %0s",avengers),UVM_LOW)
      else
         `uvm_error(get_type_name,"The captain we are not getting into test")
      //----------------------------GETTING FROM DB--------------------------------
   endfunction:build_phase
endclass:environment

class test extends uvm_test;

   `uvm_component_utils(test)

   environment env;
   int a;

   function new(string name = "test",uvm_component parent = null);
      super.new(name,parent);
   endfunction:new

   function void build_phase(uvm_phase phase);
      super.build_phase(phase);
      env = environment::type_id::create("env",this);
      
      //----------------------------SETTING TO DB----------------------------------
      uvm_config_db#(string)::set(this,"env","captain","America");
      uvm_config_db#(string)::set(this,"*","my_name","vinay");
      //----------------------------SETTING TO DB----------------------------------
    
      //----------------------------GETTING FROM DB--------------------------------
      if(uvm_config_db#(int)::get(this,"","base_value",a))
         `uvm_info(get_type_name,$sformatf("a = %0d",a),UVM_LOW)
      else
         `uvm_error(get_type_name,"The base value we are not getting from test")
      //----------------------------GETTING FROM DB--------------------------------
   endfunction:build_phase
endclass:test

module top;
   initial begin:BEGIN_I
      //----------------------------SETTING TO DB----------------------------------
      uvm_config_db#(int)::set(null,"uvm_test_top","base_value",10);
      //----------------------------SETTING TO DB----------------------------------
      run_test("test");
   end:BEGIN_I
endmodule:top
```

**output**:  

![config_db](https://user-images.githubusercontent.com/110411714/200487917-63058d5b-2ed9-421a-aa3a-2ea3259ba7db.png)

                    Fig-6: output for set(), get() and exists() method.

**Github lab link**: https://github.com/muneeb-mbytes/UVM_Course/blob/b7_Team_BJT/uvm_config_db/uvm_config_db_set.sv  

**Github log_file link**: https://github.com/muneeb-mbytes/UVM_Course/blob/b7_Team_BJT/uvm_config_db/uvm_config_db_set.log  

If the run-time ~+UVM_CONFIG_DB_TRACE~ command line option is specified, all configuration DB accesses (read and write) are displayed.
