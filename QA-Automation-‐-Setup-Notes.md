Java Dependencies:

Java JDK - Download Link: https://www.oracle.com/java/technologies/downloads/ 
Add Environment Variables: (Under System Variables)
Java Path: 'JAVA_HOME' = 'C:\Program Files\Java\jdk-21.0.1'
Java Bin Path: 'Path' = '%JAVA_HOME%\bin'
Run command prompt: 'java -version'
Something similar to below is displayed:
"java version "21.0.1" 2023-10-17 LTS
Java(TM) SE Runtime Environment (build 21.0.1+12-LTS-29)
Java HotSpot(TM) 64-Bit Server VM (build 21.0.1+12-LTS-29, mixed mode, sharing)"

*****************************************************************************************************
Git Setup:
Google Git setup for Windows -- commands and installer files available.
-----------------------------------------------------------------------------------------------------
EGit Setup:

1) Help --> Eclipse Market place --> Install/Update Egit for Eclipse
2) Window --> Preference --> Version Control(Team) --> Git --> Configuration
Enter user details: email and name --> Apply and Close

Git Commands: (https://docs.google.com/spreadsheets/d/1tFDewWHk0aLX-wPHj6Nkstnq8KEP45flHJq3duJRcIk/edit#gid=1757786201 )

To push code repository and structure from local to GIT repository: (User 1)
git config --global user.name dhanesh299
git config --global user.email dhanesh299@gmail.com
git init
git add *
git status
git commit -m message
git remote add origin https://github.com/dhanesh299/SeleniumPractice.git
git push origin master

To clone existing code repository and structure from GIT repository to Local and push changes: (User 1)
git clone https://github.com/dhanesh299/SeleniumPractice.git
(make changes)
git add *
git status
git commit -m message
git remote add origin https://github.com/dhanesh299/SeleniumPractice.git
git push origin master

To pull latest codes from: (after the GIT repository and Local repository are connected)
git pull origin master

Branches:
git checkout -b qabranch --> create new branch
git branch --> check current branch
git checkout master --> switch to master branch
git checkout qabranch --> switch to qabranch branch
git push origin qabranch --> push code to qabranch
git checkout master
git merge qabranch - merges current branch (master) with qabranch

To drop all changes and commits (Fetches latest history from server. Points local master branch to current date)
git fetch origin
git reset --hard origin/master

*****************************************************************************************************
Selenium Dependencies:

JAR Files:
Download Selenium Jar files for Java: https://www.selenium.dev/downloads/ 
Eclipse Project (Right Click) --> Properties --> Java Build Path --> Class Path --> Add External JARs --> Select all jar files under all the folders inside the downloaded package

*****************************************************************************************************
Web Driver dependencies:

(Latest Selenium JAR packages and maven dependencies contain drivers for 4 main browsers - Chrome, Firefox, Edge and Safari by default; Note date: Nov 27,2023. Hence, Code Line 1 is not necessary)

Chrome driver - https://googlechromelabs.github.io/chrome-for-testing/ 
Select and download the appropriate chromedriver version.

Code line 1 - to set up web driver for Chrome (with JAR files)
System.setProperty("webdriver.chrome.driver.","C:\\My Folder\\7-Learning\\QA\\Dependencies\\Web Drivers\\Chrome\\chromedriver-win64\\chromedriver.exe");
OR
Code line 1 - to set up web driver for Chrome (with Maven dependencies)
WebDriverManager.chromedriver().setup();

Code line 2 - to declare a Chrome driver - 
WebDriver driver=new ChromeDriver();

Similarly do for the other browsers. 
*****************************************************************************************************
TestNG Dependencies:

TestNG Plugin for Eclipse - Install from Eclipse market place (OR) copying URL from testng.org to Eclipse.
(See maven section for maven dependencies for TestNG)
*****************************************************************************************************
Maven Setup:

Eclipse by default comes with Maven plug-in. But Maven needs to be installed separately in order to access it independently from the Windows terminal window.

Go to Apache Maven download page:https://maven.apache.org/download.cgi 
For Windows OS, download the “Binary zip archive”
Set Environment Variables: (Under System Variables)
Maven Path: 'MAVEN_HOME' = 'C:\My Folder\Eclipse\Maven\apache-maven-3.8.1'
Maven Bin Path: 'Path' = '%MAVEN_HOME%\bin'
Open Command Prompt. Run following command::(Shows the maven is installed)
“mvn –version”

Maven Commands:

mvn clean
mvn compile
mvn test


-----------------------------------------------------------------------------------------------------
pom.xml Dependencies: (updated - 01/12/2023)

<!-- Selenium - Java-->
<!-- https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-java -->
<dependency>
    <groupId>org.seleniumhq.selenium</groupId>
    <artifactId>selenium-java</artifactId>
    <version>4.15.0</version>
</dependency>

<!-- Selenium - Web Driver Manager -->
<!-- https://mvnrepository.com/artifact/io.github.bonigarcia/webdrivermanager -->
<dependency>
    <groupId>io.github.bonigarcia</groupId>
    <artifactId>webdrivermanager</artifactId>
    <version>5.6.2</version>
</dependency>

<!-- Selenium - Chrome Driver -->
<!-- https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-chrome-driver -->
<dependency>
    <groupId>org.seleniumhq.selenium</groupId>
    <artifactId>selenium-chrome-driver</artifactId>
    <version>4.15.0</version>
</dependency>

<!-- Selenium - Firefox Driver-->
<!-- https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-firefox-driver -->
<dependency>
    <groupId>org.seleniumhq.selenium</groupId>
    <artifactId>selenium-firefox-driver</artifactId>
    <version>4.15.0</version>
</dependency>

<!-- Selenium - Edge Driver-->
<!-- https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-edge-driver -->
<dependency>
    <groupId>org.seleniumhq.selenium</groupId>
    <artifactId>selenium-edge-driver</artifactId>
    <version>4.15.0</version>
</dependency>

<!-- TestNG -->
<!-- https://mvnrepository.com/artifact/org.testng/testng -->
<dependency>
    <groupId>org.testng</groupId>
    <artifactId>testng</artifactId>
    <version>7.8.0</version>
    <scope>test</scope>
</dependency>

<!-- Cucumber - Java -->
<!-- https://mvnrepository.com/artifact/io.cucumber/cucumber-java -->
<dependency>
    <groupId>io.cucumber</groupId>
    <artifactId>cucumber-java</artifactId>
    <version>7.14.1</version>
</dependency>

<!-- Cucumber - TestNG -->
<!-- https://mvnrepository.com/artifact/io.cucumber/cucumber-testng -->
<dependency>
    <groupId>io.cucumber</groupId>
    <artifactId>cucumber-testng</artifactId>
    <version>7.14.1</version>
</dependency>
 
<!-- Log4j - Core -->
<!-- https://mvnrepository.com/artifact/org.apache.logging.log4j/log4j-core -->
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-core</artifactId>
    <version>2.22.0</version>
</dependency>

<!-- Log4j - API -->
<!-- https://mvnrepository.com/artifact/org.apache.logging.log4j/log4j-api -->
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-api</artifactId>
    <version>2.22.0</version>
</dependency>

<!-- Apache Commons - File Utilities -->
<!-- https://mvnrepository.com/artifact/commons-io/commons-io -->
<dependency>
    <groupId>commons-io</groupId>
    <artifactId>commons-io</artifactId>
    <version>2.15.1</version>
</dependency>

<!-- Extent Reports - by AventStack -->
<!-- https://mvnrepository.com/artifact/com.aventstack/extentreports -->
<dependency>
    <groupId>com.aventstack</groupId>
    <artifactId>extentreports</artifactId>
    <version>5.1.1</version>
</dependency>
----------------------------------------------------------------------------------------------------
Maven Sure Fire - Plug In for TestNG Configuration

<plugin>
	<groupId>org.apache.maven.plugins</groupId>
	<artifactId>maven-surefire-plugin</artifactId>
	<version>3.2.2</version>
	<configuration>
		<suiteXmlFiles>
			<suiteXmlFile>testng.xml</suiteXmlFile>
		</suiteXmlFiles>
	</configuration>
</plugin>

<!-- -->
<!-- -->
<!-- -->
<!-- -->

*****************************************************************************************************
Jenkins - Set up:

Go to https://www.jenkins.io/download 
Download LTS(Long Term Support) variant for Windows
Place it in the folder you want (Example: C:\My Folder\Eclipse\Tools\Jenkins)
Add Environment Variables: (Under System Variables)
Jenkins Home: 'JENKINS_HOME' = 'C:\My Folder\Eclipse\Tools\Jenkins\.jenkins'
NOTE: If you don’t set JENKINS_HOME variable before running jenkins.war file for the first time, by default the ‘\.jenkins’ folder appears at ‘C:\Users\dhane\’’

Go to “jenkins.war” file location ie., “C:\My Folder\Eclipse\Tools\Jenkins”
Open Command Prompt. Run following command:
	“java -jar jenkins.war –httpPort=9090”
(Run on port 9090 or something else to avoid any other software already running on 8080 if any)
A password is generated for jenkins login
Open “https://localhost:9090/” to access Jenkins

Jenkins - Configuration:
Open “https://localhost:9090/”
Enter the password generated in the terminal. (User username admin if asked)
Finish setup and plug in installations as per suggestions.
Add or modify username and password as  - “admin/admin” or as required
Go to “Manage Jenkins” on left pane
Open “Global Tool Configuration” / “Tools”
Under JDK installations, set Name and JAVA_HOME path
Under Maven installations, set Name and MAVEN_HOME path
Apply and Save

Configuring Jenkins Settings and Workspace:

Go to Jenkins Home
Select “New Item”
Enter Item Name say “SeleniumPractice”
Select “Freestyle Project” (This type has Maven integrations) → Click OK
Provide all other informations in the job configuration window
For executing from Local machine: 
Select “Advanced” (Find using search)→ Check “Use Custom Workspace” checkbox and follow any 1 of the below:
In the Directory field, enter .jenkins Home path (or) “{JENKINS_HOME}/project_name” and Copy your Maven Project from your local machine to “Users > dhane > .jenkins” (OR)
Simply enter the location path of the project you are going to use with the jenkins job. Say - “C:\My Folder\Eclipse\Workspaces\SeleniumPractice\SeleniumBasics”

Under “Build Steps”, Select “Add Build Step“
Select “Invoke top-level Maven targets”
Leave Maven Version to “Default”
In Goals field, enter: “test -P Regression” or “test -Dbrowser="$BROWSER" “ (to execute “mvn test -P Regression”)

Under General, Select “This project is parameterized”
- Enter Name as “BROWSER”
- Enter Choices as “chrome”, “firefox” and “edge” in new lines
- Enter description as required

TestNG Plugin for Jenkins:
- Go to “Manage Jenkins” → “Manage Plugins” / “Plugins”
- Select “Available Plugins” → Search - “TestNG Result” → Select the plugin and Install
Under Post-build Actions, Select “Add post-build action”
- Select “Publish TestNG Results”
- Default “TestNG XML report pattern” is “**/testng-results.xml”
- Save the changes

Running Jenkins build job:
Go to Jenkins home page
Select a job - “Selenium Practice”
 







