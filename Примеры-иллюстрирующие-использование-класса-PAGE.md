Все коды находятся [здесь] (https://github.com/atim123/xsystem/tree/master/frameworks/frameworkdemo/demosql2.2/pagedemo)  

[Демонстрационная база данных] (https://github.com/atim123/xsystem/blob/master/frameworks/frameworkdemo/demosql2.2/pagedemo/sql/demo.sql)

### Step1

Sql запрос 
  
``
  delete from sql2demo.persons

``    

[XML ресурс описывающий запрос] (https://github.com/atim123/xsystem/blob/master/frameworks/frameworkdemo/demosql2.2/pagedemo/src/main/resources/step1.xml)

[java код исполняющий запрос](https://github.com/atim123/xsystem/blob/master/frameworks/frameworkdemo/demosql2.2/pagedemo/src/main/java/org/xsystem/pagedemo/Step1.java)

### Step2

Sql запросы

``
      delete from sql2demo.persons 
 
      insert into sql2demo.persons  
            (firstname,surname,patname,email,phone)
            values
            (?,?,?,?,?)
            returning  id as id
    
``

[XML ресурс описывающий запросы] (https://github.com/atim123/xsystem/blob/master/frameworks/frameworkdemo/demosql2.2/pagedemo/src/main/resources/step2.xml)

[java код исполняющий запросы](https://github.com/atim123/xsystem/blob/master/frameworks/frameworkdemo/demosql2.2/pagedemo/src/main/java/org/xsystem/pagedemo/Step2.java)


### Step2

Sql запросы

``
 
    delete from sql2demo.persons

    insert into sql2demo.persons
            (firstname,surname,patname,email,phone)
            values
            (?,?,?,?,?)
            returning  id as id

    select * from sql2demo.persons

``

[XML ресурс описывающий запросы] (https://github.com/atim123/xsystem/blob/master/frameworks/frameworkdemo/demosql2.2/pagedemo/src/main/resources/step3.xml)

[java код исполняющий запросы](https://github.com/atim123/xsystem/blob/master/frameworks/frameworkdemo/demosql2.2/pagedemo/src/main/java/org/xsystem/pagedemo/Step3.java)


