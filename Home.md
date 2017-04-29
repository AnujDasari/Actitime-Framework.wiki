Welcome to the ActiTimeProject wiki!
# ActiTimeProject
A simple framework to run Functional and UI Test Scripts for actiTIME application. The same framework can be used to run scripts - in Desktop browsers(firefox,chrome and internet explorer); in chrome browser on Android Device; and to run scripts on a Native Android App.

Sample test scripts have been written to execute test scripts across the three platforms - Desktop, Device and App.

---

#### Requirements and Downloads needed : 
* **Windows OS**  
* **Download Eclipse Luna IDE** from [here](http://www.eclipse.org/downloads/packages/eclipse-standard-44/lunar)  
* **Donwload JDK 8** from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)  
* **Download Maven** from [here](https://maven.apache.org/download.cgi)  
* **Download and install Appium** from [here](https://appium.io/)  
* **Download and install PDAnet** for Desktop from [here](http://pdanet.co/a/) and PDAnet in Device from Google Play Store.
* **Android SDK** from [here](https://developer.android.com/studio/index.html) 
* **actiTIME Application** from [here](https://www.actitime.com/download.php) 

---

#### Let's Get Started : 
**Download the project from:**  
**https://github.com/AnujDasari/ActiTimeProject**

---

#### Pre-requisites[One time configuration] : 
1. Set JAVA_HOME, M2_HOME and ANDROID_HOME Environment Variables.
![set_env_variables](https://cloud.githubusercontent.com/assets/18676770/23308633/c91470b6-fad1-11e6-870e-797686ca1075.png)  

2. Add the above set variables to PATH System Variable.
![set_path_variable](https://cloud.githubusercontent.com/assets/18676770/23308705/0fe0ae1a-fad2-11e6-9409-d5e1de8f3e4d.png)  

3. Verify that appium in installed successfully in `C:\Program Files (x86)`
![image](https://cloud.githubusercontent.com/assets/18676770/23616459/cfd0e426-02af-11e7-86ba-e4ddfeaa24b9.png)  

4. Import the downloaded project as an existing maven project.
![import_project_into_eclipse](https://cloud.githubusercontent.com/assets/18676770/23309097/668334ee-fad3-11e6-85db-b5fcf3273691.png)

---

#### Setting the Test Scripts to be run and Test Data to be used:
1. Set the Test data to be used for the Test Scripts in TestData.xls  
![image](https://cloud.githubusercontent.com/assets/24987300/23465835/75b6320a-febf-11e6-9cf0-775f10220e4d.png)

2. Set the Test Scripts to be run using XMLFlag.xls:
![image](https://cloud.githubusercontent.com/assets/24987300/23465987/d6dd0f86-febf-11e6-8f27-c6442d603e3c.png)

---

#### To run project in Desktop
1. Open cmd prompt, navigate to path of the project and type `mvn compile`.
![compile_project](https://cloud.githubusercontent.com/assets/18676770/23309453/ba0c2bec-fad4-11e6-97f7-c2131af7ce99.png)
2. After the project is compiled, type the command `mvn test -DrunOn=standalone -DplatformType=desktop -DbrowserName=chrome`.
![image](https://cloud.githubusercontent.com/assets/18676770/23830000/97aa3e60-0725-11e7-9cc8-0c394df9e8be.png)  
3. View the report under `./Resources/Reports`.
![image](https://cloud.githubusercontent.com/assets/18676770/23830024/775e6bf8-0726-11e7-8f57-f8b9d4b80236.png)

---

#### To run project in Device
1. Connect Device to PC/laptop. Wait till PDAnet on the PC/laptop installs the neccesary drivers for the connected Android Device; Enable USB Debugging on the Device.
2. Open cmd prompt, and type `adb devices`. Verify that device name is displayed.
![device_adb_cmd](https://cloud.githubusercontent.com/assets/18676770/23313838/5d43e592-fae5-11e6-89d2-8fd5c73ac0a7.png)
3. Open cmd prompt, navigate to path of the project and type `mvn compile`.
![compile_project](https://cloud.githubusercontent.com/assets/18676770/23309453/ba0c2bec-fad4-11e6-97f7-c2131af7ce99.png)
4. After the project is compiled, type the command `mvn test -DrunOn=standalone -DplatformType=device`.
![image](https://cloud.githubusercontent.com/assets/18676770/23830044/ec533b6e-0726-11e7-91c2-aa42233929b4.png)
5. View the report under `./Resources/Reports`.
![image](https://cloud.githubusercontent.com/assets/18676770/23830084/0250039c-0728-11e7-9eb7-e0c98fd80a77.png)

---

#### To run the project on Grid
1. The framework is designed to run scripts on desktop browsers using grid. Maximum of 3 nodes can be configured.
2. Steps to configure a hub:  
 a. Navigate to path where selenium server standalone jar is present.  
 b. Open cmd prompt.  
 c. Type command:  
 `java -jar <selenium server standalone> -role hub`
 ![image](https://cloud.githubusercontent.com/assets/18676770/23830126/117455fc-0729-11e7-97a6-d8c6cb25d5bf.png)  
3. Steps to configure a node to the hub:    
 a. Navigate to path where selenium server standalone jar is present.  
 b. Open cmd prompt.  
 c. To create a node to run scripts on Firefox browser, type command:  
 `java -jar <selenium server standalone> -role node -role node -nodeConfig Firefox-Node.json`  
 d. To create a node to run scripts on Chrome browser, type command:  
 `java -jar selenium-server-standalone-2.53.0.jar -role node -nodeConfig Chrome-Node.json`  
 e. To create a node to run scripts on Internet Explorer browser, type command:  
 `java -jar selenium-server-standalone-2.53.0.jar -role node -nodeConfig InternetExplorer-Node.json`  
4. After the hub and nodes are configured, open a new command prompt and type:
 `mvn test -DrunOn=grid -DplatformType=desktop`  
5. View the report under `./Resources/Reports`.
![image](https://cloud.githubusercontent.com/assets/18676770/23830214/63b664f2-072b-11e7-8f27-9705ef23ff71.png)

---
  

