# 概要

IL2CPPではUnity関連のＡＰＩが使用できない。   
実行時のUnity関連API取得にて不正な値が返すバグのため。   
現時点(2017/2)での修正はない。   
本バグの回避策を示す。

# 振替クラス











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









