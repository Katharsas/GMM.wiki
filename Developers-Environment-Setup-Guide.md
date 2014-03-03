<br/>
<h3>1. SCM Setup</h3>
<p>
The Project is distributed via Git and hosted by GitHub.<br/>
=> GitHub Homepage: <a href="https://github.com/">https://github.com/</a>
</p>
<p>
I recommend using the official GitHub Client for Windows or Mac, which can be found on the GitHub Homepage. Download and install it. You may also need to create a GitHub account during installation. When installed, go to the clients options and set the directory for your local GitHub projects as you like:

<img src="https://photos-3.dropbox.com/t/0/AADE7LHBSVe4GEbl4ltV_najIDbn8TGSj9ggtiVPGUfa3g/12/116209318/png/2048x1536/3/1393876800/0/2/GitHub_Tutorial.PNG/iaYeKd1eQ_mjtv90xlEQ4gOHAzOkYd_Z7Fu5tIreKrk"><br/><br/>

To clone the repository to your local GitHub client, just open the projects <a href="https://github.com/Katharsas/GMM">URL</a> and drag and drop the URL from your browser into the GitHub client:<br/>

<img src="https://photos-3.dropbox.com/t/0/AACQCYN0t0FE97E15sVcbQsHejhoSKB6-yfKssIzMttD1w/12/116209318/png/2048x1536/3/1393876800/0/2/GitHub_Tutorial_2.PNG/FMoW-wBUhlQ_kwPsOymJOIWEf3TfCiGHS9_jZjU8NHs"><br/><br/>

To commit changes, you need a GitHub account. Ask the project owner (me) for getting permission to commit changes.
</p>


<br/>
<h3>2. IDE Setup</h3>
<p>
As this project is an Apache Maven web application written in Java, so your IDE should support Maven.
I recommend using the Eclipse IDE for Java EE Developers, which an be found at
<a href="https://www.eclipse.org/downloads/">www.eclipse.org/downloads/</a>. It includes maven integration via m2e by default.
</p>
<p>
To import the project into Eclipse, choose:<b>
File -> Import -> Maven -> Existing Maven Projects -> Next</b>
</p>
<p>
Select the folder of your local git project repository that your created in the SCM Setup. If you used the GitHub official client, the path to the project folder can be found in the clients options. Make sure the pom.xml of the project is selected and hit <b>Finish</b>. The project should now appear in your project explorer.
</p>

<br/>
<h3>3. Run the project</h3>
<p>
Make sure Eclipse has access to the internet. To test that, you can access the Eclipse Marketplace in Eclipse via <b>Help -> Eclipse Marketplace</b>
</p>
<p>
<b>Rightclick</b> on the eclipse project and hit <b>Maven -> Update Project...</b><br/> Make sure Offline is NOT selected, but everything else is selected. Then hit <b>OK</b>.You should do this whenever the pom.xml changes.
</p>
<p>
<b>Rightclick</b> on the eclipse project and hit <b>Run As -> Maven Build...</b><br/>
Type <b>tomcat7:run</b>, hit <b>Apply</b> and <b>Run</b>:<br/>

<img src="https://photos-2.dropbox.com/t/0/AAB1zUMZkRi8AYQ2NWF288ffz0QcDg5XkSZXiFlh-M4qsg/12/116209318/png/1024x768/3/1393880400/0/2/EclipseMaven_Turtorial.PNG/1dPBL-F-Okc6MFNN7ddD6eFqEqPPIM7XpqBRp9hqT9s"><br/><br/>

You should now see the console logging output from the embedded tomcat server starting up and initializing the project servlet.<br/>
Open your browser and type <b>localhost:8080/GMM</b> in the browsers adress bar.
You should now see the applications login screen.
</p>