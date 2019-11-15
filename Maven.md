Download Maven from the default [mirror](https://maven.apache.org/download.cgi). Choose the Binary zip archive for Windows.

[Apache Maven 3.6.2](https://maven.apache.org/download.cgi)

For those more comfortable on the command line, it may be obtained as follows.

```bash
wget http://www.trieuvan.com/apache/maven/maven-3/3.6.2/binaries/apache-maven-3.6.2-bin.zip
```

Extract the contents of the archive to a location on your path. For those unfamiliar with the process, use Windows File Explorer and navigate to `%USERPROFILE%` (just past it into the address bar).

![User Profile](images/userprofile.png)

You should end up with an `apache-maven-3.6.2` folder under your user profile.

Use the Edit system environment variable applet to update your path to include Maven.

![Edit Environment](images/env.png)

You can achieve the same effect by invoking `SETX` on the command line, e.g.

```bash
SETX PATH = %PATH%;%USERPROFILE%\apache-maven-3.6.2\bin
```

Confirm that Maven is ready to go by invoking it with the version switch. You should receive an output similar to the following.

```bash
mvn --version
Apache Maven 3.6.0 (97c98ec64a1fdfee7767ce5ffb20918da4f719f3; 2018-10-24T13:41:47-05:00)
Maven home: C:\Users\you\apache-maven-3.6.2\bin\..
Java version: 1.8.0_192, vendor: Azul Systems, Inc., runtime: C:\Program Files\Zulu\zulu-8\jre
Default locale: en_US, platform encoding: Cp1252
OS name: "windows 10", version: "10.0", arch: "amd64", family: "windows"
```
