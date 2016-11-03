Welcome to the CBYC_Bong wiki!
# ゲーム概要  

## ブロック崩しとホッケーの融合  

盤面中央にブロックを配置し、それを崩しながらポイントを得る。
相手のゴールに入れるか、ブロックを崩すことで得点が入る。    
勝負は、先に特定の得点数を獲得した方の勝ち。  

# ウインドウ設定  

画面表示は下図のようにする。
~~~
___________________________________  
|                                                                      |  
|                      得点    －   得点                          |  
|     顔      ______________________    顔    |  
|             |                                            |          |  
|     技     |                                            |   技    |  
|     ゲ     |                                            |   ゲ    |  
|     ー     |                                            |   －    |  
|     ジ     |_____________________ |   ジ    |  
|                       操作説明                                   |  
___________________________________  
~~~
# クラス設計

## ゲーム処理
+ CBYC_Bong  
メインのクラス  
JFrame継承
field: GameScreen


## 画面設計

+ GameScreen
JPanel継承   
Runnable実装
KeyListener実装
ゲーム画面を表示する
field : puck, Racket, Block(ArrayList)
static field        : size(Width, Height)
method : run, gameStart, draw, isHit

## ゲーム内表示オブジェクト
+ GameObject  
抽象クラス
field : x, y, (type),
method : draw, calcDistance(double), (getType)

+ Puck  
GameObjectを継承  
ボール
field : dx, dy
static field : color
method : move, isOut

+ Racket  
GameObjectを継承  
プレイヤが操作するバー  
field : color
method : move, ismove

+ Block  
GameObjectを継承  
盤面に配置する障害物
static field : size, color
method :

## キャラクター
+ Character
field : image, criticakGage, x, y
method : draw, gageup, critical
