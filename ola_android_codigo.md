# Projeto Android "Olá, mundo!" — código completo

Pacote: `com.exemplo.ola` · minSdk 24 · targetSdk 34 · Gradle AGP 8.5.2

## Estrutura de pastas

```
ola_android/
├── settings.gradle
├── build.gradle
├── bitrise.yml
└── app/
    ├── build.gradle
    └── src/main/
        ├── AndroidManifest.xml
        ├── java/com/exemplo/ola/
        │   └── MainActivity.java
        └── res/
            ├── layout/
            │   └── activity_main.xml
            └── values/
                └── strings.xml
```

---

## 1. `settings.gradle`

```groovy
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}
rootProject.name = "Ola"
include(":app")
```

## 2. `build.gradle` (raiz)

```groovy
plugins {
    id 'com.android.application' version '8.5.2' apply false
}
```

## 3. `app/build.gradle`

```groovy
plugins {
    id 'com.android.application'
}

android {
    namespace 'com.exemplo.ola'
    compileSdk 34

    defaultConfig {
        applicationId "com.exemplo.ola"
        minSdk 24
        targetSdk 34
        versionCode 1
        versionName "1.0"
    }

    buildTypes {
        release {
            minifyEnabled false
        }
    }

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_17
        targetCompatibility JavaVersion.VERSION_17
    }
}
```

## 4. `app/src/main/AndroidManifest.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <application
        android:label="@string/app_name"
        android:theme="@android:style/Theme.Material.Light.DarkActionBar">
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>
```

## 5. `app/src/main/java/com/exemplo/ola/MainActivity.java`

```java
package com.exemplo.ola;

import android.app.Activity;
import android.os.Bundle;

public class MainActivity extends Activity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
    }
}
```

## 6. `app/src/main/res/layout/activity_main.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/ola"
        android:textSize="40sp"
        android:textStyle="bold" />

</LinearLayout>
```

## 7. `app/src/main/res/values/strings.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">Olá</string>
    <string name="ola">Olá, mundo!</string>
</resources>
```

## 8. `bitrise.yml` (raiz)

```yaml
format_version: "11"
default_step_lib_source: https://github.com/bitrise-io/bitrise-steplib.git

workflows:
  build-apk:
    steps:
      - git-clone@8: {}
      - script@1:
          title: Gerar gradle wrapper
          inputs:
            - content: |
                #!/usr/bin/env bash
                set -e
                if [ ! -f ./gradlew ]; then
                  gradle wrapper --gradle-version 8.7
                fi
      - android-build@1:
          title: Gerar APK de debug
          inputs:
            - project_location: $BITRISE_SOURCE_DIR
            - module: app
            - variant: debug
      - deploy-to-bitrise-io@2: {}
```

---

## Notas

- O APK de debug sai em `app/build/outputs/apk/debug/app-debug.apk` e fica disponível nos artefactos do build no Bitrise.
- O projeto não inclui o `gradlew`. O passo `script` do `bitrise.yml` gera-o se faltar; se o Gradle não estiver instalado na imagem do Bitrise, gera o wrapper no Android Studio e inclui-o no repositório.
- Para usar: cria a estrutura de pastas acima, copia cada bloco para o ficheiro indicado e envia o repositório para o GitHub.
