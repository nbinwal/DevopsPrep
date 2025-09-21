I have taken the questions from the provided PDF and answered them based on the knowledge from all of your uploaded course materials.

### **Q.1. Your organization is exploring alternative process models to improve the Software Development Life Cycle (SDLC) for cloud-native applications. You have been tasked to analyze these models and suggest improvements. Answer the following questions:**

**A. Compare the different stages of the SDLC in the V-Model with respect to the waterfall model and explain where they differ? [3 Marks]**

The **V-Model** differs from the **Waterfall Model** by explicitly linking each development phase with a corresponding testing phase. While the Waterfall Model is a purely linear process where testing occurs only after the implementation phase, the V-Model's "V" shape represents a direct pairing of verification and validation activities. For instance, requirements analysis (a development stage) in the V-Model is directly tied to acceptance testing (a testing stage), ensuring that test cases are defined early to validate that the final product meets the initial requirements. Similarly, system design is linked to system testing, architectural design to integration testing, and module design to unit testing. This early and continuous testing approach leads to higher quality and earlier bug detection.

**B. Your project manager identifies a significant risk in the early stages of the project. Explain how the Spiral Model addresses risk management and how this would benefit the project. [2 Marks]**

The **Spiral Model** is a risk-driven process model. It addresses risk management by organizing the project into a series of loops, with each loop representing a phase. At the end of each loop, a dedicated **risk analysis** is performed. This allows the project manager to identify, assess, and mitigate major risks early on, before they can cause significant problems. The benefits to the project are twofold: it prevents costly failures in later stages and provides a structured way to manage uncertainty, as the model's iterative nature allows for prototyping and evaluation to reduce risk.

**C. How does the Iterative Model help in accommodating changes or enhancements during the SDLC? [1 Mark]**

The **Iterative Model** helps in accommodating changes by developing the software in repeated cycles. Each iteration produces a new version of the software with additional features or enhancements. This allows new requirements to be incorporated into subsequent cycles, making the model flexible and adaptable to changes throughout the project's life.

-----

### **Q.2. You are working on a project with a team of developers using Git as the Version Control System. Answer the following questions:**

**A. Differentiate between Centralized Version Control System (CVCS) and Distributed Version Control System (DVCS). [2 Marks]**

A **Centralized Version Control System (CVCS)**, like Subversion, relies on a single central server where all developers check out and commit changes. It is a single point of failure and requires an internet connection for most operations. In contrast, a **Distributed Version Control System (DVCS)**, like Git, provides each developer with a complete, local copy of the entire repository, including its full history. This allows for offline work and makes branching and merging easier and more resilient to server failures.

**B. What are the sequence of Git commands you would run to get a project, make a change, and share it with others in a team? [2 Marks]**

1.  **`git clone [URL]`**: This command is used to get the project by creating a local copy of the remote repository.
2.  **`git add [file]`**: This command is used to stage your changes, preparing them for the next commit.
3.  **`git commit -m "[message]"`**: This command records the staged changes to your local repository as a new version.
4.  **`git push`**: This command uploads your committed changes from your local repository to the shared remote repository, making them available to the team.

**C. What is the purpose of `.gitignore` file in a Git project? Give examples of files that should be included in this file. [2 Marks]**

The purpose of a **`.gitignore`** file is to specify which files and directories Git should ignore and not track. This prevents unnecessary or temporary files from being committed to the repository. Examples of files to include in a `.gitignore` file are:

  * Build artifacts (e.g., `target/` directory, `*.class` files).
  * Log files (`*.log`).
  * IDE-specific files (e.g., `.idea/` folder in IntelliJ).
  * Temporary files.

-----

### **Q.3. Your team is migrating a legacy application to a cloud-native architecture. You have a meeting with the team to discuss the benefits of using a containerized approach. Answer the following questions:**

**A. Explain the differences between a Virtual Machine (VM) and a container, focusing on their architecture and resource efficiency. [3 Marks]**

| Aspect | Virtual Machine (VM) | Container |
| :--- | :--- | :--- |
| **Architecture** | A VM runs a full, isolated guest operating system (OS) on a hypervisor. Each VM has its own kernel, libraries, and binaries. | Containers share the host OS kernel and only include the application and its dependencies. |
| **Resource Efficiency** | They are heavy and resource-intensive due to the overhead of a full OS, leading to slow boot times. | They are lightweight and highly efficient, as they don't carry the overhead of an entire OS, resulting in faster boot times and better resource utilization. |
| **Isolation** | Provides strong hardware-level isolation. | Provides process-level isolation. |

**B. Explain the role of a Dockerfile in building a Docker image. [2 Marks]**

A **Dockerfile** is a text file that contains a series of instructions and commands to automatically build a custom Docker image. It acts as a blueprint, defining everything needed to run an application, including the base image, a list of dependencies to install, files to copy into the image, and the command to run when the container starts. Its role is to ensure that the image creation process is consistent and reproducible.

**C. Differentiate between `docker run` and `docker exec` commands by explaining their use cases. [1 Mark]**

The `docker run` command is used to **create and start a new container** from a specified image. Its primary use case is to launch a new, isolated instance of an application. The `docker exec` command, on the other hand, is used to **execute a command inside an already running container**. Its use case is for interacting with a running container, such as debugging or running a shell, without creating a new instance.

-----

### **Q.4. As a DevOps engineer in a movie ticketing organization, you are part of a team migrating from a monolithic architecture to a microservices architecture. With this context, answer the following questions:**

**A. Identify at least 2 key features of the movie ticketing application and discuss how each feature can be implemented in both monolithic and microservices architectures. [2 Marks]**

  * **User Authentication:**
      * **Monolithic:** The user authentication logic would be a tightly integrated module within the single, large application, sharing the same database and code with all other features.
      * **Microservices:** User authentication would be a separate, independent service with its own codebase and database, communicating with other services via APIs.
  * **Ticket Booking:**
      * **Monolithic:** This feature would be part of the main application, handling everything from seat selection to payment processing within a single codebase.
      * **Microservices:** This would be a dedicated **Ticket Booking Service**, responsible only for managing seat availability and reservations, and it would communicate with the User Authentication Service and a separate Payments Service to complete a transaction.

**B. Discuss how Challenge\#1 stated above (the need to handle a massive increase in concurrent users) can be addressed by transitioning to a microservices architecture? [2 Marks]**

A **monolithic architecture** would require scaling the entire application to handle increased user load, which is inefficient. By transitioning to a **microservices architecture**, the organization can address this challenge through **independent scaling**. If only the ticket booking feature is under high demand, the team can scale up only the Ticket Booking Service without affecting the other services, which saves resources and allows for more efficient performance management.

**C. Discuss how Challenge\#2 stated above (difficulty of integrating new technologies) can be addressed by transitioning to a microservices architecture? [2 Marks]**

In a **monolithic architecture**, the entire application is built on a single technology stack, making it difficult to introduce new languages or frameworks. **Microservices** address this by allowing for a **heterogeneous technology stack**. Since each service is independent, the team can choose the best-suited technology for each service. For example, the user authentication service could be built with Python, while the ticket booking service is built with Java, enabling the integration of new technologies without affecting the entire application.

-----

### **Q.5. You are working on a Gradle-based Java project named WordCounterDemo that includes functionality for counting frequency of words of a given document written in App.java and have written unit test cases in AppTest.java using Junit (version 4.13.2). Additionally, you are using SonarQube for static code analysis. With this context, answer the following questions:**

**A. What command would you run to trigger a SonarQube analysis of the project? Describe what happens during this process. [2 Marks]**

The command to trigger a SonarQube analysis for a Gradle project is: **`gradle sonarqube`**. During this process, Gradle builds the project and runs the unit tests. The SonarQube Gradle plugin then analyzes the source code, bytecode, and test results. It sends this data to the SonarQube server, which processes it and generates reports on code quality, potential bugs, code smells, and security vulnerabilities.

**B. Suppose the project depends on an external library like Apache Commons Lang (version 3.12.0). Write the dependency configuration for this library in `build.gradle`. [1 Mark]**

```groovy
dependencies {
    implementation 'org.apache.commons:commons-lang3:3.12.0'
}
```

**C. Gradle supports incremental builds, making it faster for repeated builds. State true or false and justify [1 Mark]**

**True.** Gradle supports incremental builds. It does this by checking the inputs and outputs of each task. If the inputs (e.g., source files, configuration) have not changed since the last build, Gradle will skip the task and use the cached output, resulting in significantly faster subsequent builds.

**D. Explain what happens when you run `gradle testClasses`? Will `main/java` files be compiled? Justify your answer. [2 Marks]**

When you run `gradle testClasses`, the `test` source code (e.g., `AppTest.java`) is compiled into `.class` files. **No, the `main/java` files will not be compiled directly by this task.** The `testClasses` task is specifically designed to prepare the test code for execution. The compilation of the main source code is handled by the `compileJava` task, which is a dependency of the `testClasses` task. Therefore, `compileJava` will run first to compile the main source, and then `testClasses` will run to compile the test code.
