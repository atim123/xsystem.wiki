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


 Возвращаемое значение имеет тип Object. Оно зависит от того что возвращает sql запрос.   
 Это может быть   
     * Число  (количество удаленных или модифицированных или созданных записей)
     * Map\<String,Object\> Структра данных (запись)
     * List\<Map\<String,Object\>\> Список структур данных (список записей)
   
  Ниже приведены примеры использования:  
  * Пример 1  

  Имеется некоторый хml ресурс В нем определен следующий запрос.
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
Фрагмент java кода иллюстрирующий вызов этого запроса

```
     Connection con=getConnection();
     Document   xml=getDocument();

     PAGE.dml(con, xml,"updateorder", PAGE.params("status","someStatus","orderer","4567"));
```

В данном случае sql запрос в принципе не возвращает ничего кроме количества измененных строк. И соответственно не используется. 

  * Пример 2
  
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
Фрагмент java кода иллюстрирующий вызов этого запроса

```
     Connection con=getConnection();
     Document   xml=getDocument();

     Map<String, String> ret =PAGE.dml(con, xml,"updateorder", PAGE.params("orderer","4567","status","someStatus"));
```
 В данном случае sql запрос вернет следующую структуру данных

```
   {
     "orderid":"4567"
   }

``` 
  Следует отметить PAGE.params("orderer","4567","status","someStatus") порядок параметров запроса произвольный   





  

