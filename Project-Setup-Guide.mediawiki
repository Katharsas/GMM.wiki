**This is the new guide for all version since to 0.5.4 !**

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
To run the application you must have Java 9 JDK (or higher) installed, which can be downloaded for example <a href="http://www.oracle.com/technetwork/java/javase/downloads/jdk9-downloads-3848520.html">at Oracle</a>. You will also need to install a recent version of <a href="https://nodejs.org">NodeJS</a> and NPM (on windows, the Nodejs installer should come with NPM).
</p>

<h3>3. Build</h3>
<p>
This project uses <a href="https://gradle.org/">Gradle</a> as a build tool. The project files include the Gradle Wrapper, which allows you to run the build without manually installing Gradle.
</p>  

> Since Version 0.5.0 an additional step is necessary:  
> Inside the project folder, navigate to `src/main/resources`, open the file `default.properties` and edit it so that `default.user` is set to `true`. This will cause the default user to be created, so you can successfully login once the server has started.


Navigate into the project folder and use a shell to execute `gradlew gulp_build` to build the frontend code and, after it has finished, `gradlew appRun` to build the backend code, start an embedded Java server and deploy the webapp to the server. On windows, use `gradlew.bat` instead of `gradlew`.
 

> For both commands you should see the console logging output from gradle and gulp while the project is getting built/run. When doing this for the first time, this may take several minutes.  
> After the build has successfully completed, you should see the logs from the embedded tomcat server starting up and initializing the project servlet.

Now open your browser and type <b>localhost:8080/GMM</b> in the browsers adress bar.
You should then see the applications login screen. Use the default user account with name "admin" and password "admin" to login.
</p>