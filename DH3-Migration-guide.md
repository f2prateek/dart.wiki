This page explains how to migrate a project using DH2 to DH3. If you didn't use DH2, you don't need to read it.

Migration from DH2 is not very simple, but it's doable. This migration guide explains the different step to do it.

### Step 0: a project using DH2

At this stage, your app is not modularized: all your code is in a single module and DH2 worked just fine.

Here is a summary of what your project looks like at this stage:

```groovy
//build.gradle

dependencies {
  implementation 'com.f2prateek.dart:dart-annotations:2.Y.Z'
  implementation 'com.f2prateek.dart:dart:2.Y.Z'
  implementation 'com.f2prateek.dart:henson:2.Y.Z'
  annotationProcessor 'com.f2prateek.dart:dart-processor:2.Y.Z'
  annotationProcessor 'com.f2prateek.dart:henson-processor:2.Y.Z'
}
```

```java
class MyActivity1 extends Activity {

  @InjectExtra String foo;
}
```

```java
class MyActivity2 extends Activity {

  @InjectExtra String bar;
}
```

### Step 2: use navigation models

To prepare for the migration, you should use models for the activities you want to modularize. I.E for all activities that will be accessed from a different module.


```java
@HensonNavigable(model=MyActivity1NavigationModel.class)
class MyActivity1 extends Activity {
}
```

```java
class MyActivity1NavigationModel extends Activity {
  @InjectExtra String foo;
}
```

```java
//this activity will not be modularized yet
class MyActivity2 extends Activity {
  @InjectExtra String foo;
}
```

### Step 3: introducing DH2.1

```groovy
//build.gradle

dependencies {
  implementation 'com.f2prateek.dart.migration:dart-annotations:2.1.Z'
  implementation 'com.f2prateek.dart.migration:dart:2.1.Z'
  implementation 'com.f2prateek.dart.migration:henson:2.1.Z'
  annotationProcessor 'com.f2prateek.dart.migration:dart-processor:2.1.Z'
  annotationProcessor 'com.f2prateek.dart.migration:henson-processor:2.1.Z'
}
```

With the 2.1 migration version of DH, you got the exact same api as DH2, but we used a different groupId for the artifact so that we can use simultaneously DH2 and DH3. Also note that DH2.1 supports modularization, but it doesn't support navigation cycles. You have to switch to DH3 for this. We highly recommend not to leave your app with DH2.1 for the long term: this artifact won't be maintained anymore.

### Step 4: modularize !

This is where your modularize your application and put the each activity above in a separate module.
Each module will be using DH2.1, you will need to say to henson to use 2 different package names to generate the henson class. Each module will have its own Henson class that other modules can use to navigate to them. 

At this point, an activity and its navigation model are still in the same module.

```groovy
//each build.gradle

dependencies {
  implementation 'com.f2prateek.dart.migration:dart-annotations:2.1.Z'
  implementation 'com.f2prateek.dart.migration:dart:2.1.Z'
  implementation 'com.f2prateek.dart.migration:henson:2.1.Z'
  annotationProcessor 'com.f2prateek.dart.migration:dart-processor:2.1.Z'
  annotationProcessor 'com.f2prateek.dart.migration:henson-processor:2.1.Z'
}

android {
  javaCompileOptions {
    annotationProcessorOptions {
      arguments = [
        'dart.henson.package': 'com.groupon.my_module_package_name',
      ]
    }
  }
}
```

### Step 5: split the navigation API

If necessary, you can keep a part of your activities using DH2 and some other using DH3. It's even possible to create hybrid navigation models that work for both DH2 and DH3. This is a common use case for base classes that are used by subclasses under different DH versions.

The introduction of DH3 will require:
* a change in the import of DH classes, DH3 uses the package `dart.*` to avoid conflicts
* a separation of the navigation model and the activities. We will have 4 modules:
  * module1: contains activity 1
  * module1-navigation: contains the navigation model of activity 1, in the same package
  * module2: contains activity 2 and the navigation model of activity 2, in the same package

```groovy
//each main module's build.gradle

dependencies {
  //following line is for for module 1 only
  api project('modulex-navigation') //expose your module navigation api here
  implementation 'com.f2prateek.dart.migration:dart-annotations:2.1.Z'
  implementation 'com.f2prateek.dart.migration:dart:2.1.Z'
  implementation 'com.f2prateek.dart.migration:henson:2.1.Z'
  annotationProcessor 'com.f2prateek.dart.migration:henson-processor:2.1.Z'
}
android {
  javaCompileOptions {
    annotationProcessorOptions {
      arguments = [
        'dart.henson.package': 'com.groupon.my_main_module_package_name',
      ]
    }
  }
}

```

```groovy
//navigation module 1's build.gradle
dependencies {
  implementation 'com.f2prateek.dart.migration:dart-annotations:2.1.Z'
  implementation 'com.f2prateek.dart.migration:dart:2.1.Z'
  implementation 'com.f2prateek.dart.migration:henson:2.1.Z'
  annotationProcessor 'com.f2prateek.dart.migration:dart-processor:2.1.Z'
  annotationProcessor 'com.f2prateek.dart.migration:henson-processor:2.1.Z'
}

```

### Step 6: migrating to DH3

Now the module 1 can fully use DH3:

```groovy
//module 1's build.gradle
dependencies {
  //following line is for for module 1 only
  api project('module1-navigation') //expose your module navigation api here
  implementation 'com.f2prateek.dart.migration:dart-annotations:3.Y.Z'
  implementation 'com.f2prateek.dart.migration:dart:3.Y.Z'
  implementation 'com.f2prateek.dart.migration:henson:3.Y.Z'
  annotationProcessor 'com.f2prateek.dart.migration:henson-processor:3.Y.Z'
}
```

```groovy
//navigation module 1's build.gradle
dependencies {
  implementation 'com.f2prateek.dart.migration:dart-annotations:3.Y.Z'
  implementation 'com.f2prateek.dart.migration:dart:3.Y.Z'
  implementation 'com.f2prateek.dart.migration:henson:3.Y.Z'
  annotationProcessor 'com.f2prateek.dart.migration:dart-processor:3.Y.Z'
  annotationProcessor 'com.f2prateek.dart.migration:henson-processor:3.Y.Z'
}
```



```groovy
//module 2's build.gradle
apply plugin: 'dart.henson-plugin'

buildscript {
  repostories {
     jcenter()
  }
  dependencies {
    classpath "com.f2prateek.dart:henson-plugin:X.Y.Z"
  }
}

henson {
  navigatorPackageName = "com.foo.module2"
}

dependencies {
  implementation project('module1-navigation')
  implementation 'com.f2prateek.dart.migration:dart-annotations:3.Y.Z'
  implementation 'com.f2prateek.dart.migration:dart:3.Y.Z'
  implementation 'com.f2prateek.dart.migration:henson:3.Y.Z'
  annotationProcessor 'com.f2prateek.dart.migration:henson-processor:3.Y.Z'
}
```

Module 2 can now use `com.foo.module2.HensonNavigator` to navigate to module1's activity.
