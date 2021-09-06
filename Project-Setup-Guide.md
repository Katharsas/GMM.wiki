**This is the new guide for all versions since to 0.5.4 !**

<br/>
<h3>1. VCS Setup</h3>
<p>
The Project is distributed via Git and hosted by GitHub.<br/>
=> GitHub Homepage: <a href="https://github.com/">https://github.com/</a>
</p>
<p>
I recommend using the official GitHub Client for Windows or Mac, which can be found on the GitHub Homepage. Download and install it. You may also need to create a GitHub account during installation.

To clone the repository to your local GitHub client, just open the projects <a href="https://github.com/Katharsas/GMM">URL</a> and drag and drop the URL from your browser into the GitHub client. This will download the project into a folder based on your client configuration.<br/>
</p>

<h3>2. Prerequisites</h3>
<p>
To run the application you must have Java 12 JDK (or up to 15) installed, which can be downloaded for example <a href="https://adoptopenjdk.net/archive.html?variant=openjdk12&jvmVariant=hotspot">at AdoptOpenJDK</a>. You will also need to install a recent version of <a href="https://nodejs.org">NodeJS</a> and NPM (on windows, the Nodejs installer should come with NPM).
</p>

<h3>3. Build</h3>
<p>
This project uses <a href="https://gradle.org/">Gradle</a> as a build tool. The project files include the Gradle Wrapper, which allows you to run the build without manually installing Gradle.
</p>  

- To be able to login once the application is started, you first need to do a simple configuration change to allow creation of a default user account on startup. Inside the project folder, navigate to `src/main/resources`, open the file `default.properties` and edit it so that `default.user` is set to `true`.

- Then navigate to the project folder and use a shell to execute `gradlew buildFrontend` to build the frontend code and after it has finished, `gradlew appRun` to build the backend code, start an embedded Java server and deploy the webapp to the server. On windows, use `gradlew.bat` instead of `gradlew`.

  - For both commands you should see the console logging output from gradle and gulp while the project is getting built/run. When doing this for the first time, this may take several minutes. After the build has successfully completed, you should see the logs from the embedded tomcat server starting up and initializing the project servlet.</p>

- Now open your browser and type <b>localhost:8080/GMM</b> in the browsers adress bar.
You should then see the applications login screen. Use the default user account with name "admin" and password "admin" to login.