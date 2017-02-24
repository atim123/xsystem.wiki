Project description-SQL2.2 Working with a relational database


https://github.com/atim123/xsystem/wiki

# Project dependencies

   
   https://mvnrepository.com/artifact/com.jhlabs - graphic filters ( to preview files)  
   
   https://commons.apache.org/proper/commons-io/index.html  

   https://commons.apache.org/proper/commons-fileupload/  
 
   https://commons.apache.org/proper/commons-jxpath/

   https://github.com/mvel/mvel/tree/master/src/main/java/org/mvel2
   
   http://www.joda.org/joda-time/  

   https://github.com/google/gson   

   org.xsystem - a set of utilities described in the same repository  
 
   runtime dependencies 

   org.postgresql - jdbc database driver postgresql  https://jdbc.postgresql.org/

   com.oracle     - jdbc database driver oracle http://www.oracle.com/technetwork/database/features/jdbc/jdbc-drivers-12c-download-1958347.html (this driver is installed manually ) 


# Project description

The project consists of two main parts.  
* 1 part class - PAGE .   
this class is implemented in the package org.xsystem.sql2.page  
With this class you can execute native SQL queries.  
* Part 2 servlet - PageServlet2.  
This servlet is implemented in the package org.xsystem.sql2.http. With it implemented rest methods for working with the database.

#  The class 'PAGE' description.  

The  class 'PAGE' allows you to run SQL queries inside java code. SQL query is described as an external resource inside some XML  

this example of a fragment of the description sql query

```
  <createtask>
        <parameter type="string" name="process"/>
        <parameter type="string" name="token"/>
        <parameter type="string" name="name"/>
        <parameter type="string" name="formkey"/>
        <parameter type="string" name="id" value="PAGE.guid()"/>
        <sql>
            insert into bpmn2.v_task(process,token,name,formkey,id)
            values  (?,?,?,?,?)  
            returning  id as id
        </sql>
            
    </createtask>
  ```

* The  tag '\<createtsk\>' allows to define  SQL query 
* The parameter tag defines parameters of the request 
* The sql tag specifies the SQL query   

Below is an example fragment of usage     

```
   ....
   import org.xsystem.sql2.page.PAGE
   ....
     Connection con=getConnection();
     Document   xml=getDocument();

     Map<String, String> ret = (Map)PAGE.dml(con, xml,"createtask", PAGE.params(
                "process", processId,
                "token", tokenId,
                "name", name,
                "formkey", formKey
        ));
   ....
  ```  

The below is a definition of method ‘dml’ class  ‘PAGE’  

 ```
   public static Object dml(Connection connection, Document xml, String path, Map<String, Object> params) 
 ```

* The parameter 'connection'  the connection to the database    
  
* The parameter 'xml' XML document which contains a description of the request.  

* The path parameter is an expression of XPATH. This expression allows to define a query in XML document.
  In this case the  expression XPATH is 'createtask'  



 **Methods of the PAGE class**
```
public class PAGE {
  public static Map<String, Object> params(Object... args)
 
  public static Object dml(Connection connection, Document xml, String path, Map<String, Object> params)
    
  public static Map<String, Object> row(Connection connection, Document xml, String path, Map<String, Object> params)
  
  public static Object rowValue(Connection connection, Document xml, String path, Map<String, Object> params, String rowName)  

  public static Stream<Map<String, Object>> stream(Connection connection, Document xml, String path,Long skip, Integer total, Map<String, Object> params)

  public static Stream<Map<String, Object>> stream(Connection connection, Document xml, String path, Map<String, Object> params) 
     
  public static List<Map<String, Object>> list(Connection connection, Document xml, String path,Long skip, Integer total, Map<String, Object> params) 

  public static List<Map<String, Object>> list(Connection connection, Document xml, String path, Map<String, Object> params) 
    
     }

```

Description all methods have almost the same structure. All methods of the class is  static.  
The first parameter 'connection' database connection.  
The second parameter 'xml' - XML document.  
The third parameter is 'path' is an expression of XPAH. This expression define query in XML document.  
In each method have 'params'. This is parameters of  sql query

* Method 'params'

  ```
   public static Map<String, Object> params(Object... args)
  ```
  This helper method, it allows you to create parameters for the sql query as java Map  
  
  Example
  ```
     String processId ="someID";
     String tokenId= "someTokenId";
     String name="BLABLA";     
     String formKey="/some/url/form"

     Map<String,Object> params =  PAGE.params(
                "process", processId,
                "token", tokenId,
                "name", name,
                "formkey", formKey
        ));
  ```

  As a result of execution of the method 'params' will get the following. 
  ```
    {"process":"someID",
     "token":"someTokenId",
     "name":"BLABLA",
     "formkey":"/some/url/form"
    } 
  ```  

* Method dml   
   This method is used for such queries like 'insert' 'update' or 'delete'.
    
  ```
   public static Object dml(Connection connection, Document xml, String path, Map<String, Object> params)
  ```
  * The first parameter is 'connection'  the connection to the database   
  * The second parameter is the 'xml' XML document    
  * The third parameter 'path' this is Xpath expression. This expression define sql query in the this XML document.   
  * The fourth 'parameter' this is parameters to the sql query  


 The return value is of type Object. This value depends on what the sql query return.   
 It can be     
     * The number (the number of deleted or modified or created records)  
     * Map\<String,Object\> It can be the data structure (record) 
     * List\<Map\<String,Object\>\> It can be the list data structures  (record list) 
   
  Below are examples of usage:   
  * example 1  

  There is a XML resource. This XML have description an SQL query.  
  ``` 
<?xml version="1.0" encoding="UTF-8"?>
<root>
       <updateorder>
            <parameter type="string" name="status"/>
            <parameter type="string" name="orderer"/>
            <sql>
                update someosticorders set
                status=?
                where orderer=?
            </sql>    
        </updateorder>
</root>
  ```
This fragment of java code illustrates the invocation of this query  

```
     Connection con=getConnection();
     Document   xml=getDocument();

     PAGE.dml(con, xml,"updateorder", PAGE.params("status","someStatus","orderer","4567"));
```

In this case the sql query returns nothing except the number of rows affected.  

  * example 2
  
    ```
<?xml version="1.0" encoding="UTF-8"?>
<root>
       <updateorder>
            <parameter type="string" name="status"/>
            <parameter type="string" name="orderer"/>
            <sql>
                update someosticorders set
                status=?
                where orderer=?
                returning  orderer as orderid
            </sql>    
        </updateorder>
</root>
  ```
A fragment of java code illustrating the invocation of this query


```
     Connection con=getConnection();
     Document   xml=getDocument();

     Map<String, String> ret =PAGE.dml(con, xml,"updateorder", PAGE.params("orderer","4567","status","someStatus"));
```
 In this case sql query returns next data structure

```
   {
     "orderid":"4567"
   }

``` 
  It should be noted PAGE.params("orderer","4567","status","someStatus") the order of query parameters is arbitrary  


* Method row  
  This method is used to fetch a single record from the database. 
  Has the following signature 
```
public static Map<String, Object> row(Connection connection, Document xml, String path, Map<String, Object> params)
```
  * The first parameter is connection - the connection to the database
  * The second parameter is the xml XML document  
  * The third path - expression XPATH. This expression identifies query in XML document.  
  * The fourth parameter params - parameters to the sql query

The return value is of type Map\<String, Object\> or null if the entry is not found  

Below is an example of usage:  

  There is a XML resource it identifies the following sql query.
  ```
<?xml version="1.0" encoding="UTF-8"?>
<root>
       <getorder>
            <parameter type="string" name="orderer"/>
            <sql>
                select 
                     status,
                     orderer
                where orderer=? 
            </sql>    
        </getorder>
</root>
  ```
A fragment of java code illustrating the usage of this query 

```
     Connection con=getConnection();
     Document   xml=getDocument();

     Map<String, String> ret=PAGE.row(con, xml,"updateorder", PAGE.params("orderer","4567"));
```
    In this case the sql query will return the next data structure

```
   {
     "status":"someStatus",
     "orderid":"4567"
   }

``` 

* Method rowValue  
This method is used to fetch the value of a field from a selected record from the database.   
Has the following signature   

```
public static Object rowValue(
     Connection connection, 
     Document xml, 
     String path, 
     Map<String, Object> params,
     String rowName
)
```

* The first parameter is connection - the connection to the database 
* The second parameter is the xml XML document 
* The third parameter is a path expression XPATH. This expression identifies query in XML document. 
* The fourth parameter params - parameters to the sql query
* The fifth parameter rowName - the name of the return fields from the selected record.
  
The return value is of type Object and represents the value of the  field 

Below is an example of usage:

 The XML resource   identifies the  sql request..
  ```
<?xml version="1.0" encoding="UTF-8"?>
<root>
     <order>
       <getstatus>
            <parameter type="string" name="orderer"/>
            <sql>
                select 
                     status
                where orderer=? 
            </sql>
         </getstatus>
       </order>    
 </root>
  ```
A fragment of java code illustrating the invocation of this query using  rowValue

```
     Connection con=getConnection();
     Document   xml=getDocument();

     String status=(String)PAGE.rowValue(con, xml,"updateorder", PAGE.params("order/getstatus","4567"),"status");
```
   In this case the sql query will return the value of the field "status"    
    
* The stream   
  This method is used to fetch multiple records from the database. 
  Has the following signature 

 ```
public static Stream<Map<String, Object>> stream(
                      Connection connection, 
                      Document xml, 
                      String path,
                      Long skip, 
                      Integer total, 
                      Map<String, Object> params
                 )
  ```
  
  * The first parameter is connection - the connection to the database 
  * The second parameter is the xml XML document 
  * The third parameter is a path expression ХPATH. This expression identificeret query in XML document. 
  * The fourth parameter to skip - how many records should be skipped 
    If the parameter value is null sampling starts with 1 records
  * The fifth parameter total - the maximum number of records to return 
    If the parameter is null select all records 
  * The sixth parameter params - parameters to the sql query

 The return value is of type Stream\<Map\<String, Object\>\> is a set of records
 
 Other methods are derived by the method described above
```
public static Stream<Map<String, Object>> stream(
              Connection connection, 
              Document xml, 
              String path, 
              Map<String, Object> params
             ) 
     
  public static List<Map<String, Object>> list(
            Connection connection, 
            Document xml, 
            String path,
            Long skip, 
            Integer total, 
            Map<String, Object> params
          ) 

  public static List<Map<String, Object>> list(
          Connection connection, 
          Document xml, 
          String path, 
          Map<String, Object> params
       ) 

```

* The Stream

```
public static Stream<Map<String, Object>> stream(
              Connection connection, 
              Document xml, 
              String path, 
              Map<String, Object> params
             ) 
```
* The first parameter is connection - the connection to the database 
* The second parameter is the xml XML document 
* The third parameter is a path expression ХPATH. This expression identificeret query in XML document. 
* The fourth parameter params - parameters to the sql query  
  
  The return value is of type Stream\<Map\<String, Object\>\> is a set of records 

* The List   
  
 ```
public static List<Map<String, Object>> stream(
                      Connection connection, 
                      Document xml, 
                      String path,
                      Long skip, 
                      Integer total, 
                      Map<String, Object> params
                 )
  ```
  * The first parameter is connection - the connection to the database   
  * The second parameter is the xml XML document   
  * The third parameter is a path expression HRAT. This expression identify query in XML document.  
  * The fourth parameter to skip - how many records should be skipped  
    If the parameter value is null sampling starts with 1 records 
  * The fifth parameter total - the maximum number of records to return  
    If the parameter is null select all records  
  * The sixth parameter params - parameters to the sql query

   The return value is of type Stream\<Map\<String, Object\>\> is a set of records 

* The List   
  
 ```
public static List<Map<String, Object>> List(
                      Connection connection, 
                      Document xml, 
                      String path,
                      Map<String, Object> params
                 )
  ```

* The first parameter is connection - the connection to the database   
  * The second parameter is the xml XML document   
  * The third parameter is a path expression HRAT. This expression identify query in XML document.  
  * The fourth parameter params - parameters to the sql query

   The return value is of type Stream\<Map\<String, Object\>\> is a set of records 



The following is an example of using this group of methods:  
 
  There is some XML resource . It has following sql

  ```
<?xml version="1.0" encoding="UTF-8"?>
<root>
    <order>
       <getall>
             <sql>
                select 
                  status
                  orderer
                from someosticorders
            </sql>    
        </getall>
     </order>
</root>
  ```
A fragment of java code illustrating the invocation of this query

```
     Connection con=getConnection();
     Document   xml=getDocument();
     List<Map <String, Object>> ret=  PAGE.list(con, xml,"order/getall", PAGE.params());
```

  In this case the sql query will return the following data structure

```
  [
    {
     "status":"someStatus",
     "orderid":"4567"
   },
   { 
      "status":"someStatus3",
     "orderid":"4568"
   }
   .....
  ]

``` 

**Interface PageHelper**
  
All methods of the PAGE class,  as first parameter use database connection 
and XML document as the second. Very often the group of queries uses the same database connection
and the same XML resource, which described sql queries. PageHelper interface allows you to group those queries
inside some block of code.
    
  
  The following is a description of this interface.

```
package org.xsystem.sql2.page;

import java.sql.Connection;
import java.util.List;
import java.util.Map;
import java.util.stream.Stream;
import org.w3c.dom.Document;

public interface PageHelper {
    public Connection getConnection();
    public Document   getDocument();
    
    public default Object dml(String path, Map<String, Object> params) {
        Connection con=getConnection();
        Document   xml=getDocument();
        Object ret= PAGE.dml(con, xml,path,params);
        return ret;
    }
    
    public default Map<String, Object> row(String path, Map<String, Object> params) {
        Connection con=getConnection();
        Document   xml=getDocument();
        Map<String, Object> ret= PAGE.row(con, xml,path,params);
        return ret;
    }
    
   public default Object rowValue(String path, Map<String, Object> params,String rowName) {
        Connection con=getConnection();
        Document   xml=getDocument();
        Object  ret= PAGE.rowValue(con, xml,path,params,rowName);
        return ret;
    }
  
   public default Stream<Map<String, Object>> stream(String path, Map<String, Object> params){
       Connection con=getConnection();
        Document   xml=getDocument();
        Stream<Map<String, Object>> ret= PAGE.stream(con, xml,path,params);
        return ret;
   }
           
   public default List<Map<String, Object>> list(String path, Map<String, Object> params){
       Connection con=getConnection();
        Document   xml=getDocument();
        List<Map<String, Object>> ret= PAGE.list(con, xml,path,params);
        return ret;
   }
}


```

An example of using this interface

A fragment of java code

```
public class UserTaskExecution extends Execution implements PageHelper {
  .....
    public String createUserTask(Token token) {
        String processId = token.getProcess();
        String tokenId = token.getId();

        Reference<FlowNode> ref = owner.getFlowNode(token);

        UserTask node = (UserTask) ref.resolvedReference();

        String name = node.getName();

        String formKey = null;
        Rendering rendering = node.getRendering();
        if (rendering != null) {
            formKey = rendering.getFormKey();
        }
        Map<String, String> ret = (Map) dml("createtask", PAGE.params(
                "process", processId,
                "token", tokenId,
                "name", name,
                "formkey", formKey
        ));

        String taskId = ret.get("id");

        return taskId;
    }
  ...
   //--------------------------------------------------------------------------
    @Override
    public Connection getConnection() {
        return JDBCTransationManager2.getConnection();
    }

    @Override
    public Document getDocument() {
        ClassLoader classLoader = this.getClass().getClassLoader();
        return XMLUtil.getDocumentFromResourcesE(MachineConfig.taskxml, classLoader);
    }
``` 

A description of the XML resource containing the queries used in this class

```

 <?xml version="1.0" encoding="UTF-8"?>

<root>
    
    <createtask>
        <parameter type="string" name="process"/>
        <parameter type="string" name="token"/>
        <parameter type="string" name="name"/>
        <parameter type="string" name="formkey"/>
        <parameter type="string" name="id" value="PAGE.guid()"/>
        <sql>
            insert into bpmn2.v_task(process,token,name,formkey,id)
            values  (?,?,?,?,?)  
            returning  id as id
        </sql>
            
    </createtask>

    <gettaskbytoken>
        <parameter type="string" name="token"/>
        <sql>
            select id,
            process,
            token,
            name,
            formkey
            from bpmn2.v_task
            where token=?
        </sql>
    </gettaskbytoken>        
      
    <complitetask>
        <parameter type="string" name="id"/>
        <sql>
            update bpmn2.v_task set
            token=null,
            finished=now()
            where id=?
        </sql>     
    </complitetask>            
                                    
    <creategroup>
        <parameter type="string" name="name"/>
        <parameter type="string" name="id"/>
        <sql>
            insert into bpmn2.v_task_group(name,id)
            values  (?,?)  
        </sql>
    </creategroup>
    <createuser>
        <parameter type="string" name="name"/>
        <parameter type="string" name="id"/>
        <sql>
            insert into bpmn2.v_task_user(name,id)
            values  (?,?)  
        </sql>
    </createuser>
    
</root>


```

**Class SQL**

In some cases there is a need to describe the texts of the sql queries directly 
in the java code. For this purpose there is a class org.xsystem.sql2.page.SQL


Below is its description

 ```
public class SQL {
          
     public static Object[] arglist(Object... args)

     public static Object exec(Connection connection, String sql)
    
     public static Object exec(Connection connection, String sql, Object[] params)
     
     public static List list(Connection connection, String sql, Object[] params)
     
     public static List list(Connection connection, String sql)

     public static Map row(Connection connection, String sql)
     
    public static Object exec(Connection connection, String sql, Object[] params,boolean singleRow)
 
}

 ```
Example usage

 ```
   public void onCreateConnection(Connection connection) {
        Subject subject = SecurityUtils.getSubject();
        Session session = subject.getSession();
        Object principal = subject.getPrincipal();
        Object id = session.getAttribute("id");
        if (id == null) {
            SQL.exec(connection, "{call set_config('user.current',?, false)}", SQL.arglist(principal));
        }
    

 ```

In the above example, the code fragment    
```
SQL.exec(connection, "{call set_config('user.current',?, false)}", SQL.arglist(principal));
```
shows the description of an sql query directly in the java code  





 

    






  

