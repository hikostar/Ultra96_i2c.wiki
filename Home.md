I2Cの作り方メモ

・I2Cの送信部分を作成する

まず初めに
Start Condition生成\
Writeアドレス\
Ack確認（=Lo)\
まで作成し、トランザクションが成立するかSimで確認する。

次に、\
データ送信\
Ack確認\
Stop Condition生成\
まで作成し、トランザクションが成立するかSimで確認する。
