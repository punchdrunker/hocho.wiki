Activity は、電話をかける、写真を撮影する、メールを送る、マップを閲覧するといった操作をユーザーができる画面を提供するアプリケーションコンポーネントです。
一般的なアプリでは一番多く利用する重要なコンポーネントになります。
Activityの役割としては主に画面のライフサイクルを行います。
一般的にはアプリケーションに1つのメインのActivityを用意し、アプリケーションを起動した時にそのActivityが表示されるようにします。
ActivityはAndroidManifest.xml内に定義を行ったActivityのみアクセスが可能です。Manifestファイル内に記述がない場合はアクセス時にエラーになります。
``` xml
<!-- nameにActivityのクラスのパスを指定する 絶対パスまたはmanifestタグのpackage属性のパッケージからの相対パスで記述 -->
　 <activity android:name=".MainActivity"
            android:theme="@style/AppTheme">
            <!-- Intentを受け取るための設定 -->
            <intent-filter>
                <!-- アプリケーション起動時に表示するActivitiにつける属性 -->
                <action android:name="android.intent.action.MAIN" />
                <!-- ホームのアイコンから起動可能であることを示すカテゴリ -->
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
```
AndroidManifest.xml内のActivityの記述の例




findViewByIdの話

***
[参考資料](https://developer.android.com/guide/components/activities.html)
