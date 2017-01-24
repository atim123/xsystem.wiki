   # Описание проекта  

   #  Зависимости проекта   
      
    <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>servlet-api</artifactId>
            <version>3.0-alpha-1</version>
            <scope>provided</scope>
        </dependency>
        
        <dependency>
            <groupId>com.oracle</groupId>
            <artifactId>ojdbc7</artifactId>
            <version>11.2.0.0.0</version>
            <scope>provided</scope>
        </dependency>

        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <version>9.4.1208</version>
            <scope>provided</scope>
            <!--type>jar</type-->
        </dependency>
        
        <dependency>
            <groupId>org.xsystem</groupId>
            <artifactId>system</artifactId>
            <version>G7.0</version>
            <scope>provided</scope>
        </dependency>

        <dependency>
            <groupId>org.xsystem</groupId>
            <artifactId>xsutils</artifactId>
            <version>G7.0</version>
            <type>jar</type>
        </dependency>
        <!-- Графические фильтры -->
        <dependency>
            <groupId>com.jhlabs</groupId>
            <artifactId>filters</artifactId>
            <version>2.0.235-1</version>
            <!--scope>provided</scope-->
        </dependency>
        <dependency>
            <groupId>commons-io</groupId>
            <artifactId>commons-io</artifactId>
            <version>2.4</version>
        </dependency>
        <dependency>
            <groupId>commons-fileupload</groupId>
            <artifactId>commons-fileupload</artifactId>
            <version>1.2.2</version>
        </dependency>
        <dependency>
            <groupId>org.mvel</groupId>
            <artifactId>mvel2</artifactId>
            <version>2.2.7.Final</version>
        </dependency>
        <dependency>
            <groupId>commons-jxpath</groupId>
            <artifactId>commons-jxpath</artifactId>
            <version>1.3</version>
        </dependency>
        <dependency>
            <groupId>joda-time</groupId>
            <artifactId>joda-time</artifactId>
            <version>2.3</version>
            <type>jar</type>
        </dependency>
        <dependency>
            <groupId>com.google.code.gson</groupId>
            <artifactId>gson</artifactId>
            <version>2.2.4</version>
            <type>jar</type>
        </dependency>


  Проект состоит из двух основных частей частей.
*  1 часть класс - PAGE .
   этот класс реализован в пакете org.xsystem.sql2.page
   С помощью этого класса можно исполнять нативные SQL запросы.
*  2 часть servlet - PageServlet2.
     Этот servlet реализован в пакете org.xsystem.sql2.http. С его помощью реализуются rest методы для работы с базой данных 

  # Описание класса PAGE.
  Класс PAGE предназначен для исполнения SQL запросов внутри java кода. SQL запрос описывается как внешний ресурс внутри некоторого ХML. 
  
  Ниже в качестве примера представлен фрагмент описания
   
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
 *Тег createtask - по сути является именем запроса

 *Тег parameter - определяет параметры запроса

 *Тег sql - непосредственно SQL запрос 

  Ниже в качестве примера представлен фрагмент использования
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
 Ниже приведена сигнатура метода dml класса PAGE
 ```
   public static Object dml(Connection connection, Document xml, String path, Map<String, Object> params) 
 ```
   *Параметр connection - соеденение с базой данных

   *Параметр xml - хml документ в котором содержится описание запроса. В данном случае createtask

   *Параметр path - выражение ХPATH. Данное выражение идентифицирует запрос в хml документе. В данном случае  - createtask

   *Параметр params - параметры запроса

 **Методы класса PAGE**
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
Сигнатуры всех методов имеют почти одинаковую структуру Все методы класса статические.  
Первый параметр 'connection' - соединение  с базой данных.  
Второй параметр 'xml' - ХML документ.  
Третий параметр 'path' - выражение ХPATH. Данное выражение идентифицирует запрос в хml документе.  
В каждом методе присутствует 'params'  - набор параметров sql запроса  

Описание методов класса  

*Метод params
  Имеет следующую сигнатуру  

  ```
   public static Map<String, Object> params(Object... args)
  ```
  Данный метод вспомогательный он позволяет сформировать Маp параметров для sql запроса  
  
  Пример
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

  В результате исполнения params будет содержать следующую структуру данных. 
  ```
    {"process":"someID",
     "token":"someTokenId",
     "name":"BLABLA",
     "formkey":"/some/url/form"
    } 
  ```
 
* Метод dml   
  Этот метод используется для таких запросов как insert update delete.  
  Имеет следующую сигнатуру  

  ```
   public static Object dml(Connection connection, Document xml, String path, Map<String, Object> params)
  ```
  * Первый параметр connection - соединение с базой данных  
  * Второй параметр xml - ХML документ  
  * Третий параметр path - выражение ХPATH. Данное выражение идентифицирует запрос в хml документе.  
  * Четвертый параметр params - параметры sql запроса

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



* Метод row   
  Этот метод используется для выборки единственной строчки из базы данных.  
  Имеет следующую сигнатуру
```
public static Map<String, Object> row(Connection connection, Document xml, String path, Map<String, Object> params)
```
  * Первый параметр connection - соединение с базой данных  
  * Второй параметр xml - ХML документ  
  * Третий параметр path - выражение ХPATH. Данное выражение идентифицирует запрос в хml документе.  
  * Четвертый параметр params - параметры sql запроса

 Возвращаемое значение имеет тип Map\<String, Object\> или null, если запись не найдена.





  

 


 



  
   


