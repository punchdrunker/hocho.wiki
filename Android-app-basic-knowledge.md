## AndroidStudioで新規プロジェクト作成した時に作られるディレクトリ、ファイル
- gradle関連 : この後説明します
  - `./build.gradle`
  - `./app/build.gradle`
  - `./gradle/wrapper/*`
  - `./gradle.properties`
  - `./gradlew`
  - `./gradlew.bat`
  - `./settings.gradle`
- AndroidManifest.xml : この後説明します
- プログラムソースコード
  - test用ソースコード  
    `./app/src/test/java` または `app/src/androidTest/java` 以下に出力されているファイル
  - アプリ用ソースコード  
    `app/src/main/java/` 以下に出力されているファイル
- リソースファイル  
    `app/src/main/res/` 以下に出力されているファイル

## gradle
- gradleとは?  
androidで採用されているbuildシステム
- build.gradle から何がわかるか?
  - プロジェクトトップのbuild.gradle  
    プロジェクト全体の設定(buildに使うandroid用のプラグインの設定等)
  - appの下のbuild.gradle  
    作成されるアプリの設定(バージョン名等)  
    依存してるライブラリの一覧  
    その他アプリの設定  
    例えば
    ```
    // androidのブロックでAndroid用の設定をする
    android {
        compileSdkVersion 27 //<- コンパイル対象のandroidSDKバージョン 下のtargetSdkVersionと同じにする
        defaultConfig {
            applicationId "tokyo.punchdrunker.hocho"  // <- アプリのID Play Store、端末上で一意になる識別子
            minSdkVersion 21          // <- サポートする最小のandroidバージョン
            targetSdkVersion 27       // <- ターゲットのandroidバージョン このバージョンによってRuntimePermissionなど一部挙動が変わる(基本的に最新に合わせたほうが良い)
            buildToolsVersion versions.buildTools // <- buildに利用するツール郡の設定(Android plugin for Gradle 3.0.0以降なら設定しない場合最新が選択される)
            versionCode 1  // <- アプリのバージョンコード
            versionName "1.0"  // <- ユーザーが目にするバージョン名
            testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner" // <- テスト用の設定
        }
    }
    ```
## AndroidManifest.xml
- マニフェストの役割  
   androidがアプリのコードを実行する前に必要な情報を記述し、androidに伝える

- マニフェストから何がわかるか?
  - アプリのコンポーネント（アプリを構成するActivity、Service、Broadcast Receiver、Contents Provider）
  - アプリがAPIの保護された部分へのアクセス、 他のアプリとやり取りする際に必要となるパーミッション

***
参考資料
[アプリ マニフェスト](https://developer.android.com/guide/topics/manifest/manifest-intro.html)