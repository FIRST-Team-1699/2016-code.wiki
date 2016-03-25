These are just notes on how GRIP was made to work on an x86 co-processor. 

Based off [this](https://github.com/WPIRoboticsProjects/GRIP/wiki/Running-GRIP-on-a-Raspberry-Pi-2).

1. Install Java (download a recent jdk (tested and works on 64-bit, 32 not tested, should work), make a folder in `/home/<username>` called java, extract the .tar.gz there, go into the `jdk<version>_<update>` folder, then `bin`, and find java. This is the location of your java install. While this is not the proper way to install java, it is the quickest and easiest. If you want to try a different way, sure, but make sure that `java -version` returns what you want.)

2. Set JAVA_HOME (Needs to be set. Use `export JAVA_HOME=<path-to-jdk<version>_<update>>`)

Attempting GRIP

1. The GRIP project was pulled from github.

2. After building with `./gradlew :core:run` (check command, should be in readme for GRIP repo), go into `GRIP/core`.

3. Go into `GRIP/core/libs`, there should be two jar files. Look through both files in an archive manager (7zip, WinRAR, or your OS equivalent) and  find the `.so` files (in ntcore.jar, pick the folder that matches your Java install version (amd-64 or x86) (64 or 32 bit respectively) (and find ALL the .so files from opencv<version>-frc)

4. Move all the specified .so files into /home/<username>/vision/grip (`mkdir -p -v /home/<username>/vision/grip` if you haven't already).

5. At this point, it might be a good idea to "deploy" your GRIP project to the co-processor, using the method described in WPI's GRIP on a RasPi tutorial. 

6. Go back to your GRIP repo clone. Go to `GRIP/core/build/libs`. There should be `core-<version>-<random numbers>.jar`. Copy this file to `/home/<username>/vision/grip`. Make everyone's life easier and rename it to `grip.jar`.

7. At this point, your `/home/<username>/vision/grip` folder should have * a bunch of .so files * `grip.jar` * `project.grip`

8. Make a file called start.sh and put in `env LD_LIBRARY_PATH=/home/<username>/vision/grip:$LD_LIBRARY_PATH <path to java>/java -jar /home/<username>/vision/grip/grip.jar /home/<username>/vision/grip/project.grip`

9. Terminal in `/home/<username>/vision/grip`: `chmod +x start.sh`, then `./start.sh`.