<br/>
<h3>1. VCS Setup</h3>
<p>
The Project is distributed via Git and hosted by GitHub.<br/>
=> GitHub Homepage: <a href="https://github.com/">https://github.com/</a>
</p>
<p>
I recommend using the official GitHub Client for Windows or Mac, which can be found on the GitHub Homepage. Download and install it. You may also need to create a GitHub account during installation. When installed, go to the clients options and set the directory for your local GitHub projects as you like:

<img src="https://www.dropbox.com/s/yvpec85p6bvvrx0/GitHub_Tutorial.PNG?dl=1"><br/><br/>

To clone the repository to your local GitHub client, just open the projects <a href="https://github.com/Katharsas/GMM">URL</a> and drag and drop the URL from your browser into the GitHub client:<br/>

<img src="https://www.dropbox.com/s/mpy6sohd78xd582/GitHub_Tutorial_2.PNG?dl=1"><br/><br/>

To commit changes, you need a GitHub account. Ask the project owner (me) for getting permission to commit changes.
</p>


<br/>
<h3>2. IDE Setup</h3>
<p>
As this project is an Apache Maven web application written in Java, your IDE should support Maven.
I recommend using the Eclipse IDE for Java EE Developers, which can be found at
<a href="https://www.eclipse.org/downloads/">www.eclipse.org/downloads/</a>. It includes maven integration via m2e by default.
</p>
<p>
To import the project into Eclipse, choose:<b>
File -> Import -> Maven -> Existing Maven Projects -> Next</b>
</p>
<p>
Select the folder of your local git project repository that you created in the SCM Setup. If you used the GitHub official client, the path to the project folder can be found in the clients options. Make sure the pom.xml of the project is selected and hit <b>Finish</b>. The project should now appear in your project explorer.
</p>
<p>
If Eclipse treats your project as a Git project, you should also disable this as you already use the GitHub client and don't need the clients functionality twice: <b>Rightclick</b> on the eclipse project and hit <b>Team -> Disconnect</b>
</p>

<br/>
<h3>3. Run the project</h3>
<p>
Make sure Eclipse (or if you don't use it, Maven) has access to the internet. To test that, you can access the Eclipse Marketplace in Eclipse via <b>Help -> Eclipse Marketplace</b>
</p>

> Since Version 0.5.0 an additional step is necessary:  
> Inside the eclipse project, navigate to `src/main/resources`, open the file `config.properties` and edit it so that `default.user` is set to `true`. This will cause the default user to be created, so you can successfully login (see below).

<p>
<b>Rightclick</b> on the eclipse project and hit <b>Maven -> Update Project...</b><br/> Make sure Offline is NOT selected, but everything else is selected. Then hit <b>OK</b>.
</p>
<p>
<b>Rightclick</b> on the eclipse project and hit <b>Run As -> Maven Build...</b><br/>
Type <b>tomcat7:run</b>, hit <b>Apply</b> and <b>Run</b>:<br/>

<img src="https://www.dropbox.com/s/7jhjygw9z3xu5mo/EclipseMaven_Turtorial.PNG?dl=1"><br/><br/>

You should now see the console logging output from maven and gulp while the project is getting built. When doing this for the first time, this may take several minutes. <br/>
After the build has successfully completed (which will be indicated in the console very clearly) you should see the logs from the embedded tomcat server starting up and initializing the project servlet. <br/><br/>

Now open your browser and type <b>localhost:8080/GMM</b> in the browsers adress bar.
You should then see the applications login screen. Use the default user account with name "admin" and password "admin" to login.
</p>