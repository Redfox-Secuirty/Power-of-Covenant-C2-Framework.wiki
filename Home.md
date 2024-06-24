In the ever-evolving world of cybersecurity, staying one step ahead of malicious actors is crucial. Command and control (C2) frameworks play a vital role in post-exploitation activities, allowing security professionals to execute payloads on compromised hosts and gain control over the target network. One such framework that has gained significant attention is Covenant. In this comprehensive guide, we will explore the power of the Covenant C2 framework, from installation to executing advanced tasks, enabling security experts to bolster their defensive strategies.

# **Section 1: Getting Started with Covenant**
 
Before we delve into the functionalities of Covenant, let’s start by understanding how to install and set up this powerful C2 framework.
 
**Step 1: Installation** 

To begin, ensure that you have a host machine capable of running Covenant. While a Windows 10 workstation is suitable, any recent Windows Server OS or Linux distribution supporting .NET Core will suffice. The following applications must be installed on the host machine: 

> * [Git](https://git-scm.com/)

> * [.Net Core](https://dotnet.microsoft.com/en-us/download)

Once the prerequisites are in place, proceed with the installation process: 

1. Clone the Covenant project repository using the following command: 

`git clone --recurse-submodules https://github.com/cobbr/Covenant` 

![image](https://github.com/Redfox-Secuirty/Power-of-Covenant-C2-Framework/assets/173128884/e0fe48b1-c07d-4218-a753-0b25ffc0b752)

`Figure 1: Downloading repository`

Note: Before installing Covenant, we need to set defender Exclusions or Turn off windows defender. Here am adding exclusion to Covenant folder.

![image](https://github.com/Redfox-Secuirty/Power-of-Covenant-C2-Framework/assets/173128884/2b3fc841-c244-47c8-b6a6-0d39a08bc81b)

`Figure 2: Adding Exclusions in defender`

2. Navigate to the Covenant directory: 

`cd Covenant/Covenant` 

![image](https://github.com/Redfox-Secuirty/Power-of-Covenant-C2-Framework/assets/173128884/84ddab20-d52b-4d48-b803-68672d5b6936)

`Figure 3: cd Covenant/Covenant`

 3. Build the application:

`dotnet build`  

![image](https://github.com/Redfox-Secuirty/Power-of-Covenant-C2-Framework/assets/173128884/740d228b-a407-4c7a-899e-d4d9cc2e4825)

`Figure 4: Building Application`

 4. Run Covenant: 

`dotnet run` 

![image](https://github.com/Redfox-Secuirty/Power-of-Covenant-C2-Framework/assets/173128884/854a77c1-c973-48f7-af43-7dca4c42b8e5)

`Figure 5: Running Covenant`

Alternatively, you can run Covenant in a Docker container for added convenience. 

**Step 2: Creating an Account**
 
With Covenant up and running, access the Covenant application interface on its default web port of 7443. You will be prompted to set up a user account upon initial access. Follow the registration process, and once completed, you will be redirected to the User Management page, where you can explore the various capabilities of Covenant. 

![image](https://github.com/Redfox-Secuirty/Power-of-Covenant-C2-Framework/assets/173128884/5fdf18b3-cc01-4228-aeae-5a78052789d1)

`Figure 6: Dashboard`

## **Section 2: Configuring Covenant Listeners**
 
Listeners lie at the core of Covenant’s communication infrastructure, enabling the framework to interact with the compromised hosts, known as “grunts.” In this section, we will explore how to configure listeners in Covenant.
 
**Step 1: Listener Configuration**
 
By default, Covenant does not provide any pre-configured listeners. To set up a listener, follow these steps:
 
1. Click on the “Listeners” option in the left menu to open the Listener page. 

2. Click the “Create” button to initiate the creation of a new listener.
 
3 On the Create HTTP Listener page, update the following values: 

> * **Name:** Modify the default name to something more readable if desired. 

> * **BindAddress and ConnectAddress:** Specify an address reachable by the grunts. 

> * **Use SSL:** If using SSL, provide the SSL certificate file and password. 

4. Once the configuration is complete, click the “Create” button to create and enable the listener. 

![image](https://github.com/Redfox-Secuirty/Power-of-Covenant-C2-Framework/assets/173128884/beba82ef-792e-491f-90cc-e234cb603bbb)

`Figure 7: Creating Listener`

## **Section 3: Creating Launchers in Covenant**
 
Launchers serve to transform remote hosts into grunts and establish a connection with the Covenant application. In this section, we will explore the process of creating and executing launchers in Covenant.
 
**Step 1: Choosing a Launcher Type**
 
Covenant offers various launcher types, each catering to different scenarios. For our first launcher, let’s select the Binary launcher, which generates custom binaries. Follow these steps:
 
5. From the User Management page, click on “Launchers” in the left menu. 

6. Select the “Binary” launcher from the list of available types. 

![image](https://github.com/Redfox-Secuirty/Power-of-Covenant-C2-Framework/assets/173128884/ed33ffca-b7da-4d89-94b2-4523a15d46ce)

`Figure 8: Creating Launcher`

Step 2: Launcher Configuration
 
You will be presented with a configuration page upon selecting the Binary launcher. Configure the launcher by providing the following information: 

> * **Listener:** Choose the HTTP listener created earlier. 

> * **Template:** Opt for the pre-configured template “GruntHTTP.” 

> * **Delay and Jitter:** These settings control the frequency of communication between the grunt and Covenant. The default values are suitable for most scenarios. 

> * **ConnectAttempts and KillDate:** These settings determine the duration of communication attempts. The default values can be retained.

![image](https://github.com/Redfox-Secuirty/Power-of-Covenant-C2-Framework/assets/173128884/284eaaa5-7098-418b-96cb-c6749794a0c0)

`Figure 9: Creating Binary Launcher`

Once the configuration is complete, click the “Generate” button to create the launcher. Save the generated launcher payload by clicking “Download” and then “Save File.” 

Note: Make sure to disable Windows Defender before downloading the Launcher.

**Step 3: Executing the Launcher** 

Copy the saved launcher file to the desired host and execute it. Once executed, the newly registered grunt will appear on the Covenant dashboard, ready for further assignments. 

![image](https://github.com/Redfox-Secuirty/Power-of-Covenant-C2-Framework/assets/173128884/0697a891-177c-49c5-bc21-5187bbf927f0)

`Figure 10: New Grunt`

### **Section 4: Task Assignment in Covenant**
 
With grunts registered and connected to the Covenant application, it’s time to assign tasks and leverage the full potential of this C2 framework. In this section, we will explore how to assign tasks to grunts in Covenant. 

**Step 1: Accessing Grunt Details**
 
From the User Management page, navigate to “Grunts” and open the grunt you wish to assign tasks. The “Info” tab details the grunt’s connection status and functionality. 

![image](https://github.com/Redfox-Secuirty/Power-of-Covenant-C2-Framework/assets/173128884/04a0a9df-4037-4236-b195-08ab48dc8873)

`Figure 11: Grunt Info tab`

**Step 2: Assigning Tasks**
 
To assign a task to the grunt, click the “Task” tab. Covenant offers a wide range of functions, each serving a specific purpose. Let’s explore a few examples: 

![image](https://github.com/Redfox-Secuirty/Power-of-Covenant-C2-Framework/assets/173128884/06acb84e-2eac-4f4f-b7a6-eb2a38523726)

`Figure 12: Assigning Task`

Example 1: Taking a Screenshot
 
Suppose you need the grunt to screenshot the active user’s desktop. Follow these steps: 

7. From the Task dropdown, select “Screenshot.” 

8. Click the “Task” button to execute the screenshot task on the grunt. 

![image](https://github.com/Redfox-Secuirty/Power-of-Covenant-C2-Framework/assets/173128884/adfbfaef-cc9e-429b-9239-bffcc92a7a1e)

`Figure 13: Creating grunt task`

Once the task is completed, the updated task status and output will be visible. In this case, the output will be the captured screenshot. 

![image](https://github.com/Redfox-Secuirty/Power-of-Covenant-C2-Framework/assets/173128884/2e2f14de-fb45-4fe3-838f-3411d7ecc99b)

`Figure 14: Screenshot`

**Example 2: Running Mimikatz**
 
Mimikatz is a powerful tool for extracting credentials and performing various post-exploitation activities. Let’s assign a Mimikatz task to the grunt: 

9. Navigate back to the Tasks tab of the grunt’s details page. 

10. Select “Mimikatz” from the Task dropdown. 

Mimikatz tasks offer customizable input parameters. By default, Covenant pre-populates the “Command” input parameter with the sekurlsa::logonPasswords command, which uncovers passwords stored in memory. Here we are using Mimikatz’s “lsadump::sam” command to dump all the sam hashes.

![image](https://github.com/Redfox-Secuirty/Power-of-Covenant-C2-Framework/assets/173128884/60489e9c-af5e-4b46-bc4e-6019f40ca88c)

`Figure 15: Running Mimikatz`

![image](https://github.com/Redfox-Secuirty/Power-of-Covenant-C2-Framework/assets/173128884/3c469736-e7e9-44e4-ba4b-eb73946dc4d0)

`Figure 16: Sam Hashes`

**Step 3: Task History and Output**
 
Covenant maintains a comprehensive task history, allowing you to review and analyze past executions. Access the Taskings page from the User Management menu to view the history. Clicking on a specific task will provide access to its parameters and full output. Additionally, Covenant saves relevant task output elements on the Data page, including credentials, indicators, downloaded artifacts, and screenshots. 

![image](https://github.com/Redfox-Secuirty/Power-of-Covenant-C2-Framework/assets/173128884/fb9f051e-1f7c-4d13-8c0a-fb439944a326)

`Figure 17: Taskings`

![image](https://github.com/Redfox-Secuirty/Power-of-Covenant-C2-Framework/assets/173128884/da48bb78-c4fc-4947-9a53-a3e6815cf4f3)

`Figure 18: Data`

**Section 5: Downloading Files with Covenant**
 
Covenant allows downloading files from compromised hosts, providing security professionals with valuable insights and evidence. In this section, we will explore how to download files using Covenant. 

**Step 1: File Download Task**
 
Suppose you discover a file named MySecretDocument.txt on a compromised host and want to obtain a copy for analysis. Follow these steps:
 
11. Navigate to the Grunt’s Tasks tab.
 
12. Select the “Download” task from the dropdown menu. 

Specify the relevant details, such as the file path and destination. When executed, Covenant will retrieve a copy of the file and make it available on the Downloads tab for further analysis. 

![image](https://github.com/Redfox-Secuirty/Power-of-Covenant-C2-Framework/assets/173128884/7d7e52b5-1363-45fa-b55a-251e393e5414)

`Figure 19: Downloading file`

### **Section 6: Covenant’s Potential and Future**
 
Covenant’s capabilities extend beyond the examples covered in this guide. With an active open-source community, Covenant continues to evolve, offering an expanding list of tasks and functionalities. As a security professional, leveraging Covenant can significantly enhance your defensive strategies and aid in understanding adversary techniques. By utilizing Covenant’s dynamic and adaptable nature, you can stay one step ahead of malicious actors and protect your network effectively.
 
In conclusion, Covenant is a powerful and versatile C2 framework, offering many post-exploitation possibilities. As you explore its functionalities and delve deeper into its potential, you’ll discover the true power of Covenant in bolstering your cybersecurity defenses. 

[Redfox Security ](https://redfoxsec.com/) is a diverse network of expert security consultants with a global mindset and a collaborative culture. If you are looking to improve your organization’s security posture, [contact us](https://redfoxsec.com/contact-us-2/) today to discuss your security testing needs. Our team of security professionals can help you [identify vulnerabilities and weaknesses in your systems, and provide recommendations to remediate them.](https://redfoxsec.com/services/) 

“Join us on our journey of growth and development by signing up for our comprehensive [Courses](https://academy.redfoxsec.com/).