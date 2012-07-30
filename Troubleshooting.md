This page contains some known issues people have had setting up OneBusAway and solutions.

### Web app projects not deployable to Tomcat in Eclipse

*Symptom* - The onebusaway-api-webapp, onebusaway-transit-data-federation-webapp, and onebusaway-webapp aren't recognized by Eclipse as web projects, and can't be deployed to Tomcat or other servers from within Eclipse.

*Solution* - Install the Eclipse "Maven Integration for WTP" plugin using "Help->Install New Software" from [this download site] (http://download.jboss.org/jbosstools/updates/m2eclipse-wtp/).

### Tomcat times out when starting up with the OneBusAway webapps
*Symptom* - When starting Tomcat in Eclipse with the OBA webapps, you get an error "Server Tomcat v5.5 Server at localhost was unable to start within X seconds.  If the server requires more time, try increasing the timeout in the server editor."

*Solution* - Increase the startup timeout for Tomcat by double-clicking the Tomcat entry in the Server window, which should open up the Tomcat config window.  Expand the "Timeouts" section, and change the start value to a larger number (e.g., 300 seconds).

### Database lock not released when running OneBusAway webapps or bundle builder

*Symptom* - When starting Tomcat in Eclipse with the OBA webapps, you get an error like "java.sql.SQLException: Database lock acquisition failure: lockFile: org.hsqldb.persist.LockFile@dfeedeec[file =C:\OneBusAway\bundle\org_onebusaway_users.lck, exists=true, locked=false, valid=false, ] method: checkHeartbeat read: 2012-07-25 15:37:58 heartbeat - read: -1031 ms."

*Solution* - This happens when OBA webapps or bundle builder don't cleanly shut down (e.g., if Tomcat times out on startup with a large bundle) and it leaves the database locked.  Stop the Tomcat server and/or the bundle builder, and wait for it to shut down.  Then, go to your bundle directory and delete the *.lck files (org_onebusaway_database.lck, org_onebusaway_users.lck).  Tomcat should start cleanly now.

### Exceptions related to memory when trying to start up Tomcat with the webapps

*Symptom* - When starting up Tomcat, you get memory-related exceptions such as "Caused by: java.lang.OutOfMemoryError: PermGen space".

*Solution* - Tweak your Tomcat VM arguments:
* In Eclipse, do this by double-clicking on the Tomcat entry in the Servers window (Window → Show View → Servers).  This should open up the Tomcat config window.  Click on the "Open launch configuration" link under the General Info tab, then click on the "Arguments" tab.  In the VM arguments window, add the following after the existing arguments:`-Xmx2000m -XX:MaxPermSize=128`.  You can up the memory sizes if you get the same error again.
* In a stand-alone Tomcat instance, do this by changing the `CATALINA_OPTS` environment variable in `bin/setenv.sh` or `bin\setenv.bat`. Refer to the chapter 'Configuring Tomcat' for your version of Tomcat for more information.