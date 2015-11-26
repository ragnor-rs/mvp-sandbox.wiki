In **mvp-sandbox** we intently added tests to cover Presenter and Model layer, also we have added instrumentation tests to test overall functionality.

Currently there are tests covering *User* feature. There are two test flavors which are located in [test](https://github.com/ragnor-rs/mvp-sandbox/tree/develop/app/src/test) and [androidTest](https://github.com/ragnor-rs/mvp-sandbox/tree/develop/app/src/androidTest) folders.

To work on unit or instrumentation test, switch the Test Artifact in the Build Variants view. Good explanation how to do it you can find [here](https://github.com/mutexkid/android-studio-robolectric-example).

Also you can use these gradle commands:
* To run unit tests - `gradlew test`
* To run instrumentation tests - `gradlew connectedCheck`

To read more about unit tests you can use these links: [1](http://www.vogella.com/tutorials/AndroidTesting/article.html), [2](http://developer.android.com/training/testing.html)


