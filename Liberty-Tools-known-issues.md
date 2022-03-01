#### 21.0.0.9
| Symptom | Workaround |
| ------- | ---------- |
| When using WDT to start a Liberty container using Java 11+ in debug mode, the process will hang indefinitely and the debugger will not correctly attach itself to the runtime. | To workaround this issue, add `-e WLP_DEBUG_REMOTE=y` to the `docker run` command. Issue raised [here](https://github.com/OpenLiberty/open-liberty-tools/issues/436). |
| When using the Docker Tooling perspective to pull an image, you may encounter the following error: `org.mandas.docker.client.exceptions.DockerException: java.io.IOException: Cannot run program "docker-credential-desktop": error=2, No such file or directory`. | To workaround this issue, use `docker pull` manually to pull down the image you need rather than using the tooling. Issue raised [here](https://github.com/OpenLiberty/open-liberty-tools/issues/437).|

#### 21.0.0.3
| Symptom | Workaround |
| ------- | ---------- |
| When creating or importing a project which uses the [Liberty Gradle plugin](https://github.com/OpenLiberty/ci.gradle) version 3.x, no prompt appears to create a runtime and server for the project. | This can be worked around by manually specifying the location of the server.xml in the build.gradle file which is detailed in [this issue.](https://github.com/OpenLiberty/open-liberty-tools/issues/419) | 
| When generating a web service into an OSGi app and completing the wizard, a dialog appears saying that the app hasn't started successfully. At this point, the liberty server logs report: `The application JWS_OSGi_BU.app could not be started as it could not be found at location JWS_OSGi_BU.app.eba.` | Clicking "Finish" again deploys the app and the wizard completes successfully. |
| When creating and deploying a web service client using the Generate Web Service wizard, Eclipse may wrongly report that the generated client has validation errors and may not deploy correctly. | In this case, try clicking OK to continue with the deployment. Once the wizard has completed, check for error markers on the web service client project. |
| Installing the Liberty Developer Tools on 2020-09 eclipse using openjdk jdk-11.0.10+9 we have seen a "Do you trust these certificates?" screen pop up for "IBM Canada Limited; Digital ID class 3 - Java Object Signing; IBM Canada Limited" | Either use Eclipse 2020-12 or later, or run 2020-09 with the VM bundled with 2020-12 (or later) in, for example, plugins/org.eclipse.justj.openjdk.hotspot.<br>jre.full.win32.x86_64_15.0.1.v20201027-0507 (this will vary depending on your platform). This should be specified on the -vm parameter in the eclipse.ini.  If you are unable to do this you can accept the certificate. |

- Aesthetic inconsistencies present in some wizards when using dark mode

#### 20.0.0.6
| Symptom | Workaround |
| ------- | ---------- |
| IBM WebSphere Developer Tools for WAS 9.0.5 fails installing on STS version 4.7.2 due to the configured `Available Software Sites` (`Help>Install New Software>Manage>Available Software sites`) on STS only listing `Latest Eclipse Release`.  The Eclipse upon which STS is based (Eclipse 20-06) lists the download location for Eclipse 20-06 rather than latest which contains the applicable levels of the prerequisite software. | In `Help>Install New Software>Manage>Available Software` add an entry `Name=20-06,Location=http://download.eclipse.org/releases/2020-06` and un-tick `Latest Eclipse Release` (A customer has noted that they also needed to un-tick 'Contact All update sites during Install ...' in order for the install to work but we have not been able to reproduce this requirement)|

