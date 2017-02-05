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
  Этот метод используется для выборки единственной записи из базы данных.  
  Имеет следующую сигнатуру
```
public static Map<String, Object> row(Connection connection, Document xml, String path, Map<String, Object> params)
```
  * Первый параметр connection - соединение с базой данных  
  * Второй параметр xml - ХML документ  
  * Третий параметр path - выражение ХPATH. Данное выражение идентифицирует запрос в хml документе.  
  * Четвертый параметр params - параметры sql запроса

 Возвращаемое значение имеет тип Map\<String, Object\> или null, если запись не найдена.

Ниже приведен пример использования:  

  Имеется некоторый хml ресурс В нем определен следующий запрос.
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
Фрагмент java кода иллюстрирующий вызов этого запроса

```
     Connection con=getConnection();
     Document   xml=getDocument();

     Map<String, String> ret=PAGE.row(con, xml,"updateorder", PAGE.params("orderer","4567"));
```
    В данном случае sql запрос вернет следующую структуру данных

```
   {
     "status":"someStatus",
     "orderid":"4567"
   }

``` 

* Метод rowValue  
  Этот метод используется для выборки значения некоторого поля из выбранной записи  из базы данных.  
  Имеет следующую сигнатуру

```
public static Object rowValue(
     Connection connection, 
     Document xml, 
     String path, 
     Map<String, Object> params,
     String rowName
)
```
  * Первый параметр connection - соединение с базой данных  
  * Второй параметр xml - ХML документ  
  * Третий параметр path - выражение ХPATH. Данное выражение идентифицирует запрос в хml документе.  
  * Четвертый параметр params - параметры sql запроса
  * Пятый параметр rowName - имя возвращаемого поля из выбранной записи.

Возвращаемое значение имеет тип Object и представляет собой значение выбираемого поля

Ниже приведен пример использования:

 Имеется некоторый хml ресурс В нем определен следующий запрос.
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
 Фрагмент java кода иллюстрирующий вызов этого запроса c помощью описанного выше метода rowValue
```
     Connection con=getConnection();
     Document   xml=getDocument();

     String status=(String)PAGE.rowValue(con, xml,"updateorder", PAGE.params("order/getstatus","4567"),"status");
```
    В данном случае sql запрос вернет значение поля "status"  
    
    Замечание параметр path - выражение ХPATH.  
    А раз это выражение XPATH то запросы внутри xml документа можно группировать по группам. 
    Например группа запросов имеющая отношение к заказу сгруппирована внутри тега order.  

* Метод stream   
  Этот метод используется для выборки множества записей из базы данных.  
  Имеет следующую сигнатуру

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

  * Первый параметр connection - соединение с базой данных  
  * Второй параметр xml - ХML документ  
  * Третий параметр path - выражение ХPATH. Данное выражение идентифицирует запрос в хml документе.  
  * Четвертый параметр skip - сколько следует пропустить записей  
    Если значение параметра null выборка начинается с 1 записи
  * Пятый параметр total - максимальное количество возвращаемых записей  
    Если значение параметра null выбираются все записи 
  * Шестой параметр params - параметры sql запроса

 Возвращаемое значение имеет тип Stream\<Map\<String, Object\>\> и представляет собой множество записей

 Остальные методы являются производными от описанного выше метода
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

* Метод Stream
  Этот метод используется для выборки значения некоторого поля из выбранной записи  из базы данных.  
  Имеет следующую сигнатуру

```
public static Stream<Map<String, Object>> stream(
              Connection connection, 
              Document xml, 
              String path, 
              Map<String, Object> params
             ) 
```
  * Первый параметр connection - соединение с базой данных 
  * Второй параметр xml - ХML документ  
  * Третий параметр path - выражение ХPATH. Данное выражение идентифицирует запрос в хml документе.  
  * Четвертый параметр params - параметры sql запроса
  
  Возвращаемое значение имеет тип Stream\<Map\<String, Object\>\> и представляет собой множество записей 

* Метод List   
  Этот метод используется для выборки множества записей из базы данных.  
  Имеет следующую сигнатуру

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

  * Первый параметр connection - соединение с базой данных  
  * Второй параметр xml - ХML документ  
  * Третий параметр path - выражение ХPATH. Данное выражение идентифицирует запрос в хml документе.  
  * Четвертый параметр skip - сколько следует пропустить записей  
    Если значение параметра null выборка начинается с 1 записи
  * Пятый параметр total - максимальное количество возвращаемых записей  
    Если значение параметра null выбираются все записи 
  * Шестой параметр params - параметры sql запроса

 Возвращаемое значение имеет тип List\<Map\<String, Object\>\> и представляет собой множество записей

* Метод List   
  Этот метод используется для выборки множества записей из базы данных.  
  Имеет следующую сигнатуру

 ```
public static List<Map<String, Object>> List(
                      Connection connection, 
                      Document xml, 
                      String path,
                      Map<String, Object> params
                 )
  ```

  * Первый параметр connection - соединение с базой данных  
  * Второй параметр xml - ХML документ  
  * Третий параметр path - выражение ХPATH. Данное выражение идентифицирует запрос в хml документе.  
  * Четвертый параметр params - параметры sql запроса

 Возвращаемое значение имеет тип List\<Map\<String, Object\>\> и представляет собой множество записей


Ниже приведены пример использования этой группы методов:  
 
  Имеется некоторый хml ресурс В нем определен следующий запрос.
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
Фрагмент java кода иллюстрирующий вызов этого запроса

```
     Connection con=getConnection();
     Document   xml=getDocument();
     List<Map <String, Object>> ret=  PAGE.list(con, xml,"order/getall", PAGE.params());
```

  В данном случае sql запрос вернет следующую структуру данных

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
**Интерфейс PageHelper**

  Все методы класса PAGE, кроме метода params, в качестве первого параметра используют  соединение с базой данных  
  и ХML документ в качестве второго. Очень часто группа запросов использует одно и тоже соединение с базой данных
  и один и тот же хml ресурс, где описаны sql запросы. Интерфейс PageHelper позволяет сгруппировать эти запросы
  внутри некоторого блока кода.  
  
  Ниже приведено описание этого интерфейса.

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

Пример использования этого интерфейса

Фрагмент java кода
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

Описание хml ресурса содержащего запросы используемые в этом классе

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

**Класс SQL**

В некоторых случаях возникает необходимость описывать тексты sql запросов не в отдельном ресурсе, а непосредственно  
в коде. Для этих целей существует класс  org.xsystem.sql2.page.SQL

Ниже приводится его описание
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
Пример использования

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

В приведенном выше примере фрагмент кода   
```
SQL.exec(connection, "{call set_config('user.current',?, false)}", SQL.arglist(principal));
```
иллюстрирует  описание sql запроса непосредственно в java коде



**Описание структуры хml для SQL запросов** 

Как было показано выше sql запросы оформляются в хml документах.  
Нет ни каких особенных требований к структуре этих документов. Есть требования к фрагментам этих документов,  
в которых непосредственно описываются sql запросы. Как было показано выше фрагмент хml документа в котором  
описан запрос задается с помощью выражения XPATH.

Пример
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
 Фрагмент java кода
```
 PAGE.list(con, xml,"order/getall", PAGE.params());
```
 Выражение ХPATH в данном случае order/getall задает расположение описания sql запроса внутри ХML документа
 
  Ниже приведен пример хml документа содержащий sql запросы. Это пример довольно сложный и приведен только для того
  что бы продемонстрировать все элементы из которых строятся запросы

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

Описание sql запроса состоит из нескольких элементов (xml тегов). Ниже приводится описание этих тегов и их атрибутов  

* Тег \<sql\>  
  Внутри тега sql описывается sql запрос к базе данных. Тег sql является обязательным.
  
  Пример 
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

* Тег \<parameter\>  
  Группа тегов parameter описывают позиционные параметры  sql запроса. Каждый тег описывает один позиционный параметр.  
  Тегов parameter должно быть столько , сколько параметров содержит sql запрос.  
  Так как тег описывает позиционный параметр порядок следования тегов  parameter важен, и должен совпадать с порядком  
  следования позиционных параметров в запросе.
  
  Пример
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
 Фрагмент java кода иллюстрирующий вызов этого запроса

```
     PAGE.dml(con, xml,"updateorder", PAGE.params(
                     "id","4567",
                     "firstname","ВАСЯ"
     ));
```
 В приведенном выше java коде параметр id задается один раз. А в xml  ресурсе описывающем ресурс 
 тег  parameter с атрибутом name равным 'id' встречается дважды , так как запрос имеет три позиционных параметра   
 
 Тег \<parameter\> имеет следующие атрибуты: type, name, if ,value. Ниже приводится описание этих атрибутов.  
  
   * Aтрибут name 

      Атрибут name предназначен для связывания контекста параметров с позиционными параметрами sql запроса. 
      Приведенный выше пример иллюстрировал это.
      
     ```
     PAGE.dml(con, xml,"updateorder", PAGE.params(
                     "id","4567",
                     "firstname","ВАСЯ"
     ));
       ```
     

      В контекст параметров запроса было передано id со значением "4567" и firstname со значением "ВАСЯ"
      В момент исполнения sql запроса позиционные параметры были проинициализированы следующим образом  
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

    Первый позиционный параметр получил значение "4567" второй значение "ВАСЯ" 
    и третий "4567"

   * Aтрибут type  

     Атрибут type задает тип позиционного параметра
     

| Значение атрибута    | java type            |  jdbc type             |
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


Класс PAGE поддерживает механизм конвертирования объектов разных типов.

Пример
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

Фрагмен java кода

   ```
     Connection con=getConnection();
     Document   xml=getDocument();
     
     Integer id=4567;
     Map<String, String> ret=PAGE.row(con, xml,"get", PAGE.params("id",id));
```
В качестве значения параметра id передается целое число 4567. В процессе обработки это число  
будет конвертировано в строку. Это произойдет потому что в описание запроса параметр id описан как string

```
  <parameter type="string" name='id' />

```

Механизм конвертирования описан в классе org.xsystem.sql2.convertor.DefaultConvertor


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



* Aтрибут value
  Aтрибут value позволяет вычислить значение позиционного параметра с помощью выражения.
  В качестве языка для этого выражения используется MVL https://github.com/imona/tutorial/wiki/MVEL-Guide 

  Пример 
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

   Фрагмен java кода

   ```
     Connection con=getConnection();
     Document   xml=getDocument();

     Map<String, String> ret=PAGE.row(con, xml,"createuser", PAGE.params("firstname","bacz"));
  ```
 Приведенный выше пример иллюстрируют использование атрибута value.
 SQL запрос требует двух позиционных параметров, а подается только один PAGE.params("firstname","bacz")
 Второй параметр id вычисляется внутри описания sql запроса с помощью выражения MVEL, заданного внутри 
 атрибута value 
  
 ```
   <parameter type="string" name="id" value="PAGE.guid()"/>
 ``` 

* Aтрибут if 
  Данный атрибут служит для условной инициализации позиционного параметра.    
  Позиционный параметр будет проинициализирован если значение MVEL выражения истина то значение параметра 
  будет проинициализировано.
  
  Пример
 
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
  Первый фрагмент java кода
  
  ```
    Connection con=getConnection();
     Document   xml=getDocument();

     List ret=PAGE.list(con, xml,"createuser", PAGE.params());

  ```
  Параметр 'patientid' не задан . Параметр id будет проинициализирован значением '14567'


  Второй фрагмент java кода
  
  ```
    Connection con=getConnection();
     Document   xml=getDocument();

     List ret=PAGE.list(con, xml,"createuser", PAGE.params("patientid","UUUUUU"));

  ```
  Параметр 'patientid' задан . Параметр id будет проинициализирован значением 'UUUUUU'


  Ниже приводится список дополнительных функций которые могут использоваться в MVEL выражениях.
  Приведенные ниже функции реализованы в классах   
  org.xsystem.sql2.page.functions.PageFunctions и org.xsystem.sql2.page.functions.SqlFunctions

  Функции org.xsystem.sql2.page.functions.PageFunctions
  Эта группа функций в MVEL выражениях имеет префикс PAGE

  Ниже приведено краткое описание класса PageFunctions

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
 Функция List 
 имеет следующую сигнатуру List  list(Object... values)
 
 Пример
 Фрагмент MVEL выражения
 ```
   PAGE.list("AAAA","BBBB","CCC")
 ``` 
 Результат исполнения
 ```
   ["AAAA","BBBB","CCC"]

 ``` 
  Функция set 
 имеет следующую сигнатуру Set  set(Object... values)
 Данная функция в качестве результата возвращает множество сконструированное из переданных ей параметров.
  
  Пример
 Фрагмент MVEL выражения
 ```
   PAGE.set("AAAA","BBBB","CCC")
 ```

Функция structure 
 имеет следующую сигнатуру Map  structure(Object... values)
 Конструирует Map из переданных ей параметров

    Пример
 Фрагмент MVEL выражения
 ```
   PAGE.structure("name","ВАСЯ","age",15)
 ```
Результат исполнения
 ```
   {"name":"ВАСЯ","age":15}

 ``` 

Функция path   
имеет следующую сигнатуру Object path(String path)
Данный фреймворк использует org.apache.commons.jxpath https://commons.apache.org/proper/commons-jxpath/
Этот Фреймворк org.apache.commons.jxpath позволяет использовать выражение ХPATH для доступа к элементам
древовидной структуры данных.

     Пример
   Структура данных
 ``` 
  {"person":{"name":"ВАСЯ","age":15}}

```
   Фрагмент MVEL выражения
 ```
   PAGE.path("person/name")
 ```
   В результате исполнения будет возвращено "ВАСЯ".


Функция in   
имеет следующую сигнатуру Boolean in(String path, Object... values)
Данная функция возвращает значение истина в том случае если значение элемента заданного с помощью выражения
PATH (первый параметр) совпадет хотя бы с одним значением из списка остальных параметров

 Пример


   Структура данных
 ``` 
  {"person":{"name":"ВАСЯ","age":15}}

```
   Фрагмент MVEL выражения
 ```
   PAGE.in("person/name","ЖЕНЯ","ВАСЯ")
 ```
   В результате исполнения будет возвращено true.
  
   Фрагмент MVEL выражения
 ```
   PAGE.in("person/name","ЖЕНЯ","ДИМА","ИГНАТ")
 ```
  
   В результате исполнения будет возвращено false


   Функция exist  
имеет следующую сигнатуру Boolean exist(String path)
Данная функция возвращает значение истина в том случае если существует элемент удовлетворяющий заданному выражению PATH  


   Структура данных
 ``` 
  {"person":{"name":"ВАСЯ","age":15}}

```
   Фрагмент MVEL выражения
 ```
   PAGE.exist("person/firsname")
 ```
   В результате исполнения будет возвращено false (не существует элементов удовлетворяющий заданному выражению PATH)  


Функция guid  
имеет следующую сигнатуру String guid() 
Данная функция возвращает уникальный 128-битный идентификатор.

Пример 

   Фрагмент MVEL выражения
 ```
   PAGE.guid()
 ```
  В результате исполнения будет возвращено значение уникального идентификатор. 
  К примеру - '6F9619FF-8B86-D011-B42D-00CF4FC964FF'  


Функция isGuid
имеет следующую сигнатуру Boolean isGuid(Object obj)
Данная функция определяет можно ли рассматривать переданный ей параметр как уникальный 128-битный идентификатор.

 
Функции проверки типа.  
Эти  функции имеют следующие сигнатуры:

     boolean isBytes(Object o)   
     boolean isMap(Object o)  
     boolean isList(Object o)
     boolean isString(Object o)
     boolean isNumber(Object o)
     boolean isLong(Object o)
     boolean isInt(Object o)
     boolean isDouble(Object o) 
   
  Назначение этих функций - проверка принадлежности переданного параметра данному типу    


Функция nowISODateAsString
имеет следующую сигнатуру String nowISODateAsString()
Данная функция возвращает текущую дату как строку в формате ISO-8601



Ниже приведено краткое описание класса SqlFunctions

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
Эта группа функций в MVEL выражениях имеет префикс SQL .

В некоторых случаях возникает необходимость присвоить значение  позиционного параметра с помощью несложного  
sql запроса. Это можно сделать с помощью представленной выше группы функций.


  Пример
 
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
  Первый фрагмент java кода
  
  ```
    Connection con=getConnection();
     Document   xml=getDocument();

     List ret=PAGE.list(con, xml,"createuser", PAGE.params());

  ```
  Параметр 'patientid' не задан . Параметр id будет проинициализирован значением , которое вернет 
  sql запрос  select curentuserid() as patientid



  Второй фрагмент java кода
  
  ```
    Connection con=getConnection();
     Document   xml=getDocument();

     List ret=PAGE.list(con, xml,"createuser", PAGE.params("patientid","6F9619FF-8B86-D011-B42D-00CF4FC964FF"));

  ```
  Параметр 'patientid' задан . 
  Он будет проинициализирован значением '6F9619FF-8B86-D011-B42D-00CF4FC964FF'



* Тег \<define\>  
  Группа тегов define в основном предназначена для использование техники макроподстановки.

Пример 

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
  
Первый Фрагмент java кода

```
List ret=PAGE.list(con, xml,"getdetails", PAGE.params());

```
При обработки запроса первыми вычисляются все секции заданные тегом \<define\>  
В данном случае параметры запроса не заданы.  

Для этой секции \<define    type="string" name="sql" if="id==null"\>

Условие if="id==null" вернет значение true 

А для этой секции   \<define    type="string" name="sql" if="id!=null" \>

Условие if="id!=null" вернет значение false

 Будет вычислено выражение определенное теле в первой секции define

```
<define    type="string" name="sql" if="id==null"> 
                " SELECT code, good, bad
                FROM rfhir.v_gl_being_activity_mood
                where clz='1'"
  </define>
```

Результат будет помещен в переменную с именем sql . Имя переменной задается атрибутом name  ``` name="sql" ```
Переменная sql будет содержать следующий sql запрос  

```
SELECT code, good, bad
     FROM rfhir.v_gl_being_activity_mood
 where clz='1'
```

Этот запрос не имеет позиционных параметров
Для того что бы запрос не имел параметров В секции \<parameter\> используется следующая техника
```
<parameter type="string" name="id" if="id!=null"/>
```

Будет вычислено значение атрибута if , заданное выражением ``` id!=null ```  
Оно вернет false.  Позиционный параметр id не будет участвовать при исполнение запроса.

В секции /<sql/> определена макроподстановка.
Синтаксис макроподстановок описан в документации MVEL https://github.com/imona/tutorial/wiki/MVEL-Guide

```
            <sql>
                @{sql}
            </sql>
```
После того как макроподстановка будет разрешена секция \<sql\> будет иметь такой вид
 
```
            <sql>
               SELECT code, good, bad
                 FROM rfhir.v_gl_being_activity_mood
               where clz='1'
                
            </sql>
```

После всех этих преобразований хml ресурс описывающий это запрос примет такой вид.

```
<getdetails>
            
            <sql>
               SELECT code, good, bad
                FROM rfhir.v_gl_being_activity_mood
                where clz='1'
             </sql>
 </getdetails>

```

Второй Фрагмент java кода

```
List ret=PAGE.list(con, xml,"getdetails", PAGE.params("id","6F9619FF-8B86-D011-B42D-00CF4FC964FF"));

```
При обработки запроса первыми вычисляются все секции заданные тегом \<define\>  
В данном случае параметр запроса задан  PAGE.params("id","6F9619FF-8B86-D011-B42D-00CF4FC964FF").  

Для этой секции \<define    type="string" name="sql" if="id==null"\>

Условие if="id==null" вернет значение false 

А для этой секции   \<define    type="string" name="sql" if="id!=null" \>

Условие if="id!=null" вернет значение true

 Будет вычислено выражение определенное теле в втрой секции define

```
<define    type="string" name="sql" if="id!=null" > 
                "select code,
                quantity
                from rfhir.v_obs_being_activity_mood_related
                where id=?"
</define>

```

Результат будет помещен в переменную с именем sql . Имя переменной задается атрибутом name  ``` name="sql" ```
Переменная sql будет содержать следующий sql запрос  

```
select code,
       quantity
from rfhir.v_obs_being_activity_mood_related
where id=?

```

Этот запрос  имеет один позиционный параметров и необходимо в секции parameter его задать.
```
<parameter type="string" name="id" if="id!=null"/>
```

Будет вычислено значение атрибута if , заданное выражением ``` id!=null ```  
Оно вернет true.  Позиционный параметр id будет участвовать при исполнение запроса.

В секции /<sql/> определена макроподстановка.
Синтаксис макроподстановок описан в документации MVEL https://github.com/imona/tutorial/wiki/MVEL-Guide

```
            <sql>
                @{sql}
            </sql>
```
После того как макроподстановка будет разрешена секция \<sql\> будет иметь такой вид
 
```
            <sql>

                select code,
                      quantity
                from rfhir.v_obs_being_activity_mood_related
                where id=?
               
            </sql>
```

После всех этих преобразований хml ресурс описывающий это запрос примет такой вид.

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

Описание тега \<define\> 

Данный тег имеет следующие атрибуты  

Атрибут type определяет тип заданного в теле тега выражения  

Атрибут name определяет переменную куда будет присвоено вычисленное заданного в теле тега выражение

Атрибут if задает условие когда данная секция будет вычисляться
  
      
   
  
  
Технику define можно использовать для группы запросов. Для этих целей используется  
тег \<definitions\> . Внутри этого тега задаются теги \<define\>.   

Пример \<define\>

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
Приведенное выше описание группы sql запроса эквивалентно следующему

Пример  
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

В приведенном выше примере два sql запроса имеют одинаковые секции define. С помощью тега  \<definitions\>
эти описания собраны в одну группу и вынесены из описания этих sql запросов.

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

   
   
Расширения написанные для работы с ORACLE.
  
Пример 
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

Атрибут objecttype позволяет опредилить пользовательский тип данных к примеру "COMPLEX_ARR2"
В определение параметров можно указать что это за параметр входной in="true" (по умолчанию все 
параметры являются входными) , или выходной out="true"

# Описание класса PageServlet2..
  Этот servlet реализован в пакете org.xsystem.sql2.http.  
  С его помощью реализуются rest методы для работы с базой данных   

  
 Подключение PageServlet2 к веб приложению.

 Ниже приводится фрагмент файла web.xml иллюстрирующий подключение этого сервлета 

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
 
Сервлет org.xsystem.sql2.http.PageServlet2 имеет параметр repository. Значение этого параметра файл в котором опредялются
все rest методы. 

 ```
  <init-param>
            <param-name>repository</param-name>
            <param-value>/SQL/main.xml</param-value>
  </init-param>
 ```
Путь к файлу ,к примеру /SQL/main.xml, Задается относительно корня веб приложения. 

Пример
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

Ниже приведен пример файла main.xml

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
Далее приводится описание элементов этого документа.

Документ должен иметь корневой тег \<page\>


###  Тег \<connectionmanager\>   

Тег \<connectionmanager\> ределяет реализацию интерфейса ConnectionManager .
Интерфейс реализован в org.xsystem.sql2.http.ConnectionManager 

Ниже приводится описание этого интерфейса

```
package org.xsystem.sql2.http;

import java.sql.Connection;

public interface ConnectionManager {
    public Connection create(String name);

```
В настоящий момент существует только одна реализация этого интерфейса JNDIConnectionManager.
Эта реализация описана в классе org.xsystem.sql2.http.impl.JNDIConnectionManager

Ниже приводится описание этого класса.
   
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










  







 

 



 


  







    
   







  

 


 



  
   


