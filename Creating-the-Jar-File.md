# Create POStest-2.jar
See [Sourceforge](https://sourceforge.net/p/javapospostest2/wiki/Import%20POSTest2%20into%20your%20IDE/) for details how to create the jar file from scratch with Eclipse, IntelliJ or Netbeans.

However, the description for IntelliJ should be updated:
1. Download the Source Files to your working directory.
2. Open IntelliJ
3. File -> New -> Project from Existing Sources...
4. Navigate to the folder where you extracted the source files, OK.
5. Import project from external model: Maven, Next.
6. Next step, select the JDK, if not selected, Next.
7. Select the Maven project (javaPOS.POStest2.POStest2:1.0), Next - Next - Next - Finish.
8. Build -> Build Project.
9. Click on error line, press Alt-Enter.
10. Select **Set language level to 7 - Diamonds, ARM, multi-catch etc.**
11. File -> Project Structure...
12. On the left side, select Artifacts, add (+) Jar -> From modules with dependencies...
13. Select main class (browse + OK), OK, OK.
14. Build -> Build Artifacts... -> POStest2:jar -> Build

Now you have the jar file in out\artifacts\POStest2_jar.

