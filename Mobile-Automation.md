Appium support

Cinnamon provides Appium support out of the box for Android and iOs devices and emulators.

To be able to run a test on an Android emulator:
Prerequisites:
* android emulator is running on the target machine
* appium server is running on the target machine

User needs to add a dependecy into the pom.xml in the test suite:

       `<dependency>
            <groupId>io.magentys</groupId>
            <artifactId>cinnamon-vendor-support</artifactId>
            <version>${cinnamon.version}</version>
        </dependency>

        <dependency>
            <groupId>io.magentys</groupId>
            <artifactId>cinnamon-vendor-perfecto</artifactId>
            <version>${cinnamon.version}</version>
        </dependency>`

User needs to add a profile into the webdriver.conf file. It should look like:

  `appium-android {
    automationName: Appium
    platformVersion: 8.0
    deviceName: emulator-5554
    browserName : chrome
    appiumVersion: 1.6.5
    platformName: Android
    browserType: Android
    driverExtras:  { "args": ["--no-first-run"] }
  }`

After this user has to run the tests with newly added profil:
`mvn clean install -Denv=default -DbrowserProfile=appium-android`