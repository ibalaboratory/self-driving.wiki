<img width="702" alt="Screenshot 2024-11-23 at 16 24 08" src="https://github.com/user-attachments/assets/15f3db24-4f97-489a-a379-2f4aba2e88da">

# 概要
今回作ってもらうものは、入力として情報(センサ情報、自車の速度etc..)を受け取り、それを処理して車の操作を返すようなAIです。入力情報をうまく処理して、適切な走行を実現するためにはどうすれば良いかを工夫してもらいます。

<img width="400" alt="Screenshot 2024-11-23 at 16 32 39" src="https://github.com/user-attachments/assets/390037a9-2c31-4e22-9584-97c2fb957d0b">

これをコードで表すと、後に作成する`YourNameBattleBrain.cs`内の以下のような関数になります。

```C#
public class YourBattleBrain : BattleBrain {
    ...
    public override double[] GetAction(List<double> observation) {
        // `observation`に基づき`action`を決定する関数を書く.
        // 入力・出力の仕様の詳細はWikiに掲載.
        return some_action_based_on_observation;
    }
    ...
}
```

この関数の実装としては、ルールベースに処理を行うような単純なものから、ニューラルネットを使って処理を行うような複雑なものまで、さまざまな方法が考えられます。

サンプルコードとしてQ学習を用いたものとニューロ進化を用いたものがあるので参考にしてみてください。このQ学習やニューロ進化のコードをいじるという形でもいいですし、全く新しいものを作っても構いません。後述するルールを守る範囲内でいろいろ試してみてください。

# 最終回の対戦会の基本ルール
- 最終回では車2台での対戦を行います(3台以上の対戦は行いません)。
- 先に一周した方の勝ちとなります。
- 壁や障害物に接触するとゲームオーバーになります。
- どちらも1周することなくゲームオーバーになった場合はより多くの距離を進んだ方の勝ちとなります。
- 対戦中に取得可能な情報は[入力変数の仕様](#入力変数の仕様)に記す46次元の情報のみです。