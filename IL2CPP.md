h1. IL2CPPで動作しない問題について

IL2CPPでビルドを作成した際、動作しないケースがある。

h2. 原因

Type.GetMethods()とType.GetConstructors()で取得できないクラスがある。
例） UnityEngine.GameObject

h2. 対処方法

IL2CPPで使用できないクラスは、ビルトイン関数機能で代用する。











