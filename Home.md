# 使い方

### 1. VMCtoMOP.exe を実行します。

### 2. VMC Protocol Performer アプリケーションを実行し VMCtoMOP にモーションデータを送信します。

VMC Protocol Performer アプリケーションの IP Address には VMCtoMOP を実行している PC の IP Address（同じ PC であれば 127.0.0.1）を指定します。

VMC Protocol Performer アプリケーションの Port と VMCtoMOP の Receive Port には同じものを指定します。

![001](https://user-images.githubusercontent.com/33665775/118343999-02502d80-b567-11eb-805d-6916267efbf7.PNG)

### 3. MopUE4 を組み込んだアプリを実行し、VMCtoMOP から MopUE4 にモーションデータを送信します。

VMCtoMOP の Send IP には MopUE4 を組み込んだアプリを実行している PC の IP Address（同じ PC であれば 127.0.0.1）を指定します。

VMCtoMOP の Send IP と MopUE4 を組み込んだアプリの Receive Port には同じものを指定します。

![002](https://user-images.githubusercontent.com/33665775/118344000-0419f100-b567-11eb-9e10-5dfd38f37716.PNG)

![003](https://user-images.githubusercontent.com/33665775/118344113-9fab6180-b567-11eb-9a55-911ec8bdd2ab.PNG)

# 備考
- モーションデータは「Root姿勢」と「Bone姿勢」のみ利用しています。
- VMCtoMOP で使用している VRM は VRoid の Vivi です。スケルトン構造の大きく異なる VRM からのモーションデータは正しく処理できません。

# 依存ライブラリなど
- TextMeshPro 3.0.4 (Unity 公式)
- UniVRM v0.66.0 (https://github.com/vrm-c/UniVRM/releases/tag/v0.66.0)
- uOSC v0.0.2 (https://github.com/hecomi/uOSC/releases/tag/v0.0.2)
- UniRx Ver 7.1.0 (https://github.com/neuecc/UniRx/releases/tag/7.1.0)
- UniTask Ver.2.2.5 (https://github.com/Cysharp/UniTask/releases/tag/2.2.5)
