# Creating Spring boot + Angular multi-module project

### Step 1: Create a spring boot project with minimum dependencies using spring initializer [https://start.spring.io/](https://start.spring.io/)
   * Initializer config

   * Project should look like the below:


   * Now modify the pom.xml to add below
   ``` xml 
      <packaging> pom </packaging>
   ```
### Step 2: Add backend module
   * Now right click on the project folder and select _New -> Other_ and click on **Next**
   * Enter module name as **backend** and check the _Create simple project_ checkbox and click on **Next**
   * Enter GroupId, Name, and Description appropriately

### Step 3: Follow Step 2 and create new module **frontend**
### Step 4: Move application to backend module
   * 