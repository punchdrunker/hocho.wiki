# Activityとは
Activityは、電話をかける、写真を撮影する、メールを送る、マップを閲覧するといった操作をユーザーができる画面を提供するアプリケーションコンポーネントです。
一般的なアプリでは一番多く利用する重要なコンポーネントで主に画面の表示、画面のライフサイクルの管理を担います。
一般的にはアプリケーションに1つのメインのActivityクラスを用意し、アプリケーションを起動した時にそのActivityクラスの画面が表示されるようにします。
Activityクラスを作成するにはActivity(もしくはそのサブクラス)のサブクラスを作成する必要があります。
現在はActivityクラスを作る場合は、Activityのサブクラスではなく、AppCompatActivityのサブクラスとして定義することが推奨されています。

### Activity作成時の注意点
ActivityはAndroidManifest.xml内に定義を行ったActivityのみアクセスが可能です。Manifestファイル内に記述がない場合はアクセス時にエラーになります。  
AndroidStudioのActivityを新規作成するウィザードから作成した場合は自動で必要最低限のmanifestの記述を追記してくれるので、AndroidStudioのウィザードから作成することをおすすめします

AndroidManifest.xml内のActivityの記述の例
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

# Activityのライフサイクル
TODO:いつものライフサイクルの図

Activityにはライフサイクルが存在します。  
主に画面が呼び出されてから、必要なくなって破棄される(メモリ上から追い出される)までの一連の流れをライフサイクルとして扱います。  
以下に上げるライフサイクルの各状態は、ライフサイクルコールバックとして、Activity クラスに同じ名前で定義されています。
#### Activityのライフサイクルの注意点
- onCreateとonDestroy等、対になるライフサイクルのメソッドが存在します。  
  確保したリソース等は対になるライフサイクルで適宜開放を行わないとメモリリークなどが発生します。
- 一見ライフサイクルに変化のない画面回転時に一度onDestroyまで呼ばれてonCreateからもう一度呼ばれる  
  どのような時にライフサイクルの変化が起きるかを一度調べておくことをおすすめします

### onCreate
Activity が一番最初にとる状態です。  
Activity が起動し、画面を構成するまでの仕事をここで行います。
XML で定義したレイアウトを読み込んだり、View コンポーネントを取り出したりする処理を実行します。
``` kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // レイアウトを指定して、Activity がコントロールする View として扱うようにする
        setContentView(R.layout.activity_main);
    }
}
```
### onStart(onRestart)
Activityの画面が構築され、ユーザに見える状態です。実際にユーザが UI に触れてインタラクションを実施出来るようになるまでの処理をここで行います。

### onResume
Activity の画面が構築され、ユーザが UI に触れてインタラクションを実施できる状態です。
### onPause
ユーザがActivityを離れようとしている状態です。
画面に復帰した場合に状態を再現するのに必要な情報がある場合は、このタイミングで永続化を実施します。 
onResumeで確保したリソースを開放する必要があります。   
この状態になったActivityへユーザが戻ると、onResumeの状態へと遷移します。(ライフサイクルの図を参照)  
よって、この状態になっても、必ずこの後の状態へ順に遷移して、Activityがメモリから破棄されるとは限りません。

### onStop
Activityがユーザから見えなくなった状態です。
ここでは、onStartで確保したリソースを開放する必要があります。  
この状態になったActivityにユーザが戻ろうとした場合、onRestartの状態からonStartの状態へと遷移します。

### onDestroy
Activity がシステムによって、メモリから追い出される直前の状態です。
ここでは、onCreateで確保したリソースを開放する必要があります。  
開放漏れがある場合はメモリリークなどにつながるので確実に開放を行うようにします。
一方、システムの要求によって、アプリのプロセスごと kill された場合には、この状態になることなくアプリケーションが終了します。



findViewByIdの話

***
[参考資料](https://developer.android.com/guide/components/activities.html)
