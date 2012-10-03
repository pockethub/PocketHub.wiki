The GitHub Android app can be build by a simple running of `mvn clean install` from the repository's root directory but you may also want to build/launch the projects and this page outlines the extra steps required to do so.

  * Import the `app` folder as a Android project.  The `.project` included will cause it to have the name `com.github.mobile`.
  * Create a `libs` folder at the root of the imported project.
  * Copy the following JAR files to the newly created `libs` folder:
    * [gson 2.1](http://search.maven.org/remotecontent?filepath=com/google/code/gson/gson/2.1/gson-2.1.jar)
    * [guice 3.0](http://search.maven.org/remotecontent?filepath=com/google/inject/guice/3.0/guice-3.0-no_aop.jar)
    * [guice-assistedinject 3.0](http://search.maven.org/remotecontent?filepath=com/google/inject/extensions/guice-assistedinject/3.0/guice-assistedinject-3.0.jar)
    * [http-request 3.0](http://search.maven.org/remotecontent?filepath=com/github/kevinsawicki/http-request/3.0/http-request-3.0.jar)
    * [javax.inject 1](http://search.maven.org/remotecontent?filepath=javax/inject/javax.inject/1/javax.inject-1.jar)
    * [junit 4.8.2](http://search.maven.org/remotecontent?filepath=junit/junit/4.8.2/junit-4.8.2.jar)
    * [GitHub Java API 2.1.0](http://search.maven.org/remotecontent?filepath=org/eclipse/mylyn/github/org.eclipse.egit.github.core/2.1.0/org.eclipse.egit.github.core-2.1.0.jar)
    * [roboguice 2.0](http://search.maven.org/remotecontent?filepath=org/roboguice/roboguice/2.0/roboguice-2.0.jar)
    * [roboguice-sherlock 1.4](http://search.maven.org/remotecontent?filepath=com/github/rtyley/roboguice-sherlock/1.4/roboguice-sherlock-1.4.jar)
  * Clone the [Android-ViewPagerIndicator](https://github.com/jakewharton/android-viewpagerindicator) repository
    * Checkout tag `2.3.1`
    * Import the `library` folder as an Android project named `com.viewpagerindicator`
  * Clone the [ActionBarSherlock](https://github.com/JakeWharton/ActionBarSherlock) repository
    * Checkout tag `4.1.0`
    * Import the `library` folder as an Android project named `ActionBarSherlock`
  * Clone the [wishlist](https://github.com/kevinsawicki/wishlist) repository
    * Checkout tag `0.4`
    * Import the `lib` folder as an Android project named `wishlist`

  * Update the `android.library.reference.*` paths in the `app/project.properties` file.  **Note:** this is only required if the relative paths are different than the default values which is dependent on where you've cloned the library repositories relative to the GitHub Android repository.

The `com.github.mobile` project should now build and be launchable and with no error markers.  If you still see error markers try running the `Project > Clean...` menu and/or restart Eclipse.