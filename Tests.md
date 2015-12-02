In **mvp-sandbox** we intently added tests to cover Presenter and Model layers (via unit testing), also we have added instrumentation tests to test overall functionality.

Currently there are tests covering *Users* and *Repos* features which are located in [test](https://github.com/ragnor-rs/mvp-sandbox/tree/develop/app/src/test) and [androidTest](https://github.com/ragnor-rs/mvp-sandbox/tree/develop/app/src/androidTest) folders.

To work on unit or instrumentation tests in Android Studio switch the Test Artifact in the Build Variants view. Good explanation how to do this you can find [here](https://github.com/mutexkid/android-studio-robolectric-example).

Also you can use these gradle commands:
* To run unit tests - `gradlew test`
* To run instrumentation tests - `gradlew connectedCheck`

To read more about tests you can use these links: [1](http://www.vogella.com/tutorials/AndroidTesting/article.html), [2](http://developer.android.com/training/testing.html)

