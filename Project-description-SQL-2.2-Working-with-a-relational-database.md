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


**The description of the structure of XML for SQL queries** 

As shown above, the sql queries are issued in XML documents. 
There is not any special design requirements of these documents. There are requirements for the fragments of these documents, 
which directly describes the sql queries. As shown above a fragment of the XML document in which 
described request is specified using XPATH expressions

Example 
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
 A fragment of java code
```
 PAGE.list(con, xml,"order/getall", PAGE.params());
```
 The expression of ХPATH in this case, order/getall specifies the location of the description of an sql query inside XML document  


 The following is an example XML document containing sql queries. 
This example is fairly complicated and is given only to
that would demonstrate all the elements from which to build the queries  

  
```
  <?xml version="1.0" encoding="UTF-8"?>

<root>
    <definitions>
        <define    type="string" name="obs4mastertable" if="PAGE.in('obs4type','bloodgeneral')"> 
            "rfhir.v_obs_bloodgeneral"
        </define>
        <define    type="string" name="obs4detailtable" if="PAGE.in('obs4type','bloodgeneral')"> 
            "rfhir.v_obs_bloodgeneralrelated"

...............
    </definitions>
.....
     <obs4>
        <masterlist>
            <parameter type="string" name='id' if="!PAGE.exist('patientid')" value="SQL.rowValue('select rfhir.curentuserid() as patientid','patientid')" />
            <parameter type="string" name='id' if="PAGE.exist('patientid')" value="patientid" />
            <!--skip>0</skip>
            <total>4</total-->
            <sql>
                SELECT id,
                status,
                comments,
                appliesdatetime
                FROM @{obs4mastertable}
                where patientid=?
                order by appliesdatetime desc
            </sql>
        </masterlist>
    ......
   <obs4>
.....
</root>
```

Description of sql query consists of several elements (xml tags). The following is a description of these tags and their attributes  

* Tag \<sql\>  

  Inside the tag sql describes an sql query to the database. The tag sql is required.
  
  Example  

```
   <getusers>
        <sql>
         <![CDATA[
              
                SELECT 
                   id,
                   firstname,
                   surname,
                   patname,
                   email
                FROM some_users
          ]]>
         </sql>
     </getusers>

```  

* Tag \<parameter\>  
  
  Group of tags parameter to describe positional parameters of an sql query. Each tag describes a single positional parameter. 
The tags parameter must be as long as the parameters contains the sql query. 
Since the tag describes the positional parameter order of the parameter tags are important and must match the order 
the following positional parameters in the query. 
  
  
  Example
```
  <updateusers>
         <parameter type="string" name='id'/>
          <parameter type="string" name='firstname'/>
          <parameter type="string" name='id'/> 
            <sql>
         <![CDATA[
                 update some_users set
                   id=?,
                   firstname=?
                 where id=?
            </sql>
          ]]>
    </updateusers>
```
 A fragment of java code illustrating the invocation of this query  

```
     PAGE.dml(con, xml,"updateorder", PAGE.params(
                     "id","4567",
                     "firstname","ВАСЯ"
     ));
```
 In the above java code the parameter id is set once. And in an xml resource describes the resource 
the parameter tag with the name attribute equal to 'id' is found twice because the query has three positional parameters 
 
Tag \<parameter\> has the following attributes: type, name , if, value. The following is a description of these attributes.  

  
   * Attribute name 

      The name attribute is to associate context parameters with positional parameters in sql query

      The above example illustrated that.
      
     ```
     PAGE.dml(con, xml,"updateorder", PAGE.params(
                     "id","4567",
                     "firstname","ВАСЯ"
     ));
       ```
     

In the context of the query parameters was transferred id with a value of "4567" and firstname with the value "ВАСЯ"  
At the time of execution of an sql query positional parameters were initialized as follows    
      ```
      <updateusers>
         <parameter type="string" name='id'/>
          <parameter type="string" name='firstname'/>
          <parameter type="string" name='id'/> 
            <sql>
         <![CDATA[
                 update some_users set
                   id=?, <---------------------- "4567"
                   firstname=? <---------------- "ВАСЯ"
                 where id=? <------------------- "4567" 
            </sql>
          ]]>
    </updateusers>
    ```   

    The first positional parameter got a value of "4567" second value "ВАСЯ"   
    and the third "4567"
    
   * Attribute type  

     The type attribute specifies the type of the positional parameter
     

| The value of the attribute    | java type            |  jdbc type             |
| -------------------- |:--------------------:|  --------------------: |
| STRING          | String.class       | VARCHAR          |
| BIT             | Boolean.class           | BIT               |
| TINYINT        | Byte.class           | TINYINT                        |
| SMALLINT        | Short.class             | TINYINT                        | 
| INTEGER        | Integer.class            | INTEGER                   | 
| FLOAT        | Double.class            | FLOAT                   | 
| REAL        | Float.class           | REAL                | 
| DOUBLE       | Double.class            | DOUBLE                |         
| NUMERIC       | java.math.BigDecimal.class | NUMERIC                |             
| DECIMAL       | java.math.BigDecimal.class     | DECIMAL                |             
| CHAR       | String.class      | CHAR                | 
| VARCHAR       | String.class             | VARCHAR                |             
| LONGVARCHAR       | String.class            | LONGVARCHAR               | 
| DATE       | java.sql.Date.class        | DATE               |          
| TIME       | java.sql.Time.class          | TIME              |  
| TIMESTAMP      |java.sql.Timestamp.class  | TIMESTAMP             |           
| BINARY      | byte[].class          | BINARY             |
| VARBINARY      | byte[].class    | VARBINARY             |
| LONGVARBINARY      | byte[].class             | LONGVARBINARY            | 
| OTHER      | Object.class           | OTHER           |            
| JSON      | Object.class             |          |          
| STRUCT     | java.sql.Struct.class      | STRUCT      | 
| ARRAY     | java.sql.Array.class     | ARRAY     | 
| BLOB     | java.sql.Blob.class   | BLOB    |
| CLOB    | java.sql.Clob.class         | CLOB    |
| REF    | java.sql.Ref.class      | REF    |
| BOOLEAN   | Boolean.class    | BOOLEAN    |
| ROWID   | java.sql.RowId.class    | ROWID    |            
| NCHAR   | String.class            | NCHAR    |
| NVARCHAR   | String.class           | NVARCHAR    |            
| LONGNVARCHAR   | String.class            | LONGNVARCHAR    |
| NCLOB   | java.sql.NClob.class     | NCLOB    |
| SQLXML   | java.sql.SQLXML.class       | SQLXML    |


The PAGE class supports a mechanism for converting objects of different types.  

Example
```
<get>
            <parameter type="string" name='id' />
             <sql>
                SELECT 
                id,
                firstname,
                surname,
              FROM someuser
              where id=?
            </sql>
  </get>
```

Piece of java code

   ```
     Connection con=getConnection();
     Document   xml=getDocument();
     
     Integer id=4567;
     Map<String, String> ret=PAGE.row(con, xml,"get", PAGE.params("id",id));
```

As the value of the id parameter is passed the integer 4567. In the process of processing this number 
be converted to a string. This happens because the request parameter id described as string

```
  <parameter type="string" name='id' />

```

The mechanism of conversion described in the class org.xsystem.sql2.convertor.DefaultConvertor


| Базовый тип aтрибута | Допустимые тип параметра        |
| -------------------- |:-------------------------------:|
| String.class         | String.class                    |
|                      | Enum<?>                         | 
|                      | Double.class                    |
|                      | Float.class                     | 
|                      | Integer.class                   |
|                      | java.util.Date.class            |
|                      | java.sql.Time.class             |
|                      |                                 |
| Long.class           | Long.class                      |
|                      | Number.class                    |
|                      | String.class                    |
|                      | Character.class                 |
|                      |                                 |
| Double.class         | Double.class                    |
|                      | Number.class                    |
|                      | String.class                    |
|                      | Character.class                 |
|                      |                                 |
| Boolean.class        | Boolean.class                   |
|                      | String.class                    |            
|                      |                                 |
| Integer.class        | Number.class                    |  
|                      | String.class                    |
|                      | Character.class                 |      
|                      |                                 |
| Short.class          | Short.class                     |
|                      | Number.class                    |
|                      | String.class                    |
|                      | Character.class                 |
|                      |                                 |
| Byte.class           | Byte.class                      |
|                      | Number.class                    |
|                      | String.class                    |
|                      | Character.class                 |
|                      |                                 |
| Character.class      | Character.class                 |
|                      | Number.class                    |
|                      | String.class                    |
|                      |                                 |
| java.sql.Date.class  | java.sql.Date.class             |
|                      | Long.class                      |
|                      | java.util.Date.class            |
|                      | String.class                    |
|                      |                                 |
| java.sql.Timestamp.class   | java.sql.Timestamp.class  |
|                      | java.util.Date                  |     
|                      | String.class                    |     
|                      |                                 |     
| java.sql.Time.class  | java.sql.Time.class             |
|                      | java.util.Date.class            |    
|                      | String.class                    |     
|                      |                                 |     
| java.util.Date.class | java.util.Date.class            |                 
|                      | String.class                    |     
|                      |                                 |



* Attribute  value

  The value attribute allows you to calculate the value of a positional parameter using an expression.
  As the language for this expression is used MVL https://github.com/imona/tutorial/wiki/MVEL-Guide 

  Example 
```
  <createuser>
          <parameter type="string" name='firstname'/>
          <parameter type="string" name="id" value="PAGE.guid()"/> 
            <sql>
         <![CDATA[
                insert into some_users(
                         firstname,
                         id
                ) values (
                         ?,
                         ?
                )
                returning  id as id     
            ]]>
         </sql>
    </createuser>
   ```

   Piece of java code

   ```
     Connection con=getConnection();
     Document   xml=getDocument();

     Map<String, String> ret=PAGE.row(con, xml,"createuser", PAGE.params("firstname","bacz"));
  ```
 The above example illustrate the use of the value attribute.
 
 SQL query requires two positional parameters, and is only one PAGE.params("firstname","bacz")
The second parameter id is computed within the definition of sql query using MVEL expressions defined inside 
the value attribute  
  
 ```
   <parameter type="string" name="id" value="PAGE.guid()"/>
 ``` 

* Attribute if 
  
  This attribute is used for conditional initialization of the positional parameter. 
Positional parameter will be initialized if the value of MVEL expressions are true then the value of the parameter 
it will be initialized.This attribute is used for conditional initialization of the positional parameter. 
Positional parameter will be initialized if the value of MVEL expressions are true then the value of the parameter 
it will be initialized.
 
  Example
 
  ```

    <get>
            <parameter type="string" 
             name='id' 
             if="!PAGE.exist('patientid')" 
             value="'14567'" />
            <parameter type="string" 
             name='id' 
             if="PAGE.exist('patientid')" 
             value="patientid" />
            <sql>
                SELECT 
                id,
                firstname,
                 email,
                phone      
                FROM someuser
                where id=?
            </sql>
        </get>

  ```
  The first fragment java code
  
  ```
    Connection con=getConnection();
     Document   xml=getDocument();

     List ret=PAGE.list(con, xml,"createuser", PAGE.params());

  ```
  The parameter 'patientid' is not specified . The id parameter will be initialized with a value of '14567'


  The second fragment java code
  
  ```
    Connection con=getConnection();
     Document   xml=getDocument();

     List ret=PAGE.list(con, xml,"createuser", PAGE.params("patientid","UUUUUU"));

  ```
  The parameter 'patientid' set . The id parameter will be initialized with a value of 'UUUUUU'


  The following is a list of additional functions that can be used in MVEL expressions.

  The following functions are implemented in the classes 
org.xsystem.sql2.page.functions.PageFunctions and org.xsystem.sql2.page.functions.SqlFunctions   
 
  Functions org.xsystem.sql2.page.functions.PageFunctions
  This group functions to MVEL expressions has the prefix PAGE

  The following is a brief description of the class PageFunctions

  ```
   public class PageFunctions {
    
    public List list(Object... values)
    
    public Set set(Object... values)

    public Map structure(Object... args)
    
    public Boolean in(String path, Object... values)

    public Object path(String path)

    public Boolean exist(String path)

    public String guid()

    public boolean isGuid(Object obj)
    
    public boolean isBytes(Object o)

    public boolean isMap(Object o)

    public boolean isList(Object o)

    public boolean isString(Object o)

    public boolean isNumber(Object o)

    public boolean isLong(Object o)

    public boolean isInt(Object o)

    public boolean isDouble(Object o) 
    

    public String nowISODateAsString()
}

  ```

Function List   
has the following signature List List(Object... values)  
 
 Example  
 Fragment MVEL expressions
 ```
   PAGE.list("AAAA","BBBB","CCC")
 ``` 
 The result of the execution
 ```
   ["AAAA","BBBB","CCC"]

 ``` 
  Function set 
  Has the following signature Set set(Object... values)
 
  This function as a result returns a set constructed from the passed parameters. 

  
  Example  
 Fragment MVEL expressions  
 ```
   PAGE.set("AAAA","BBBB","CCC")
 ```

Function structure 
 Has the following signature Map  structure(Object... values)
 Constructs a Map from the passed parameters  

 Example  
 Fragment MVEL expressions  

 ```
   PAGE.structure("name","ВАСЯ","age",15)
 ```
The result of the execution
 ```
   {"name":"ВАСЯ","age":15}

 ``` 

Function  path   
Has the following signature Object path(String path)  
This framework uses a org.apache.commons.jxpath https://commons.apache.org/proper/commons-jxpath/
This Framework org.apache.commons.jxpath allows to use the expression of ХPATH to access the elements
tree-structured data

   Example  
   Data structure
 ``` 
  {"person":{"name":"ВАСЯ","age":15}}

```
   Fragment MVEL expressions
 ```
   PAGE.path("person/name")
 ```
   In the result of execution is returned "ВАСЯ".


Function in   
Has the following signature Boolean in(String path, Object... values)  
This function returns true if the value of the element specified by the expression  
PATH (first parameter) matches at least one value from a list of other parameters  

 Example


  Data structure  
 ``` 
  {"person":{"name":"ВАСЯ","age":15}}

```
   Fragment MVEL expressions
 ```
   PAGE.in("person/name","ЖЕНЯ","ВАСЯ")
 ```
   In the result of execution is returned true.
  
   Fragment MVEL expressions
 ```
   PAGE.in("person/name","ЖЕНЯ","ДИМА","ИГНАТ")
 ```
  
   In the result of execution is returned false


   Function exist  
Has the following signature Boolean exist(String path)
This function returns true if there is element matching the PATH expression  



    Data structure   
 ``` 
  {"person":{"name":"ВАСЯ","age":15}}

```
   Fragment MVEL expressions

 ```
   PAGE.exist("person/firsname")
 ```
  
  The result of the execution will return false (there are no elements matching the PATH expression)   


Function guid  
Has the following signature  String guid() 
This function returns a unique 128-bit identifier.

Exanple

   Fragment MVEL expressions


 ```
   PAGE.guid()
 ```  
  As a result of execution the value will be returned a unique identifier. 
For example - '6F9619FF-8B86-D011-B42D-00CF4FC964FF'  


Function  isGuid
Has the following signature  Boolean isGuid(Object obj)

This function determines whether it is possible to consider the passed parameter as a unique 128-bit identifier  


 Check type functions. 
These functions have the following signatures
 
     boolean isBytes(Object o)   
     boolean isMap(Object o)  
     boolean isList(Object o)
     boolean isString(Object o)
     boolean isNumber(Object o)
     boolean isLong(Object o)
     boolean isInt(Object o)
     boolean isDouble(Object o) 
   
The purpose of these functions is to check the transferred parameter for the type 


Функц nowISODateAsString
Has the following signature   String nowISODateAsString()
This function returns the current date as a string in ISO-8601 format 




The following is a brief description of the class SqlFunctions

 ```
   public class SqlFunctions {

    public  Object[] arglist(Object... args)
        
    public Object exec(String sql, Object... values)
    
    
    public Object row(String sql) {
    
    public Object row(String sql, Object[] values)
    
    public Object rowValue(String sql,String fld) 
    
    public Object rowValue(String sql,String fld, Object[] values)
}
  
 
 ```
This group functions to MVEL expressions have a prefix of SQL .

In some cases there is a need to assign a value to a positional parameter with the help of simple   
sql query. This can be done by using the above group of functions.  

  Example
 
  ```

    <get>
            <parameter type="string" 
             name='id' 
             if="!PAGE.exist('patientid')" 
             value="SQL.rowValue('select curentuserid() as patientid','patientid')" />
            <parameter type="string" 
             name='id' 
             if="PAGE.exist('patientid')" 
             value="patientid" />
            <sql>
                SELECT 
                id,
                firstname,
                 email,
                phone      
                FROM someuser
                where id=?
            </sql>
        </get>

  ```
  The first fragment java code
  
  ```
    Connection con=getConnection();
     Document   xml=getDocument();

     List ret=PAGE.list(con, xml,"createuser", PAGE.params());

  ```

The parameter 'patientid' is not specified . The id parameter will be initialized with the value returned 
sql - select query curentuserid() as patientid



 The second fragment java code
  
  ```
    Connection con=getConnection();
     Document   xml=getDocument();

     List ret=PAGE.list(con, xml,"createuser", PAGE.params("patientid","6F9619FF-8B86-D011-B42D-00CF4FC964FF"));

  ```
  The parameter 'patientid' set .  
It will be initialized with a value of '6F9619FF-8B86-D011-B42D-00CF4FC964FF'  



* Tag \<define\>  
Group tags are designed to define the use of macros.  

Example  

```
<getdetails>
            <define    type="string" name="sql" if="id==null"> 
                " SELECT code, good, bad
                FROM rfhir.v_gl_being_activity_mood
                where clz='1'"
            </define>
            <define    type="string" name="sql" if="id!=null" > 
                "select code,
                quantity
                from rfhir.v_obs_being_activity_mood_related
                where id=?"
            </define>
            
            <parameter type="string" name="id" if="id!=null"/>
            
            <sql>
                @{sql}
            </sql>
        </getdetails>

```
  
The first Fragment java code  

```
List ret=PAGE.list(con, xml,"getdetails", PAGE.params());

```  

When processing the first query calculates all of the sections specified tag \<define\> 
In this case, the query parameters are not specified  

For this section \<define    type="string" name="sql" if="id==null"\>

Condition if="id==null" return true 

But for this section   \<define    type="string" name="sql" if="id!=null" \>


Condition if="id!=null" return false

 To evaluate the expression body specified in the first section define  

```
<define    type="string" name="sql" if="id==null"> 
                " SELECT code, good, bad
                FROM rfhir.v_gl_being_activity_mood
                where clz='1'"
  </define>
```

The result is placed in a variable named sql . The variable name is set by name attribute `` name= 'sql' ``
The variable sql contains the following sql query  

```
SELECT code, good, bad
     FROM rfhir.v_gl_being_activity_mood
 where clz='1'
```

This request has no positional parameters  
In order that the query had no parameters In the section \<parameter\> use the following technique  
```
<parameter type="string" name="id" if="id!=null"/>
```

Will be calculated the value of the attribute if specified by the expression  ``` id!=null ```  
It will return false. Positional parameter id will not participate in the execution of the request.  

In section /<sql/> defines the macro expansion.
The syntax of the macros described in the documentation of MVEL https://github.com/imona/tutorial/wiki/MVEL-Guide

```
            <sql>
                @{sql}
            </sql>
```
After the macro substitution will be allowed section \<sql\> will look like this  
 
```
            <sql>
               SELECT code, good, bad
                 FROM rfhir.v_gl_being_activity_mood
               where clz='1'
                
            </sql>
```

After all these transformations XML resource describing the query will look .  

```
<getdetails>
            
            <sql>
               SELECT code, good, bad
                FROM rfhir.v_gl_being_activity_mood
                where clz='1'
             </sql>
 </getdetails>

```
The second Fragment java code

```
List ret=PAGE.list(con, xml,"getdetails", PAGE.params("id","6F9619FF-8B86-D011-B42D-00CF4FC964FF"));

```
When processing the first query calculates all of the sections specified tag \<define\> 
In this case, the query parameter is specified PAGE.params("id","6F9619FF-8B86-D011-B42D-00CF4FC964FF").

For this section \<define    type="string" name="sql" if="id==null"\>

Condition  - if="id==null" return false 

But for this section   \<define    type="string" name="sql" if="id!=null" \>

Condition if="id!=null" return true

 To evaluate the expression defined in the second body section define

```
<define    type="string" name="sql" if="id!=null" > 
                "select code,
                quantity
                from rfhir.v_obs_being_activity_mood_related
                where id=?"
</define>

```

The result is placed in a variable named sql. The name of the variable specified by the name attribute  ``` name="sql" ```
The variable sql contains the following sql query

```
select code,
       quantity
from rfhir.v_obs_being_activity_mood_related
where id=?

```
This query has one positional parameter and must be set in the section '\<parameter\>'  .
```
<parameter type="string" name="id" if="id!=null"/>
```

Will be calculated the value of the attribute if if , the specified expression ``` id!=null ```  
It will return true.  Positional parameter id will participate in the execution of the request

In section /<sql/> defines the macro expansion.  
The syntax of the macros described in the documentation of MVEL MVEL https://github.com/imona/tutorial/wiki/MVEL-Guide

```
            <sql>
                @{sql}
            </sql>
```
After the macro substitution will be allowed section \<sql\> will look like this

 
```
            <sql>

                select code,
                      quantity
                from rfhir.v_obs_being_activity_mood_related
                where id=?
               
            </sql>
```
After all these transformations XML resource describing the query will look.

```
<getdetails>
            <parameter type="string" name="id" />
            <sql>
               select code,
                      quantity
                from rfhir.v_obs_being_activity_mood_related
                where id=?
             </sql>
 </getdetails>

```

Description of tag \<define\>  


This tag has the following attributes  

The type attribute specifies the type specified in the body tag of the expression  

The name attribute identifies the variable which will be calculated has set in the body tag expression  

The 'if' attribute  specifies a condition when the section will be calculated

  
      
   
 Define the technique can be used to group queries. For this purpose 
tag \<definition\> . Inside of this tag set the tags \<define\>.   

Example \<define\>

```

<?xml version="1.0" encoding="UTF-8"?>

<root>
    <definitions>
        <define    type="string" name="obs4mastertable" if="PAGE.in('obs4type','bloodgeneral')"> 
            "rfhir.v_obs_bloodgeneral"
        </define>
        <define    type="string" name="obs4detailtable" if="PAGE.in('obs4type','bloodgeneral')"> 
            "rfhir.v_obs_bloodgeneralrelated"
        </define>
        <define    type="string" name="obs4mastertable" if="PAGE.in('obs4type','tumormarkers')"> 
            "rfhir.v_obs_tumormarkers"
        </define>
        <define    type="string" name="obs4detailtable" if="PAGE.in('obs4type','tumormarkers')"> 
            "rfhir.v_obs_tumormarkersrelated"
        </define>
        
    </definitions>
    
    <obs4>
        
        <masterlist>
            <parameter type="string" 
               name='id'
               if="!PAGE.exist('patientid')" 
               value="SQL.rowValue('select rfhir.curentuserid() as patientid','patientid')" />
                <parameter type="string" name='id' if="PAGE.exist('patientid')" value="patientid" />
                <sql>
                SELECT id,
                status,
                comments,
                appliesdatetime
                FROM @{obs4mastertable}
                where patientid=?
                order by appliesdatetime desc
            </sql>
        </masterlist>
        
        <getmaster>
            <parameter type="string" name="id"/>
            <sql>
                select 
                id ,
                comments,
                appliesdatetime
                from @{obs4mastertable}
                where id=?
            </sql>
        </getmaster>

   ...
  ```
The above description of the group sql query equivalent to the following  

Example 
```

<?xml version="1.0" encoding="UTF-8"?>

<root>
        
    <obs4>
        
        <masterlist>
            <define    type="string" name="obs4mastertable" if="PAGE.in('obs4type','bloodgeneral')"> 
            "rfhir.v_obs_bloodgeneral"
            </define>
            <define    type="string" name="obs4detailtable" if="PAGE.in('obs4type','bloodgeneral')"> 
            "rfhir.v_obs_bloodgeneralrelated"
           </define>
           <define    type="string" name="obs4mastertable" if="PAGE.in('obs4type','tumormarkers')"> 
            "rfhir.v_obs_tumormarkers"
           </define>
           <define    type="string" name="obs4detailtable" if="PAGE.in('obs4type','tumormarkers')"> 
            "rfhir.v_obs_tumormarkersrelated"
           </define>
            <parameter type="string" 
               name='id'
               if="!PAGE.exist('patientid')" 
               value="SQL.rowValue('select rfhir.curentuserid() as patientid','patientid')" />
                <parameter type="string" name='id' if="PAGE.exist('patientid')" value="patientid" />
                <sql>
                SELECT id,
                status,
                comments,
                appliesdatetime
                FROM @{obs4mastertable}
                where patientid=?
                order by appliesdatetime desc
            </sql>
        </masterlist>
        
        <getmaster>
            <define    type="string" name="obs4mastertable" if="PAGE.in('obs4type','bloodgeneral')"> 
            "rfhir.v_obs_bloodgeneral"
            </define>
            <define    type="string" name="obs4detailtable" if="PAGE.in('obs4type','bloodgeneral')"> 
            "rfhir.v_obs_bloodgeneralrelated"
           </define>
           <define    type="string" name="obs4mastertable" if="PAGE.in('obs4type','tumormarkers')"> 
            "rfhir.v_obs_tumormarkers"
           </define>
           <define    type="string" name="obs4detailtable" if="PAGE.in('obs4type','tumormarkers')"> 
            "rfhir.v_obs_tumormarkersrelated"
           </define> 
            <parameter type="string" name="id"/>
            <sql>
                select 
                id ,
                comments,
                appliesdatetime
                from @{obs4mastertable}
                where id=?
            </sql>
        </getmaster>

   ...
  ```

In the above example, the two sql statements have the same section define. With the tag \<definitions\>
these descriptions are collected into one group and taken from the descriptions of these sql queries.  

```

<?xml version="1.0" encoding="UTF-8"?>

<root>
    <definitions>
        <define    type="string" name="obs4mastertable" if="PAGE.in('obs4type','bloodgeneral')"> 
            "rfhir.v_obs_bloodgeneral"
        </define>
        <define    type="string" name="obs4detailtable" if="PAGE.in('obs4type','bloodgeneral')"> 
            "rfhir.v_obs_bloodgeneralrelated"
        </define>
        <define    type="string" name="obs4mastertable" if="PAGE.in('obs4type','tumormarkers')"> 
            "rfhir.v_obs_tumormarkers"
        </define>
        <define    type="string" name="obs4detailtable" if="PAGE.in('obs4type','tumormarkers')"> 
            "rfhir.v_obs_tumormarkersrelated"
        </define>
        
    </definitions>

```   

   
The extension is written to work with ORACLE.   

  
Example 
```
<test24>
        <parameter type="string" name="ID" in="true"/>
        <parameter arraytype="COMPLEX_ARR2" name="EMPLOYEE"/>
        <parameter type="string" name="ID" out="true"/>
        <parameter type="ARRAY" objecttype="COMPLEX_ARR2" name="EMPLOYEE" out="true"/>
        <sql> 
        BEGIN INSERT 
            INTO COMPLEXARR2 (id,EMPLOYEE) VALUES(?, ?) RETURNING ID, EMPLOYEE INTO ?, ?; 
        END;
        </sql>    
 </test24>
```

The objecttype attribute allows you to assign custom data type for example "COMPLEX_ARR2"
In the definition of the parameters, you can specify what kind of parameter input in="true" (by default, all 
the parameters are input) or output out="true"


# Description  class PageServlet2..
  This servlet is implemented in the package org.xsystem.sql2.http.  
  With it implemented rest methods for working with the database  
 

  
  Include PageServlet2 into a web application 

  Below is a snippet of the file web.xml illustrating the prepare of this servlet
 

```

    <servlet>
        <servlet-name>PageServlet</servlet-name>
        <servlet-class>org.xsystem.sql2.http.PageServlet2</servlet-class>
         <init-param>
            <param-name>repository</param-name>
            <param-value>/SQL/main.xml</param-value>
        </init-param>
    </servlet>
    
    <servlet-mapping>
        <servlet-name>PageServlet</servlet-name>
        <url-pattern>/rest/db/*</url-pattern>
    </servlet-mapping> 


 ```  
 
The servlet org.xsystem.sql2.http.PageServlet2 has a parameter repository. The value of this parameter file in which you define all the rest methods. 


 ```
  <init-param>
            <param-name>repository</param-name>
            <param-value>/SQL/main.xml</param-value>
  </init-param>
 ```
The path to the file ,for example /SQL/main.xml relative to the root of the web application.
 

Example
```
 webapp +
        |
        +images
        |
        +js
        |
        +META-INF
        |
        +SQL--+
        |     |
        |     +--main.xml
              |
``` 

Below is an example file main.xml

```
<?xml version="1.0" encoding="UTF-8"?>
<page>
    <connectionmanager class="org.xsystem.sql2.http.impl.JNDIConnectionManager"/>
    
     <connection>
        <pg>java:/comp/env/jdbc/fhir</pg>
        <defualt>java:/comp/env/jdbc/wfh1</defualt>
      </connection>

      <location>file:///SQL/sql.xml</location>

      <action type="query" >
        <patern>^\/s1</patern>
        <path>search1</path>
    </action>
</page>
```
The following is a description of the elements of this document.

The document must have a root tag \<page\>



###  Tag \<connectionmanager\>   

Tag \<connectionmanager\> defines the implementation of the ConnectionManager interface .  

The interface is implemented in the org.xsystem.sql2.http.ConnectionManager 

The following is a description of this interface  

```
package org.xsystem.sql2.http;

import java.sql.Connection;

public interface ConnectionManager {
    public Connection create(String name);

```  

At the moment there is only one implementation of this interface JNDIConnectionManager.
This implementation is described in the class org.xsystem.sql2.http.impl.JNDIConnectionManager

The following is a description of this class.
   
```
package org.xsystem.sql2.http.impl;

import java.sql.Connection;
import java.sql.SQLException;
import javax.naming.InitialContext;
import javax.naming.NamingException;
import javax.sql.DataSource;
import org.xsystem.sql2.http.ConnectionManager;
import org.xsystem.utils.Auxilary;

public class JNDIConnectionManager implements ConnectionManager{

   @Override
    public Connection create(String dsName) {
        try {
            InitialContext cxt = new InitialContext();

            DataSource ds = (DataSource) cxt.lookup(dsName);
            Connection ret = ds.getConnection();
            return ret;
        } catch (NamingException | SQLException ex) {
            throw new RuntimeException(ex);
        }
    }
}

```  

###  Тег \<connection\>
   

Тег \<connection\> служит для задания соединений с базой данных.

Внутри этого тега можно задать несколько соединений

В приведенном ниже примере задаются две строки oпределяющие соединения с базой данных.

```
<connection>
        <pg>java:/comp/env/jdbc/fhir</pg>
        <defualt>java:/comp/env/jdbc/wfh1</defualt>
</connection>
```

Одна \<pg\>java:/comp/env/jdbc/fhir\</pg\> для PostgreSQL 
Другая \<defualt>java:/comp/env/jdbc/wfh1\</defualt\> для Oracle

Соединение внутри заданное внутри тега \</defualt\> считается соединением заданным по умолчанию.

###  Тег \<location\>

Тег \<location\> определяет где непосредственно заданы sql запросы используемые на этой странице

Пример
```
<location>file:///SQL/sql.xml</location>
```

Путь доступа задается относительно корня веб приложения
```
 webapp +
        +SQL--+
        |     |
        |     +--main.xml
              |
              +--sql.xml

``` 

Синтаксис описания sql запросов был описан в предыдущем разделе - Описание класса PAGE.


###  Тег \<action\>

Группа тегов \<action\> служит непосредственно для описания rest методов доступа к базе данных. 

Пример 

```
      <action type="query" >
        <patern>^\/s1</patern>
        <path>search1</path>
    </action>
```

Тег \<action\> имеет обязательный атрибут type. Это атрибут определят тип (java класс ) с помощью которого 
осуществляется работа с базой данных. Более подробно про это будет описано ниже.

Внутри тега \<action\> содержится элемент \<patern>\

Элемент <patern> это regexp выражение. С его помощью задается url для rest метода,
который описывает данный "action" .

В web.xml базовый url для доступа к PageServlet задан как /rest/db/*

```
<servlet-mapping>
        <servlet-name>PageServlet</servlet-name>
        <url-pattern>/rest/db/*</url-pattern>
</servlet-mapping> 
```

Элемент ```<patern>^\/s1</patern>``` определит url для доступу к описываему с помощью тега  \<action\> 

В данном случае для

```
      <action type="query" >
        <patern>^\/s1</patern>
        <path>search1</path>
    </action>
```
Url для вызова rest будет [host:port]/[webapp/rest/db/s1 так как regexp определенный внутри тега \<patern\>
описан следующим образрм

```
<patern>^\/s1</patern>
```   

Для описания  параметров вызова rest метода описываему тегом \<action>\ предназначен элемент \<context\>

Пример

```
  <action type="dml">
        
        <patern>^\/create1</patern>
        <path>create1</path>
        <context>
            <fname>json/fname</fname> 
            <mname>json/mname</mname>
            <sname>json/sname</sname>
            <gender>json/gender</gender>
            <birthdate>json/birthdate</birthdate>
            <organizationid>json/organizationid</organizationid>
        </context>
        
    </action>
```   

SQL запрос соответствующий этому rest методу.
```
<create1>
        <parameter type="string" name="fname"/>
        <parameter type="string" name="mname" />
        <parameter type="string" name="sname"/>
        <parameter type="string" name="gender" />
        <parameter type="string"  name="birthdate" />
        <parameter type="string"  name="organizationid" />
        <parameter type="string" name="id" value="PAGE.guid()"/>
        <parameter out="true" type="string" name="id"/>
        <sql>    
         <![CDATA[
            BEGIN
             insert into ADMINISTRATIVE_PRACTITIONER
             (fname,mname,sname,gender,birthdate,organizationid,id)
             values 
             (?,?,?,?,?,?,?) returning  id into ?;
            END; 
      
        ]]>
        </sql>
      </create1>
 ```
Данный запрос содержит семь позиционных параметров. Шесть из них входные и один выходной (параметр id)

Ниже приведено соответствие между содержимого секции \<context\> и позиционных параметров запроса
(элементов  \<parameter\> заданных в описании sql запросов).


```
<create1>
 <parameter type="string" name="fname"/>   <-------------<fname>json/fname</fname>
 <parameter type="string" name="mname" /> <--------------<mname>json/mname</mname>
 <parameter type="string" name="sname"/> <---------------<sname>json/sname</sname>
 <parameter type="string" name="gender" /> <-------------<gender>json/gender</gender>
 <parameter type="string"  name="birthdate" /> <----------<birthdate>json/birthdate</birthdate>
 <parameter type="string"  name="organizationid" /> <-----<organizationid>json/organizationid</organizationid> 
 <parameter type="string" name="id" value="PAGE.guid()"/>
 <parameter out="true" type="string" name="id"/> 
```  

Как было показано в приведенном выше примере секция \<context\> служит для формирования контекста позиционных 
параметров в описание sql запросов. Этот контекст формируется с помощью тегов и выражений XPATH.  
Имя каждого тега внутри  \<context\> соответствует  атрибуту name в теге \<parameter\> Данный тег описывает 
позиционный параметр sql запроса.  

Контекст параметров для rest запроса можно условно представить следующей структурой данных

```
  {
    "groups":[....], 
    "params":{....},
    "json":....,
    "request":{} 
  }
```

Как было описано выше доступ к элементам этой структуры осуществляется с помощью выражения XPATH.
Это выражения вычисляется с помощью JXPATH https://commons.apache.org/proper/commons-jxpath/

Ниже приводится описание структуры данных контекста параметров rest запроса.

### Элемент groups

Элемент \<patern\> (см элемент \<action\> ) представляет собой regexp выражение .

Пример
```
<action type="echo" >
        <patern>^\/(abc|xy|def)/(.+)</patern>
        <context>
            <observationtype>groups[1]</observationtype>
            <id>groups[2]</id>
        </context>
</action>

 
```
В этом примере контекст параметров будет сформирован следующем образом

```
groups":[значение первой группы, значение второй группы]

```

Контекст позиционных параметров запроса будет таким
```
  { "observationtype" <- groups[1] значение первой группы,
    "id" <-------------- groups[2] значение второй группы
  }
```
Пример вызова этого rest метода 

```
  [host:port]/[webapp]/rest/db/abc/someoid
```
Сформированный контекст позиционных параметров будет иметь следующий вид
```
{"observationtype":"abc",
  "id":"someoid"
}
``` 

### Элемент params

Элемент params это параметры http запроса.

Пример 

```
<action type="row" >
        <patern>^\/checkpwd</patern>
        <path>checkpwd</path>
        <context>
            <uname>params/uname</uname>
            <pwd>params/pwd</pwd>
        </context>
</action>
```

Данный пример иллюстрируют вызов rest метода с параметрами в http запросе

Пример вызова
```
  [host:port]/[webapp]/rest/db/checkpwd?uname=DACZ&pwd=15

```

Сформированный контекст позиционных параметров будет иметь следующий вид
```
{"uname":"DACZ",
 "pwd":"15"
}
``` 

### Элемент json 

В теле http запроса может быть передан некоторый json.


Пример описания rest метода

```
<action type="row" >
        <patern>^\/checkpwd</patern>
        <path>checkpwd</path>
        <context>
            <uname>json/username</uname>
            <pwd>json/pasword</pwd>
        </context>
</action>
```

Пример вызова этого rest метода

```
URL -[host:port]/[webapp]/rest/db/checkpwd

Тело запроса -  {"username":"DACZ",
                 "pasword":"15"
                }
``` 

Сформированный контекст позиционных параметров будет иметь следующий вид
```
{"uname":"DACZ",
 "pwd":"15"
}
```

### Элемент request

Элемент request представляет собой java oбъект  реализующий интерфейс HttpServletRequest. http://docs.oracle.com/javaee/6/api/javax/servlet/http/HttpServletRequest.html

### Формат результата вызова rest метода

Обычно rest метод возвращает результат формате json.  Существует правда поддержка для загрузки выгрузки файлов,
но она будет описана позже.

Структура возвращаемого json в случае успешного вызова будет такой 

```
{
    "success": true,
    "data":... возвращаемые данные
}
```

Пример

```
   запрос -> rest http://localhost:8083/myapp/rest/db/patient/userinfo/get
   
   
   ответ-> {
             "success": true,
             "data":
              {
               "id": "109337b1-1494-25fb-a903-1401d9f212ea",
               "firstname": "Андрей",
               "surname": "Тимофеев",
               "patname": "Генрихович",
               "gender": "M",
               "birthdate": "1959",
               "email": "aleksey.butin@list.ru",
               "phone": "91519336913"
            }
    }


``` 

Структура возвращаемого json в случае ошибки будет такой

```
{
    "success": false,
    "error":"сообщение об ошибке"
}
```
Пример

```
   запрос -> rest http://localhost:8083/myapp/rest/db/patient/userinfo/get

   ответ-> {
             "success": false,
             "error": "org.postgresql.util.PSQLException: ERROR: column "abracadakkkk" does not exist  Позиция: 8"
           }

```

### Важное замечание

Выше говорилось о контексте позиционных параметров. На самом деле термин контекст позиционных параметров не совсем
верен. Более правильный термин контекст вычисления позиционных параметров

Приведенный ниже пример иллюстрирует это
```
PAGE.dml(con, xml,"updateorder", PAGE.params(
                     "somestruct",PAGE.params("id","4567",
                                             "firstname","ВАСЯ"
                                             )
     ));
 ```
 В контекст вычисления параметров запроса было передана структура данных.
```
  {
    "somestruct":{
                     "id","4567",
                     "firstname","ВАСЯ"
                 }
  }

```

Описание ресурса sql запроса  

```

      <updateusers>
         <parameter type="string" name='id' value="somestruct.id" />
          <parameter type="string" name='firstname' value="somestruct.firstname"/>
          <parameter type="string" name='id' value="somestruct.id"/> 
            <sql>
         <![CDATA[
                 update some_users set
                   id=?, <---------------------- "4567"
                   firstname=? <---------------- "ВАСЯ"
                 where id=? <------------------- "4567" 
            </sql>
          ]]>
    </updateusers>

```   

Значение атрибута value представляет собой выражение на языке MVEL. Результат вычисления этого выражения в  
контексте вычисления параметров запроса будет является значением позиционного параметра.

Ниже приводится пример описания вызова rest метода, для данного sql запроса .

```

<action type="dml" >
        <patern>^\/updateusers</patern>
        <path>updateusers</path>
        <context>
            <somestruct>json</uname>
        </context>
</action>

```

### Реализация rest методов.

Атрибут тега \<action\> type определяет реализацию rest метода

Для того что бы реализовать rest метод нужно реализовать интерфейс Executer. Ниже приводится описание этого 
интерфейса
   
```
package org.xsystem.sql2.http;

import java.sql.Connection;
import java.util.List;
import java.util.Map;
import java.util.stream.Stream;
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.xsystem.sql2.page.PAGE;

public interface Executer {
   public Object execute(Map params) throws RuntimeException;
   
     
   public void parse(Element element);
   
   
   public static Object dml(String path, Map<String, Object> params) {
      Enviroment env= Enviroment.getEnviroment();
      Connection connection=env.getConnection();
      Document document=env.getDocument();
      Object ret=PAGE.dml(connection, document, path, params);
      return ret;
   }
   
   public static Map<String, Object> row(String path, Map<String, Object> params) {
      Enviroment env= Enviroment.getEnviroment();
      Connection connection=env.getConnection();
      Document document=env.getDocument();
      Map<String, Object> ret=PAGE.row(connection, document, path, params);
      return ret;
   }
   
   public static Object rowValue(String path, Map<String, Object> params,String rowName) {
      Enviroment env= Enviroment.getEnviroment();
      Connection connection=env.getConnection();
      Document document=env.getDocument();
      Object ret=PAGE.rowValue(connection, document, path, params,rowName);
      return ret;
   }
   
   public static Stream<Map<String, Object>> stream(String path, Map<String, Object> params) {
      Enviroment env= Enviroment.getEnviroment();
      Connection connection=env.getConnection();
      Document document=env.getDocument();
      Stream<Map<String, Object>> ret=PAGE.stream(connection, document, path, params);
      return ret;
   }
   
   public static List<Map<String, Object>> list(String path,Long skip, Integer total, Map<String, Object> params) {
      Enviroment env= Enviroment.getEnviroment();
      Connection connection=env.getConnection();
      Document document=env.getDocument();
      List<Map<String, Object>> ret=PAGE.list(connection, document,path,skip,total, params);
      return ret;
   }
   
   public static List<Map<String, Object>> list(String path, Map<String, Object> params) {
      Enviroment env= Enviroment.getEnviroment();
      Connection connection=env.getConnection();
      Document document=env.getDocument();
      List<Map<String, Object>> ret=PAGE.list(connection, document, path, params);
      return ret;
   }
}


```  

Как видно из описания этого интерфейса, необходимо реализовать следующие методы

```
   public Object execute(Map params) throws RuntimeException;
     
   public void parse(Element element);
    
```


 Метод execute ответственен непосредственно за реализацию rest метода.  
 
 Метод parse  ответственен за разбор параметров которые могут быть определены внутри тега \<action\>
 
 Пример
 ```
   public class DMLExecuter implements Executer {
    protected String path=null;
    
    public void parse(Element element){
       XMLUtil.elements(element).forEach(chldelement -> {
           String attrName = chldelement.getLocalName();
           switch (attrName) {
               case "path": {
                   path = XMLUtil.getContentText(chldelement);
                   break;
               }
           }
        }); 
    }
    
    @Override
    public Object execute(Map params) throws RuntimeException {
        Object ret=Executer.dml(path, params);
        return ret;
    }
}
```

В приведенной ниже таблицы приведено большинство предопределенных реализаций интерфейса Executer.


| Значение aтрибута type | Аналог в описание класса PAGE | Класс реализующий Executer    |
| ---------------------- |:-----------------------------:| :--------------------------------------------:|
| query                  |       PAGE.list               |  org.xsystem.sql2.http.actions.SelectExecuter | 
|                        |                               |                                                |
| row                    |       PAGE.row                |   org.xsystem.sql2.http.actions.RowExecuter    |
|                        |                               |                                                |
| dml                    |       PAGE.dml                | org.xsystem.sql2.http.actions.DMLExecuter      |
|                      |                                 |                                               |

Классы SelectExecuter и RowExecuter унаследованы от класса DMLExecuter . В классе DMLExecuter определен 
метод public void parse(Element element) . Классы SelectExecuter и RowExecuter наследует это метод.
Ниже приводится реализация этого метода. 

```
public class DMLExecuter implements Executer {
    protected String path=null;
    
    public void parse(Element element){
       XMLUtil.elements(element).forEach(chldelement -> {
           String attrName = chldelement.getLocalName();
           switch (attrName) {
               case "path": {
                   path = XMLUtil.getContentText(chldelement);
                   break;
               }
           }
        });
  ```
 Метод parse  ответственен за разбор параметров которые могут быть определены внутри тега \<action\>
 В данном случае тег \<path\> задает выражение ХPATH ,это выражение определяет описание sql запроса  
 в хml документе заданным тегом \<location\>

Пример 

ХML содержащий описание rest методов
 
 ```
<?xml version="1.0" encoding="UTF-8"?>

<page>
   
    <location>file:///SQL/pages/testsql.xml</location>
    
    <action type="query" >
        <patern>^\/list</patern>
        <path>someselect</path> 
    </action>
 
</page>   

  ```
 
ХML содержащий описание sql запросов.

  ```
<?xml version="1.0" encoding="UTF-8"?>
<root>
    
    <someselect>
        <sql>
            select * from  sometable
        </sql>
    </someselect>

</root>
  ```

В приведенном примере выражение XPATH ( someselect ) определяет описание sql запроса.
Это описание определяется тегом  \<someselect\> в хml документе, который содержит описание sql запросов.


### Создание собственных (не зарегистрированных ) rest методов

Как говорилось выше - что бы реализовать rest метод нужно реализовать интерфейс Executer.

В приведенном ниже примере реализовывается rest метод MyEcho. Данный метод занимается тем что  
возвращает переданные ему параметры.

Пример
java код

```
package org.somepakage.actions;

import java.util.Map;
import org.w3c.dom.Element;
import org.xsystem.sql2.http.Executer;

public class MyEcho implements Executer{

    @Override
    public Object execute(Map params) throws RuntimeException {
        return params;
    }

    @Override
    public void parse(Element element) {
    }
    
}

```

ХML содержащий описание rest методов

 ```
<?xml version="1.0" encoding="UTF-8"?>

<page>
   
    
    <executer name="MYECHO" class="org.somepakage.actions.MyEcho" />    

    <action type="MYECHO" >
        <patern>^\/list</patern>
         <context>
            <somestruct>json</uname>
        </context>
     </action>
 
</page>   

  ```
Тег \<executer\> предназначен для регистрации класса реализующего rest метод.
Атрибут name задает  значение атрибута type тега \<action\>
Атрибут class задает имя java класса

Для реализации интерфейса Executer может потребоваться к примеру соединение с базой данных или
экземпляр хml документа содержащий описание sql запросов.
Для этой цели существует интерфейс Enviroment (org.xsystem.sql2.http.Enviroment)  

В момент исполнения метода execute (реализация rest метода) класса реализующего интерфейс Executer  
создается экземпляр класса типа Enviroment. Его время жизни - исполнение метода execute.

Пояснение

```
  public class PageServlet2 extends RestApiTemplate {
     ...
     static ThreadLocal<Enviroment> enviromentLocal = new ThreadLocal();
```

Ниже приведен код этого интерфейса 
```
public interface Enviroment {
        
    public static Enviroment getEnviroment(){
       return PageServlet2.getEnviroment();
    }
    
    
    public HttpServletRequest getHttpRequest();
    
    public Connection getConnection();
    
    public Document  getDocument();
    
}
```
Пример использования
```
public interface Executer {
       
   ....
   public static Object dml(String path, Map<String, Object> params) {
      Enviroment env= Enviroment.getEnviroment();
      Connection connection=env.getConnection();
      Document document=env.getDocument();
      Object ret=PAGE.dml(connection, document, path, params);
      return ret;
   }

  ....

```
Пояснения к примеру   
Enviroment env=Enviroment.getEnviroment() - получение экземпляра Enviroment  

Connection connection=env.getConnection(); - получения соединения с базой данных (см описание тега \<connection>\)   

Document document=env.getDocument(); - получение хml документа , описания sql запросов (см описание тега \<location\>) 


Замечание тег \<action\>  может иметь aтрибут connection. Значение этого атрибута -имя соединения с базой данных.

Пример  

```
<page>

    <connectionmanager class="org.xsystem.sql2.http.impl.JNDIConnectionManager"/> 
    <connection>
        <pg>java:/comp/env/jdbc/fhir</pg>
        <defualt>java:/comp/env/jdbc/wfh1</defualt>
    </connection>
    
    <location>file:///SQL/pages/testsql.xml</location>
    
    <action type="query" connection="pg">
        <patern>^\/listP</patern>
        <path>someselect</path> 
    </action>

    <action type="query" >
        <patern>^\/listO</patern>
        <path>someselect</path> 
    </action>
  
  ....
 
```
В момент выполнения rest .../listP будет использоваться соединение - java:/comp/env/jdbc/fhir .  
Атрибут  connection определен и имеет значение pg.


В момент выполнения rest .../listO будет использоваться соединение - java:/comp/env/jdbc/wfh1 .  
Атрибут  connection не определен. Используется значение по умолчанию.    
Это значение определено тегом \<defualt\> внутри описания соединений тег \<connection\>  


###  Атрибут eventListener

При определение соединения с базой данных можно определить события которые будут срабатывать  
после получения соединения и перед закрытием соединения.

 Пример  

```
<page>

    <connectionmanager class="org.xsystem.sql2.http.impl.JNDIConnectionManager"/> 
    <connection>
        <defualt eventListener="org.somepackage.ConnectionEventListener">java:/comp/env/jdbc/rfhir</defualt>
    </connection>

  ...

```

При определение соединения \<defualt\> атрибут eventListener определяет события которые будут срабатывать  
после получения соединения и перед закрытием соединения. Значением этого атрибута является имя java класса
Этот класс должен являться реализацией одного или обоих интерфейсов: AfterCreateConnectionEventListener, BeforeCloseConnectionEventListener    

Ниже приводится описание этих интерфейсов

AfterCreateConnectionEventListener

```  
package org.xsystem.sql2.http;

import java.sql.Connection;

public interface AfterCreateConnectionEventListener {
    public void onCreateConnection(Connection  connection);
}
``` 

BeforeCloseConnectionEventListener

``` 
package org.xsystem.sql2.http;

import java.sql.Connection;

public interface BeforeCloseConnectionEventListener {
    public void onCloseConnection(Connection  connection);
}

```   

###  Тег  \<event\>

С помощью тега \<event\> можно определить события , которые будут срабатывать до и после вызова rest метода.

Пример

```
<page>

  <event name="SimpleCompliteTaskEvent" class="org.xsystem.some.CompliteTaskEventListener"/>

```

Атрибут class задает имя java класса. Этот класс должен реализовывать интерфейс ActionEventListener.  
Ниже приведено описание этого интерфейса. 

```   
package org.xsystem.sql2.http;

public interface ActionEventListener {
     public void onEvent(Object context);
}


```

Атрибут name нужен для регистрации этого класса. 


Пример

XML документ описывающий вызовы rest методов.
```
<page>

    <connectionmanager class="org.xsystem.sql2.http.impl.JNDIConnectionManager"/> 
    <connection>
       <defualt>java:/comp/env/jdbc/rfhir</defualt>
    </connection>
    
    
    <event name="MyEvent" class="org.xsystem.TestActionEvent" />   

    <action type="row" >
        <patern>^\/checkpwd</patern>
        <path>checkpwd</path>
        <before name="MyEvent"/>
        <after name="MyEvent"/>
        <context>
            <uname>params/uname</uname>
            <pwd>params/pwd</pwd>
        </context>
    </action>

</page>
```  

Реализация  интерфейса ActionEventListener

```
public class TestActionEvent implements ActionEventListener{

    @Override
    public void onEvent(Object context) {
        System.out.println(context);
    }
    
}


```
 
Теги \<before name="MyEvent"/\>  \<after name="MyEvent"/\> 
определяют что будет исполнятся метод onEvent. 
Этот метод определен в классе TestActionEvent,  до (before) и после (after) исполнения rest метода. 


###  Тег  \<errorhandler\>

Тег  \<errorhandler\> позволяет описать свой обработчик ошибок.

Пример 

```
<page>

    <connectionmanager class="org.xsystem.sql2.http.impl.JNDIConnectionManager"/> 
    <connection>
        <defualt">java:/comp/env/jdbc/rfhir</defualt>
    </connection>
    
    <errorhandler>org.xsystem.MNPErrorHandler</errorhandler>
```

Телом тега  \<errorhandler\> служит имя java класса. Этот класс должен реализовывать  
интерфейс ErrorHandler.

Ниже приведено описание этого интерфейса. 

```   
package org.xsystem.sql2.http;

public interface ErrorHandler {
    public Object handler(Throwable e);
}



```

###  Тег  \<include\>

Тег  \<include\> позволяет разбить файл описания rest методов на несколько файлов.

Пример

Файл main.xml
```
<page>

    <connectionmanager class="org.xsystem.sql2.http.impl.JNDIConnectionManager"/> 
    <connection>
        <defualt>java:/comp/env/jdbc/rfhir</defualt>
    </connection>
    
    <include href="file:///SQL/pages/glossary/glossarypage.xml" /> 
    <include href="file:///SQL/pages/testpage.xml" />
    
</page>   

``` 

Значение атрибута href является ссылка на файл содержащий описание rest методов.

Пример файловой структуры.

```
 webapp +
        +SQL--+
        |     |
        |     +--main.xml
              |
              +--pages--+
                        |
                        +---testpage.xml
                        |
                        +---testsql.xml
                        |
                        +--glossary--+ 
                                     |
                                     +---glossarypage.xml
                                     |
                                     +---glossarsql.xml
                                                            
``` 

###  Поддержка загрузки выгрузки файлов. 

Пример иллюстрирующий загрузку файлов.

SQL запрос


```

<file>
        <upload>
            <parameter type="string"  name="filename" />
            <parameter type="string"  name="contenttype" />
            <parameter type="string"  name="format" />
            <parameter type="BIGINT"  name="size" />
            <parameter type="LONGVARBINARY"  name="content" />
            <parameter type="string"  name="description" />
            <sql>
                insert into rfhir.v_patient_files
                (filename,
                mimetype,
                ext,
                size,
                content,
                description,
                patientid
                )
                values (
                ?,
                ?,
                ?,
                ?,
                ?,
                ?,
                rfhir.curentuserid()
                )
            </sql>
        </upload>
......
```

Описание rest метода

```
<action type="dml"> 
        <patern>file/create</patern>
        <path>file/upload</path>
        <context form="true">
            <description>params/description</description>
            <contenttype>params/file/contentType</contenttype>
            <format>params/file/fileType</format>
            <size>params/file/size</size>
            <filename>params/file/fileName</filename>
            <content>params/file/data</content>
         </context> 
    </action>
```

Атрибут form="true" тега \<context\>  
Определяет что данные будут передаваться POST запросом с помощью веб-формы.  
Так как будет передаваться файл форма должна иметь атрибут enctype="multipart/form-data"  
В приведенном выше примере предполагается что передаваемый файл на форме будет определен
примерно так 

```
   <form enctype="multipart/form-data" action="/file/create" method="post">
   ....
     Send this file: <input name="file" type="file">
   ....
   </form>
```

В контекст вычисления позиционных параметров в элементе file будет содержатся структура данных FileTransfer.
Описание этой структуры находится в классе org.xsystem.utils.FileTransfer.

```
<contenttype>params/file/contentType</contenttype> <-- FileTransfer.getContentType() mime type
<format>params/file/fileType</format>   <-- FileTransfer.getFileType() расширение файла
<size>params/file/size</size>           <-- FileTransfer.getSize() размер файла
<filename>params/file/fileName</filename> <-- FileTransfer.getFileName() имя файла
<content>params/file/data</content> <---- FileTransfer.getData() содержимое файла


```

Пример иллюстрирующий выгрузку файлов.

SQL запрос


```
<file>
           <get>
            <parameter type="string" name="id" />
                           
            <sql>
        <![CDATA[
           select 
              A.filename as "filename",
              A.mimetype as "contenttype",
              A.ext as "format",
              A.content as "content"
           from rfhir.v_patient_files A
           where A.ID=?
        ]]>
            </sql>
        </get>

```  

Описание rest метода
 
<action type="row"> 
        <patern>file/preview\/(.+)</patern>
        <path>file/get</path>
        <context>
            <id>groups[1]</id>
        </context> 
        <file download="false" preview="params/thumb" > 
            <contenttype>contenttype</contenttype> 
            <content>content</content> 
            <format>format</format>
            <filename>filename</filename>
        </file>          
 </action>

Тег \<file\> определяет что в качестве ответа rest метода будет передан не json а FILE.

Атрибут тега \<file\> download="false" задает что файл будет отображаться непосредственно  
на странице в режиме пред просмотра. Элемент preview="params/thumb" позволяет в качестве параметра  
запроса передать размер изображения. По умолчанию 200 на 200 px.

Атрибут тега \<file\> download="true" задает что файл будет будет показан с помощью программы 
предназначенной для просмотра файлов. Например word или excel.

```

<file download="false" preview="params/thumb" >  select 
   <contenttype>contenttype</contenttype>  <------  A.mimetype as "contenttype", 
   <content>content</content>  <------------------  A.content as "content"
   <format>format</format> <----------------------  A.ext as "format",
   <filename>filename</filename> <----------------  A.filename as "filename"
</file>                                           from rfhir.v_patient_files A
```


###  Поддержка JMX.

Цитата из  Википедии https://ru.wikipedia.org/wiki/Java_Management_Extensions
Управленческие расширения Java (англ.  Java Management Extensions, JMX) — технология Java, предназначенная для контроля и управления приложениями, системными объектами, устройствами (например, принтерами) и компьютерными сетями

С помощью данной технологии можно построить горизонтальные связи между веб-приложениями исполняющимся внутри одного  
сервера приложений.

Пример использования для сервера приложений Tomcat

```
  |
  +---bin
  |
  +---webapps---+
  |             |
                +---bpmnconsole    <.. вызывы методов Bpm2MachineMBean
                |                    . 
                +--bpmn2holder .......  public class Bpm2MachineMBean extends StandardMBean 
                |                    . 
                |                    .
                +-- someowerapp    <.. вызывы методов Bpm2MachineMBean
```

 В приложение bpmn2holder определен StandardMBean Bpm2MachineMBean.
 Это bean определяет микро сервис предназначенный для управления бизнес процессами.
 
 Ниже приводитится приводится описание интерфейса этого сервиса.

```

package org.xsystem.bpm2machine;

import java.io.InputStream;
import java.io.OutputStream;
import java.util.Collections;
import java.util.Map;

public interface BPManager {

    public static final String constObjectName = "org.xsystem.bpm2machineservice:type=BPManager";

    public String startProcess(String processDefId, Map<String, Object> contex);

    public Map getProcessContext(String contextProcessInstance);

    public void setProcessContext(String contextProcessInstance, Map context);

    public void setProcessContextByTaskId(String taskid, Map context);

    public void stopProcess(String procId);

    void pushTimer(String timerId);

    public Map takeTask(String taskId);

    public void compliteUserTask(String taskId, Map<String, Object> contex);

    public String deployDefinitions(InputStream is);

    public void unDeployDefinitions(String key);

    public void takeDefinitions(String key, OutputStream os);

    public Boolean timerStart();

    public Boolean timerStop();

    public Boolean isTimerWorking();

    public static class TaskNotFound extends RuntimeException {
               
        public TaskNotFound(String message) {
            super(message);
        }
    }
}


```

Веб приложение bpmn2holder ничего не делает. Оно только регистрирует микро сервис Bpm2MachineMBean  
Ниже приведен web.xml этого приложения

```
<?xml version="1.0" encoding="UTF-8"?>
<web-app version="2.5" xmlns="http://java.sun.com/xml/ns/javaee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd">
    <display-name>bpmn2holder</display-name>
     <listener>
        <description>ServletContextListener</description>
        <listener-class>org.xsystem.bpm2machineservice.WebServiceHolder</listener-class>
    </listener>    

    <session-config>
        <session-timeout>
            30
        </session-timeout>
    </session-config>
    <welcome-file-list>
        <welcome-file>index.jsp</welcome-file>
    </welcome-file-list>
</web-app>

```
Слушатель (listener) org.xsystem.bpm2machineservice.WebServiceHolder ответственен за регистрацию Bpm2MachineMBean
 
Ниже приведен код этого слушателя

```
  public class WebServiceHolder implements ServletContextListener{
    Bpm2MachineMBean bmnsMean=null;
    
    @Override
    public void contextInitialized(ServletContextEvent sce) {
        try {
            MBeanServer mbs = ManagementFactory.getPlatformMBeanServer();
            ObjectName nameExec = MBeanUtil.createObjectName(Bpm2MachineService.constObjectName);
            bmnsMean=new Bpm2MachineMBean(new Bpm2MachineService());
            bmnsMean.timerStart();
            MBeanUtil.registerMBean(mbs,bmnsMean, nameExec, true);
        } catch (NotCompliantMBeanException ex) {
            System.out.println(ex);
            throw new Error(ex);
        }
        
        System.out.println("Bpm2MachineMBean-I am starting");
    }

    @Override
    public void contextDestroyed(ServletContextEvent sce) {
      MBeanServer mbs = ManagementFactory.getPlatformMBeanServer();
      ObjectName nameExec = MBeanUtil.createObjectName(Bpm2MachineService.constObjectName);
      bmnsMean.timerStop();
      MBeanUtil.unregisterMBean(mbs, nameExec);
      System.out.println("Bpm2MachineMBean-I am stoping");
    }
    
}
  

```

Приложение bpmnconsole будет обращается к методам микро сервиса Bpm2MachineMBean
org.xsystem.bpm2machineservice:type=BPManager - его объектная ссылка.
Хотя существует прокси для вызова методов микро сервиса Bpm2MachineMBean. Но в принципе  
можно обойтись без него.

Фрагмент этого прокси

```

public class BPManagerFactory {

    public static BPManager create() {
        return new BPManagerClient();
    }

    static class BPManagerClient implements BPManager {

        ObjectName name;

        BPManagerClient() {
            name = MBeanUtil.createObjectName(BPManager.constObjectName);
        }

        MBeanServer getPlatformMBeanServer() {
            MBeanServer mbs = ManagementFactory.getPlatformMBeanServer();
            return mbs;
        }

        @Override
        public String startProcess(String processDefId, Map<String, Object> context) {
            MBeanServer mbs = getPlatformMBeanServer();
            try {
                String ret = (String) mbs.invoke(name,
                        "startProcess",
                        new Object[]{processDefId, context},
                        new String[]{
                            String.class.getName(),
                            Map.class.getName()
                        });
                return ret;
            } catch (InstanceNotFoundException | MBeanException | ReflectionException ex) {
                throw new Error(ex);
            }
        }
 ....
 ...

```

Приложения bpmnconsole, bpmn2holder,someowerapp использует свои собственные класслоадеры. 
Можно сказать что каждое приложение исполняется в своем адресном пространстве. 
Приложения bpmnconsole и someowerapp использует единственный экземпляр микро сервиса Bpm2MachineMBean.

Этого эффекта можно было бы достичь оформив Bpm2MachineService (непосредственно реализация сервиса)  
как Singleton или JNDI ресурс. НО в этом случае необходимо было бы и реализацию сервиса и все библиотеки
от которых она зависит положить в системную директорию tomcat lib. Это не очень хорошая мысль.
Использовать OSGI ? Но тогда технология стала бы чуть боле тяжеловесной. Ждать появления 
модульности java 9 ? C помощью использования в качестве решения JMX получилась модульность.


В описание rest методов можно использовать технику вызова MBean

###  Тег \<objectname\>

Тег \<objectname\> предназначен для определения объектной ссылки

Пример  
```
<page>
    <connectionmanager class="org.xsystem.sql2.http.impl.JNDIConnectionManager"/> 
    <connection>
        <defualt>java:/comp/env/jdbc/rfhir</defualt>
    </connection>
    
    
    <objectname name="BPManager">org.xsystem.bpm2machineservice:type=BPManager</objectname>
```

Класс MBeanInfoExecuter определен в пакете org.xsystem.sql2.http.actions. Он являться встроенным.
С помощью него можно из rest метода вызвать метод  MBean .

Пример

```
<page>
    <connectionmanager class="org.xsystem.sql2.http.impl.JNDIConnectionManager"/> 
    <connection>
        <defualt>java:/comp/env/jdbc/rfhir</defualt>
    </connection>
    
    
    <objectname name="BPManager">org.xsystem.bpm2machineservice:type=BPManager</objectname>

    <action type="mbeaninvoke" name="BPManager" operation="startProcess">    
        <patern>start/(.+)$</patern>
        <context>
            <processDefId>groups[1]</processDefId>
            <context>json</context>
        </context>
   </action> 
```

Приведенный выше пример иллюстрирует это. 
Вызываем rest ..../start/MYBP. Происходит вызов метода MBean startProcess.

Атрибут type - реализация интерфейса Executer в данном случае MBeanInfoExecuter

Атрибут name  имя объектной ссылки заданное атрибутом name тега \<objectname\> 
 
Атрибут operation имя вызываемого метода MBean. 


### Имитация распределенной транзакции

Появились микро сервисы. Появилась необходимость в мониторе транзакций.
К примеру Bitronix https://github.com/bitronix/. Поддержка распределенных транзакций  
пока не реализована.

В 75% процентов случаем  MBean могут работать с разными схемами одной и той же базы.

Существует пакет system 
pom.хml этого пакета

```
 <?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.xsystem</groupId>
        <artifactId>frameworks</artifactId>
        <version>7.0</version>
    </parent>
    <artifactId>system</artifactId>
    <packaging>jar</packaging>
    <properties>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>
    </properties>
</project>  

```

Этот пакет не имеет никаких зависимостей.
Он содержит один единственный класс JDBCTransationManager2

Ниже приводится сигнатура методов этого класса


```
package org.xsystem.system.sql;

import java.sql.Connection;
import java.sql.SQLException;
import java.util.function.Supplier;

public class JDBCTransationManager2 {
    
    public JDBCTransationManager2(Supplier<Connection> transactionFactory) {
 
    }
  

    public void close() {
 
    public void begin() {
    }
    
    public static boolean isConnection(){
        
    }
    
    public static Connection getConnection(){
       
    }
    
    
    public void commit(){
        
    }
    
    public void rollback() {
       
    }
}


```

Для того что бы разные приложения использовали один и тот же экземпляр этого класса jar файл system.jar  
надо поместить в директорию tomcat lib.

```
  |
  +---bin
  |
  +---webapps
  |  
  +---lib---+
            | 
            +---ojdbc7.jar
            |
            +---postgresql-9.4.1208.jar
            |
            +---system.jar Имитация распределенной транзакции
```
Все остальные приложения должны определять зависимость в своих pom.xml
следующим образом
           
```
<dependency>
            <groupId>org.xsystem</groupId>
            <artifactId>system</artifactId>
            <version>G7.0</version>
            <scope>provided</scope>
</dependency>

```






 

    






  

