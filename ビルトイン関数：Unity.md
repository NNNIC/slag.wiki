参照 :  [slagunity_builtinfunc.cs](https://github.com/NNNIC/slag/blob/master/SLAG/Project/slagUnity/Assets/slag/slagunity/Scripts/builtin/slagunity_builtinfunc.cs)


|命令|説明|例|
|-------------|------------------|--------------------------------|
|[GUI] |||
|ReadLineStart()| GUI入力開始 |  ReadLineStart();|
|ReadLineDone() | GUI入力取得 未入力の場合 nullが返る | var s = ReadLineDone() |
|[フレームワーク] | ||
|AddBehaviour([GameObject])|slagunity_monobehaviourコンポネントを追加<br>GameObject指定がない場合、slag実行メインのGameObjectに追加| var bhv = AddBehaviour();   |
|StateManager([GameObject])|ステート管理作成<br>[slagunity_statemanager](https://github.com/NNNIC/slag/blob/master/SLAG/Project/slagUnity/Assets/slag/slagunity/Scripts/builtin/commponent/slagunity_statemanager.cs)クラスに詳細あり<br>GameObject指定がない場合、slag実行メインのGameObjectに追加|var sm = StateManager();|
|SendMsg(GameObject,メッセージ名[,パラメータ・・])|GameObjectにメッセージを送る。メッセージ受信先が存在すれば指定関数を実行。<br>[slagunity_monoehaviour](https://github.com/NNNIC/slag/blob/master/SLAG/Project/slagUnity/Assets/slag/slagunity/Scripts/builtin/commponent/slagunity_monobehaviour.cs)クラス内に詳細あり||
|[その他]|||
|GetObjectAtScreenPoint(Vector3[,Camera])|スクリーンポジションの位置にあるオブジェクトを返す|var go = GetObjectAtScreenPoint(new Vector3(100,100,0));
|FromHexColor("16進６桁または８桁") | 16進カラー文字列をColorへ変換する|var col = FromColor(\"ffc0cb\");|