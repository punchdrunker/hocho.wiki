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
  - アプリがサポートしているAndroidのバージョン

``` xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    package="tokyo.punchdrunker.hocho">
    <!-- アプリが利用するパーミッションの定義 この場合インターネットアクセスをするパーミッションを設定している -->
    <uses-permission android:name="android.permission.INTERNET" />
    <!-- アプリで使用するハードウェアまたはソフトウェアの機能を定義 この場合カメラがない端末ではGoogle Playからダウンロードできない --> 
    <uses-feature android:name="android.hardware.camera" /> 

    <application
        android:name=".HochoApplication">
        <!-- Activityの記述についてはActivityの章で説明 -->

        <service>
            <intent-filter> . . . </intent-filter>
            <meta-data/>
        </service>

        <receiver>
            <intent-filter> . . . </intent-filter>
            <meta-data />
        </receiver>

        <provider>
            <grant-uri-permission />
            <meta-data />
            <path-permission />
        </provider>
        <uses-library />
    </application>
</manifest>
```

# NextStepのための参考資料
- [プロジェクトの概要](https://developer.android.com/studio/projects/index.html)  
    Androidのプロジェクトの構造や設定ファイルについて知るための資料
- [ビルドの設定](https://developer.android.com/studio/build/index.html)
- [Gradle Tips and Recipes](https://developer.android.com/studio/build/gradle-tips.html)  
    gradleでbuildをcustomするためのtipsとサンプル
- [システム パーミッション](https://developer.android.com/guide/topics/security/permissions.html)  
    androidのパーミッションについて詳しく知るための資料  
    RuntimePermission対象になるパーミッションとそうでないパーミッションの違いなどを知ることが出来る
- [アプリ マニフェスト](https://developer.android.com/guide/topics/manifest/manifest-intro.html)  
   AndroidManifestについての詳細を知るための資料
- [Android Studio Release Notes](https://developer.android.com/studio/releases/index.html)  
    開発環境であるAndroidStudioの機能追加などの情報を知るための資料

# 参考になりそうなセッション
