# 概要

IL2CPPではUnity関連の多くのAPIが使用できない。   
実行時のUnity関連API取得で不正な値を返すバグのため。   
[現時点(2017/2)での修正はない。](https://issuetracker.unity3d.com/issues/when-using-il2cpp-the-system-dot-type-dot-getconstructors-system-dot-type-dot-getmember-system-dot-type-dot-getmethod-do-not-work-well)   
本バグの回避策として振替クラス機能を提供。

# 注意
  
振替クラス及び代用ＡＰＩがない場合、正しく動作しない  
用意した振替クラスはサンプル動作用の一部のみ 
  

# 振替クラス機能
  
ランタイムがAPI検索失敗時に振替クラスの代用APIを実行する    
  
 
※ 振替クラスと命名したのは、クラス名のプリフィックスを "F_" としたため  (英文では Fixの'F'とする)
  
 
振替クラスの格納場所 :　https://github.com/NNNIC/slag/tree/master/SLAG/Project/slagUnity/Assets/slag/slagunity/Scripts/builtinIl2cpp  
  
 
# 仕様
    
## クラス名
   
振替したいクラス名(Type.FullName)の "."(ピリオド) を "\_" (アンダーバー) に変更し、接頭語に "F\_" を追加  
  

## コンストラクタ

代用のコンストラクタ関数を"\_\_NEW\_\_([引数])"と記述  
オリジナルを呼出す  
   
  
<pre>
public static GameObject __NEW__()
{
    return new GameObject();
}
public static GameObject __NEW__(string s)
{
    return new GameObject(s);
}
</pre>
  
## メソッド
  
オリジナルがstatic関数と非staticで記述が異なる
  
1. static関数
  
オリジナルと同じ関数宣言

<pre>
public static GameObject CreatePrimitive(PrimitiveType type)
{
    return GameObject.CreatePrimitive(type);
}
</pre>
  
2. 非static関数

最初の引数をオリジナルが所属するクラスオブジェクトとする

<pre>
public static object AddComponent(GameObject o, Type type)
{
    return ((GameObject)o).AddComponent(type);
}
</pre>

## メンバ

1. SET

次のフォーマットで宣言
  
<pre>
public static __SET__メンバ名(object o, object v) {  /* セット */   }
</pre>
  
例  
<pre>
public static void    __SET__name(object o, object v)        { ((GameObject)o).name = (string)v;      }
// o : クラスオブジェクト。　static時は null
// v : 代入値
</pre>

2. GET時
  
次のフォーマットで宣言  
  
<pre>
public static object  __GET__メンバ名(object o)                  { return  値;　　　　　　　　　          }
// o : クラスオブジェクト。　static時は null
</pre>
  
例  
<pre>
public static object  __GET__name(object o)                  { return  ((GameObject)o).name;          }
</pre>
