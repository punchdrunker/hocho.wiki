## プロジェクトの構成
TODO: プロジェクト構成の話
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
androidで採用されているbuildシステム(要確認)
- build.gradle から何がわかるか?
## AndroidManifest.xml
- マニフェストの役割
- マニフェストから何がわかるか?