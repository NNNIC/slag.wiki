# 概要

IL2CPPではUnity関連の多くのAPIが使用できない。   
実行時のUnity関連API取得にて不正な値が返すバグのため。   
現時点(2017/2)での修正はない。   
本バグの回避策を示す。

# 振替クラス

ランタイムがAPI検索失敗時に代用のAPIを検索し実行する仕組み。    
  
※ 振替クラスと命名したのは、クラス名のプリフィックスを "F_" としたため。  
  
振替クラスの格納場所 :　https://github.com/NNNIC/slag/tree/master/SLAG/Project/slagUnity/Assets/slag/slagunity/Scripts/builtinIl2cpp  
  
# 仕様
  
## クラス名
  
振替したいクラス名(Type.FullName)の "."(ピリオド) を "\_" (アンダーバー) に変更し、接頭語に "F\_" を追加。  
  

## コンストラクタ



## メソッド


## メンバ




  
  











# IL2CPPで動作しない問題について

IL2CPPでビルドを作成した際、動作しないケースがある。

## 原因

Type.GetMethods()とType.GetConstructors()で取得できないクラスがある。  
例）   
<pre>
var a = new UnityEngine.GameObject();
</pre>

## 対処方法

IL2CPPで使用できないクラスは、ビルトイン関数機能で代用する。

## ノート

[Unityへバグとして既に報告されていた](https://issuetracker.unity3d.com/issues/when-using-il2cpp-the-system-dot-type-dot-getconstructors-system-dot-type-dot-getmember-system-dot-type-dot-getmethod-do-not-work-well)


スクリプトを変更しない方法へ。  
例えば、builtin_constructor / builtin_methodsを作る









