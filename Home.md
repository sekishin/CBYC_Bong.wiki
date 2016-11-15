Welcome to the CBYC_Bong wiki!
# ゲーム概要  

## ブロック崩しとホッケーの融合  

盤面中央にブロックを配置し、それを崩しながらポイントを得る。
相手のゴールに入れるか、ブロックを崩すことで得点が入る。    
勝負は、先に特定の得点数を獲得した方の勝ち。  

# ウインドウ設定  

画面表示は下図のようにする。
~~~
______________________________________________
|                                             |  
|                得点    －   得点             |  
|     顔      ______________________    顔    |  
|            |                      |         |  
|     技     |                      |   技    |  
|     ゲ     |                      |   ゲ    |  
|     ー     |                      |   －    |  
|     ジ     |_____________________ |   ジ    |  
|                      　　　　　             |
|                                            |
|   赤         緑      操作説明               |
|   R  不可視   T    矢印とキー配置            |
|   F   剛球    G                             | 
|   C  巨大化   B                             |
|____________________________________________|  
~~~
# クラス設計

## ゲーム処理
+ CBYC_Bong  
担当 : 関
メインのクラス  
JApplet継承,Runnable, KeyListenner実装
field: 各オブジェクト




## ゲーム内表示オブジェクト
+ GameObject  
抽象クラス
field : x, y, (type),
method : draw, calcDistance(double), (getType)

+ Field  
担当 : 平松  
GameObject継承    
色を設定して表示

+ Wall  
担当 : 柴原  
GameObject継承  
ゲームフィールドの壁

+ Puck  
担当 : 柴原  
GameObjectを継承  
ボール
field : dx, dy
static field : color
method : move, refrect

+ Racket  
担当 : 関  
GameObjectを継承  
プレイヤが操作するバー  
field : color
method : move, isMove

+ Block 
担当 : 平松  
GameObjectを継承  
盤面に配置する障害物
static field : size, color
method :

## キャラクター
+ Character  
担当 : 柴原
field : image, criticalGauge, x, y
method : draw, gaugeUp, critical  

## サウンド
+ GameSound 
担当 : 平松
