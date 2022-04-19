# Creating Spring boot + Angular multi-module project

## Create Multi-Module Project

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
   * Right click on application files package and select _Refactor -> Move_ and select _src/main/java_ from backend module
### Step 5: Move build plugin config from root pom _**magic/pom.xml**_ to _**magic/backend/pom.xml**_
   ```xml
	<build>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
			</plugin>
		</plugins>
	</build> 
   ```
### Step 6: Modify backend and frontend module pom files to include jar packaging
   * Modify the pom.xml to add below
   ``` xml 
      <packaging> jar </packaging>
   ```
### Step 7: Now build the project to verify everything compiles fine

## Create Angular Project

### Step 1: Create a minimal angular project
   * Open terminal and Navigate to _**src/main/java**_ folder in the frontend module
   * Run **ng new -skip-git -directory web np-app
      In this command we are skipping the git repository creation and create a directory web and angular application with name _**node-app**_ 

