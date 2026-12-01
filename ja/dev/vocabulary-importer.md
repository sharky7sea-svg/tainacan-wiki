# 語彙インポーター

このインポーターを使うと、指定したタクソノミーにタームを追加できます。Tainacanのインストール環境に統制語彙をインポートする際に役立ちます。

語彙のインポートに使うファイル形式は、CSV（カンマ区切り値）です。ファイルの各行が、1つのタームを表します。

各タームについて、ターム名とその定義を指定できます。

例：

```csv
Term 1,Definition of term 1
Term 2,Definition of term 2
Term 3,Definition of term 3
```

階層を指定することもできます。左側のセルを空にして、タームが階層のどのレベルにあるかを示します。

スプレッドシートは、次のようになります。

![語彙のスプレッドシート](https://raw.githubusercontent.com/tainacan/tainacan/dc6a670dc75d0b23a65a2ee5e98b8048073d1599/docs/_assets/images/vocabulary-importer-sample.png)

同じスプレッドシートをCSV形式で保存すると、次のようになります。

```csv
Term 1,Definition of term 1,,
Term 2,Definition of term 2,,
,1st Child of term 2,Definition of this term,
,2nd Child of term 2,Definition of this term,
,,Gran child,Definition of grand child
Term 3,Definition of term 3,,
Term 4,Definition of term 4,,
```

CSVの準備ができたら、語彙CSVインポーターを起動し、インポート先のタクソノミーを選択するか作成して、「実行」をクリックします。
