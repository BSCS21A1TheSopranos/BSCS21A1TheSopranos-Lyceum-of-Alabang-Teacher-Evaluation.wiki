## The development of the Lyceum of Alabang Teacher Evaluation System adheres to the principles of 12-Factor Apps to ensure the efficiency, maintainability, and balance of deployment across development and production environments.

### 1.   Codebase: The project will use a single code repository managed through github. The repository will be organized into folders such as source code, config for configurable files, and lib for any third-party libraries.

### 2.   Dependencies: This will be managed through NuGet for C# packages, ensuring that all required libraries and frameworks are versioned and documented.

### 3.   Config: Configuration settings will be stored outside the codebase in the configuration file and environment variables. Sensitive data will be encrypted or stored in a secure, configurable service.

### 4.   Backing Service: The app will rely on external services, including a database for data storage. These backing services will be referenced by configurable connections strings, ensuring flexibility in development and production comments.

### 5.   Build, Release, and Run: 

•   Build – The application will be built using Visual Studio, with automated builds through testing and deployment.

•   Release – Releases will be tagged and deployed in stages., first to testing environments, then to production after verification.

•   Run – The application will run as a self-contained executable on Windows machines, ensuring consistent runtime behavior.  

### 6.   Processes: The app will consist of UI processes and background services. These tasks will be stateless, allowing them to be run in parallel if necessary for better performance.

### 7.   Port binding: They will be accessible through defined ports, ensuring the app remains self-contained and capable of connecting to external services.

### 8.   Concurrency: The application will handle multiple requests by implementing multi-threading. Concurrency will also be considered in database interactions to handle simultaneous access efficiently.

### 9.   Disposability: The application will be designed to start up quickly and handle graceful shutdowns, ensuring that open database connections and background threads are properly closed.

### 10.   Dev/Prod Parity: The development and production environments will be kept as similar as possible.

### 11.   Logs: Logging will be implemented using similar frameworks for storing logs locally or in a centralized location.

### 12.   Admin Processes: Administrative scripts will include database maintenance tasks, data backups, and log management.


