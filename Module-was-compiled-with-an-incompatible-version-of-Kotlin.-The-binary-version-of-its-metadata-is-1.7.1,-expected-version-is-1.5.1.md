1. I got `******/build/.transforms/772a61a2f6186203474e6caea152ab46/transformed/out/jars/classes.jar!/META-INF/******.kotlin_module: Module was compiled with an incompatible version of Kotlin. The binary version of its metadata is 1.7.1, expected version is 1.5.1.` 
......
......
......
when I added a remote library dependency into project

2. I modified the version of `"org.jetbrains.kotlin:kotlin-gradle-plugin"` from 1.7.10 to 1.8.0 and I got `******/build/.transforms/e7c9eef962ba307d1f3c1dacaa184b92/transformed/out/jars/classes.jar!/META-INF/******.kotlin_module: Module was compiled with an incompatible version of Kotlin. The binary version of its metadata is 1.8.0, expected version is 1.5.1.`
......
......
......

3. So I know the binary version of `******.kotlin_module` is assigned by `classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"` and the `expected version` is something else.

4. I modified the version of `"org.jetbrains.kotlin:kotlin-gradle-plugin"` to 1.5.10, but I got `******/.gradle/caches/transforms-3/1cb9a8e36e68e2698731afdf4a0ca1e5/transformed/jetified-kotlin-stdlib-jdk7-1.7.0.jar!/META-INF/kotlin-stdlib-jdk7.kotlin_module: Module was compiled with an incompatible version of Kotlin. The binary version of its metadata is 1.7.1, expected version is 1.5.1.`
......
......
......

6. This means some library are using 1.7.1 and others are using 1.5.1.

7. I deleted the line `classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"` and I got 

`******/.gradle/caches/transforms-3/17356e7d863e4702d4aaa7ef9c71231d/transformed/jetified-kotlin-stdlib-1.7.0.jar!/META-INF/kotlin-stdlib.kotlin_module: Module was compiled with an incompatible version of Kotlin. The binary version of its metadata is 1.7.1, expected version is 1.4.2.`,
 
`******/.gradle/caches/transforms-3/2b0956550582abf3bec7b22d89f56717/transformed/jetified-idtechScanSdk-1.2.7-api.jar!/META-INF/idtechScanSdk-1.2.7_prod.kotlin_module: Module was compiled with an incompatible version of Kotlin. The binary version of its metadata is 1.7.1, expected version is 1.4.2.`, 

`******/.gradle/caches/transforms-3/32f8134fb7bfe55edccdfedc63e81f40/transformed/jetified-kotlin-stdlib-common-1.7.0.jar!/META-INF/kotlin-stdlib-common.kotlin_module: Module was compiled with an incompatible version of Kotlin. The binary version of its metadata is 1.7.1, expected version is 1.4.2.`, 

`*****/.gradle/caches/transforms-3/39cdb923974aa55b76abd3a2b7277ec3/transformed/slidingpanelayout-1.2.0-api.jar!/META-INF/slidingpanelayout_release.kotlin_module: Module was compiled with an incompatible version of Kotlin. The binary version of its metadata is 1.6.0, expected version is 1.4.2.`, 

`*****/.gradle/caches/transforms-3/3d0b6c39e7fe19ad989baddedf01aa5e/transformed/jetified-kotlin-stdlib-jdk7-1.7.0.jar!/META-INF/kotlin-stdlib-jdk7.kotlin_module: Module was compiled with an incompatible version of Kotlin. The binary version of its metadata is 1.7.1, expected version is 1.4.2.`, 

`*****/.gradle/caches/transforms-3/5f9dff5252f11b44268db11008feb3c6/transformed/jetified-kotlin-stdlib-jdk8-1.7.0.jar!/META-INF/kotlin-stdlib-jdk8.kotlin_module: Module was compiled with an incompatible version of Kotlin. The binary version of its metadata is 1.7.1, expected version is 1.4.2.`, 

`*****/.gradle/caches/transforms-3/baf5395ecbf57e1c2e0d1cb8f2adf888/transformed/jetified-preference-ktx-1.2.0-api.jar!/META-INF/preference-ktx_release.kotlin_module: Module was compiled with an incompatible version of Kotlin. The binary version of its metadata is 1.6.0, expected version is 1.4.2.`, 

`*****/.gradle/caches/transforms-3/e98c93ca09cb1955b1178057a62c42bd/transformed/preference-1.2.0-api.jar!/META-INF/preference_release.kotlin_module: Module was compiled with an incompatible version of Kotlin. The binary version of its metadata is 1.6.0, expected version is 1.4.2.`

8. I ran `dependencies` (instead of `androidDependencies`) and everything seems to be clear! First of all `_agp_internal_javaPreCompileDevUnitTest_kaptClasspath` has a dependency on `kotlin-stdlib:1.4.32` and it's incompatible with other libraries!

9. It looks like gradle plugin should be upgraded

10. Tried upgrade gradle plugin from version 7.0.4 to 7.1.3 but encountered another issue
`> It is too late to set storeFilePath
  It has already been read to configure this project.
  Consider either moving this call to be during evaluation,
  or using the variant API.`

11. Use `./gradlew sync --stacktrace --info --debug --scan` to get the stacktrace of it and find the root cause is some gradle script inside `afterEvaluate`. That is about signing apk.

12. Delete the script and I can upgrade the gradle plugin. Keep trying upgrade it and find the compatible version.

13. Try to upgrade gradle plugin to version 7.3.1 and got `Cannot query the value of property 'namespace' because configuration of project ':payment-app' has not completed yet.` Again, use `./gradlew sync --stacktrace --info --debug --scan`. But cannot locate to any script.

14. Google the issue and try to set gradle plugin to version 7.1.0. Gradle sync successfully. However, the kotlin version is still incompatible.

15. Add back the line `classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"` and I can set gradle plugin to version 7.2 and above.

16. Use the latest gradle plugin version `7.4.2` and upgrade `'androidx.test.ext:junit'` from version 1.1.3 to 1.1.5 (checked via `./gradlew dependencies`). Finally, it's successfully built without any error. Great!