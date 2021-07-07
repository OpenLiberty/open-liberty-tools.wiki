#### 21.0.0.6
| Symptom | Workaround |
| ------- | ---------- |
| When using WDT to create a container using Docker 3.3.2 or above, Docker exposes the ports in a way WDT does not currently support. Creating and interacting with a server in the Servers view may produce errors due to this - e.g. `The connection failed. If the server is started and the security credentials are correct, check the server logs for other problems`. We are working on fixing this. | To workaround this issue, please either use `docker run` to start your container rather than WDT, or downgrade to a version of Docker prior to 3.3.2. |

#### 21.0.0.3
| Symptom | Workaround |
| ------- | ---------- |
| When creating or importing a project which uses the [Liberty Gradle plugin](https://github.com/OpenLiberty/ci.gradle) version 3.x, no prompt appears to create a runtime and server for the project. | This can be worked around by manually specifying the location of the server.xml in the build.gradle file which is detailed in [this issue.](https://github.com/OpenLiberty/open-liberty-tools/issues/419) | 
| When generating a web service into an OSGi app and completing the wizard, a dialog appears saying that the app hasn't started successfully. At this point, the liberty server logs report: `The application JWS_OSGi_BU.app could not be started as it could not be found at location JWS_OSGi_BU.app.eba.` | Clicking "Finish" again deploys the app and the wizard completes successfully. |
| When creating and deploying a web service client using the Generate Web Service wizard, Eclipse may wrongly report that the generated client has validation errors and may not deploy correctly. | In this case, try clicking OK to continue with the deployment. Once the wizard has completed, check for error markers on the web service client project. |
| Installing the Liberty Developer Tools on 2020-09 eclipse using openjdk jdk-11.0.10+9 we have seen a "Do you trust these certificates?" screen pop up for "IBM Canada Limited; Digital ID class 3 - Java Object Signing; IBM Canada Limited" | Either use Eclipse 2020-12 or later, or run 2020-09 with the VM bundled with 2020-12 (or later) in, for example, plugins/org.eclipse.justj.openjdk.hotspot.<br>jre.full.win32.x86_64_15.0.1.v20201027-0507 (this will vary depending on your platform). This should be specified on the -vm parameter in the eclipse.ini.  If you are unable to do this you can accept the certificate. |

- Aesthetic inconsistencies present in some wizards when using dark mode
