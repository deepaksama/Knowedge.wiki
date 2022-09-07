# Creating Spring boot + Angular multi-module project

## Create Multi-Module Project

### Step 1: Create a spring boot project with minimum dependencies using spring initializer [https://start.spring.io/](https://start.spring.io/)
   * Initializer config

      ![Spring Boot Initializer](https://github.com/deepaksama/Knowedge/blob/main/spring/springboot-angular-multimodule-proj/images/spring-initializer.png)

   * Project should look like the below:

      ![Project View 1](https://github.com/deepaksama/Knowedge/blob/main/spring/springboot-angular-multimodule-proj/images/project-view-1.png)

   * Now modify the pom.xml to add below
``` xml 
      <packaging> pom </packaging>
```
### Step 2: Add backend module
   * Now right-click on the project folder and select _New -> Other_.  Select _Maven Module_ in the dialog box and click on **Next**

      ![Add New Module](https://github.com/deepaksama/Knowedge/blob/main/spring/springboot-angular-multimodule-proj/images/new-module.png)

   * Enter module name as **backend** and check the _Create simple project_ checkbox and click on **Next**

      ![New Module 2](https://github.com/deepaksama/Knowedge/blob/main/spring/springboot-angular-multimodule-proj/images/new-module-2.png)

   * Enter GroupId, Name, and Description appropriately

      ![New Module 3](https://github.com/deepaksama/Knowedge/blob/main/spring/springboot-angular-multimodule-proj/images/new-module-3.png)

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
   * Open terminal and Navigate to _**src/main/java**_ folder in the frontend module and create a directory web
   * Under web directory Run **ng new -skip-git magic-app
      In this command, we are skipping the git repository creation and creating a directory _**web**_ and angular application with the name _**magic-app**_ 
      * Select Add routing as y and stylesheet format as CSS
         ![Angular App Creation](https://github.com/deepaksama/Knowedge/blob/main/spring/springboot-angular-multimodule-proj/images/angular-app-creation.png)
   * Now add the below build configuration in _**frontend/pom.xml**_
``` xml
	<build>
		<plugins>
			<plugin>
				<groupId>com.github.eirslett</groupId>
				<artifactId>frontend-maven-plugin</artifactId>
				<version>1.12.1</version>
				<configuration>
					<workingDirectory>src/main/java/web/magic-app/</workingDirectory>
					<nodeVersion>${node.version}</nodeVersion>
					<npmVersion>${npm.version}</npmVersion>
				</configuration>
				<executions>
					<execution>
						<id>install node and npm</id>
						<goals>
							<goal>install-node-and-npm</goal>
						</goals>
					</execution>
					<execution>
						<id>npm install</id>
						<goals>
							<goal>npm</goal>
						</goals>
					</execution>
					<execution>
						<id>npm run build</id>
						<goals>
							<goal>npm</goal>
						</goals>
						<configuration>
							<arguments>run build</arguments>
						</configuration>
					</execution>
					<execution>
						<id>prod</id>
						<goals>
							<goal>npm</goal>
						</goals>
						<configuration>
							<arguments>run-script build</arguments>
						</configuration>
						<phase>generate-resources</phase>
					</execution>
				</executions>
			</plugin>
		</plugins>

		<resources>
			<resource>
				<!-- we copy the content of the magic-app directory in the final artifact -->
				<directory>src/main/java/web/magic-app/dist/magic-app</directory>
			</resource>
		</resources>
	</build>
 ```
   * Now add the below to root pom _**magic/pom.xml**_ unter _**<properties></properties>**_ to specify node and npm versions
   ``` xml
		<node.version>16.14.2</node.version>
		<npm.version>8.5.0</npm.version>
   ```
## Create Minimal Backend code
  * Step 1: Add Controller class
     * Right-click on _com.example.magic_ package and click on _New -> Class_ and add .web in the package and provide class name as HelloWorldController

      ![Controller Class](https://github.com/deepaksama/Knowedge/blob/main/spring/springboot-angular-multimodule-proj/images/new-controller.png)

     * Add this code to Controller class
   ``` Java
   import org.springframework.web.bind.annotation.RequestMapping;
   import org.springframework.web.bind.annotation.RestController;

   @RestController
   public class HelloWorldController {
       @RequestMapping("/hello")
       public String hello() {
           return "HellowWorld!";
       }
   }
   ```
## Packaging Backend and FrontEnd into a single executable jar
   * Modify **spring-boo-maven-plugin** to look as below
   ``` Xml
    <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
        <executions>
            <execution>
                <goals>
                    <goal>repackage</goal>
                </goals>
            </execution>
        </executions>
    </plugin>
   ```
   * Now add the below plugin config to **matic/backend/pom.xml**
``` XML
    <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-dependency-plugin</artifactId>
        <version>3.3.0</version>
        <executions>
            <execution>
                <id>merge</id>
                <phase>initialize</phase>
                <goals>
                    <goal>unpack</goal>
                </goals>
                <configuration>
                    <artifactItems>
                        <artifactItem>
                            <groupId>${project.groupId}</groupId>
                            <artifactId>frontend</artifactId>
                            <type>jar</type>
                            <overWrite>true</overWrite>
                            <outputDirectory>${project.build.directory}/classes/static</outputDirectory>
                        </artifactItem>
                    </artifactItems>
                </configuration>
            </execution>
        </executions>
    </plugin>
```


