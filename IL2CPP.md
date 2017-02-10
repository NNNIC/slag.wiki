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

[Unityのバグとして既に報告済み](https://issuetracker.unity3d.com/issues/when-using-il2cpp-the-system-dot-type-dot-getconstructors-system-dot-type-dot-getmember-system-dot-type-dot-getmethod-do-not-work-well)









