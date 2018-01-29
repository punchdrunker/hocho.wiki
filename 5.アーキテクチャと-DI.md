# アーキテクチャとは
アーキテクチャとは元々は建築を意味する言葉でコンピューターの分野でもCPU命令セットを意味する場合など、多くの意味を持ちますが、アプリケーション開発の文脈でアーキテクチャと言った場合は、ソフトウェアアーキテクチャを意味する事が多いです。   
ソフトウェアアーキテクチャとは一般的に抽象化と問題の分割によって複雑性を減らすことを主に念頭に置いたものとされています。(ただし、今までのところ、万人が合意した厳密な定義は存在しない)  
ここではアプリケーションのためのGUIアプリケーションにおけるアーキテクチャを想定しています。(Model-Viewと何かのようなもの)  
一定以上複雑なアプリケーションを開発する上でアーキテクチャ設計の話を避けて通ることは難しいです。  
また、適切なアーキテクチャは、アプリケーションの規模や、開発体制など様々な要因の影響をうけるので、どのようなアプリケーションでもこのアーキテクチャが最適といったものもありません。
ここでは、Androidアプリケーションで使われる代表的なアーキテクチャの紹介となぜアーキテクチャ設計が必要なのかを簡単に説明します。

# なぜアーキテクチャが必要なのか
アーキテクチャは、先程説明した通り複雑性を減らすことを主に念頭に置いたものです。  
アーキテクチャの必要性は「問題の分離」が大きな動機となります。  
Androidにおいてアーキテクチャを意識しなかった場合は、後述するFat Activity問題が起きがちになります。  
これはUIの表示のためのロジックとビジネスロジックなどが分離されていないことによって起きる問題です。
その他、テストのしやすさなど導入することのメリットがあるのでアーキテクチャに関心のある人は更に調べてみるといいでしょう


## Fat activity問題
MVCアーキテクチャにおけるFat Controller問題とほぼ同じ問題と言えます。  
Androidで画面を作る場合に、その画面の処理の多くをActivityに書くと起きる問題です。  
サンプルコードのような小規模なアプリケーションなどでは問題にはなりませんが、大規模になるほど記述量や複雑性が増すため、開発速度の低下やバグの発生要因になったりします。  
サンプルコードがActivityに全て書いているような場合は、コード全体を見せたいなどの理由があってあえて書いていることが多く、そのまま使うことはしないほうが良いでしょう。

# 代表的なアーキテクチャの紹介
アーキテクチャの説明をする前に、ここで説明するアーキテクチャに共通して登場する要素を説明します。
### View
アプリケーションの扱うデータをユーザーが見るのに適した形で表示し、ユーザーからの入力を受け取る要素である。すなわちUIへの入力とUIからの出力を担当する要素
### Model
モデルとは何かという話は定義が難しく、これがモデルということは難しいですが、
アプリケーションのドメイン（問題領域）を担う、そのアプリケーションが扱う領域のデータと手続き（ビジネスロジック - ショッピングの合計額や送料を計算するなど）を表現する要素です。

## MVC
1990年代に広まったGUIのアプリケーションを作成する場合に用いられるアーキテクチャの一つでModel,View,Controllerの要素からなるアーキテクチャ  
Androidにおいては最近はあまり見かけない

## MVVM
MVVMはModel,View,ViewModelの要素からなるアーキテクチャ  
ViewModelは、Viewを描画するための状態の保持と、Viewから受け取った入力を適切な形に変換してModelに伝達する役目を持つ。すなわちViewとModelの間の情報の伝達と、Viewのための状態保持のみを役割とする要素です。
ViewModelとViewとの通信はデータバインディングのような仕組みを通じて変更を行う。  
AndroidのDataBindingライブラリはデータバインディングを実現するためのライブラリですが、ここでのデータバインディングはデータソースとユーザーインターフェイスを結合する技術全般を指します。  
MVVMモデルはデータバインディングの機能が重要になってくるアーキテクチャでデータバインディングの機能が提供されている環境でなければ適用しづらいアーキテクチャですが、Androidでは[DataBindingライブラリ](https://developer.android.com/topic/libraries/data-binding/index.html)が提供されています。
Androidでは、Activityのライフサイクルを超えてViewで表示する状態を保持出来るのもこのアーキテクチャのメリットです。

## MVP
MVPとはModel,View,Presenterの要素からなるアーキテクチャ
Presenterは、Viewへの参照を持ち、Modelが変更されたらViewの更新を行い、Viewから操作などを受け取り、Model側に伝達、Modelの変更をViewに伝えるといったことを行います。  
考え方としてはMVVMに近く、データバインディングの機能が提供されていない場合は有力な選択肢となります。

## その他のアーキテクチャ
[Android Clean Architecture](https://github.com/android10/Android-CleanArchitecture)や[Fluxアーキテクチャ](https://facebook.github.io/flux/)など様々なアーキテクチャがあります。  
短い時間では紹介しきれないので、是非アプリケーションに合うアーキテクチャを自分で探してみてください。

# DI(Dependency Injection)


# architecture component

# Next Step
- [Android Architecture Blueprints](https://github.com/googlesamples/android-architecture)  
  Androidでの様々なアーキテクチャでのサンプルのRepository
- [Android CleanArchitecture](https://github.com/android10/Android-CleanArchitecture)
- [Androidアーキテクチャことはじめ ― 選定する意味と、MVP、Clean Architecture、MVVM、Fluxの特徴を理解する](https://employment.en-japan.com/engineerhub/entry/2018/01/17/110000)

# 参考になりそうなセッション
- [MVVMベストプラクティス](https://droidkaigi.jp/2018/timetable?session=16978)
- [Kotlin版CleanArchitectureのテンプレート作ったら爆速開発になった話＋α](https://droidkaigi.jp/2018/timetable?session=16844)
- [Dagger2を活用してAndroid SDKの依存関係をクリーンにする](https://droidkaigi.jp/2018/timetable?session=16709)