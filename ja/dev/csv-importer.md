# CSVインポーター

CSVインポーターを使うと、CSV（カンマ区切り値）ファイルからコレクションにアイテムをインポートできます。

入力ファイルは標準的なCSVファイルで、各行に1つのアイテムの情報を格納し、各列に特定のメタデータの値を格納します。また、最初の行には列の見出しを記述します。

インポート処理を開始するとき、ユーザーは、CSVの保存時に使った正しい文字コード（通常はUTF-8）、列の区切り文字、セルの囲み文字を選択する必要があります。これらのオプションはすべて、表計算ソフトでCSVファイルを生成するときに設定します。

この設定では、複数値を含むセル内で、値を区切るために使う文字、または文字列も指定します。

インポーターを設定し、インポート先のコレクションを選択すると、CSVファイルがアップロードされます。その後、ユーザーは、CSV内の列を、インポート先のコレクション内のメタデータに対応付けることができます。

メタデータを事前に作成していない場合は、この画面でメタデータを作成して対応付けるか、マッピングの選択肢から「メタデータを作成」を選べます。このオプションを選択すると、インポーターの実行時に、Tainacanが自動的にメタデータを作成します。作成されるメタデータのタイプや、その他の属性をTainacanに指定する方法については、後述の「処理中のメタデータの作成」を参照してください。

## 特殊な列

CSVの各列は、インポート先のコレクションのメタデータに対応付ける必要があります。ただし、アイテムのほかの要素の値を設定するために使える、特殊な列もあります。たとえば、アイテムのステータスを指定し、すべての人に公開するか、下書きにするか、編集者だけに表示する非公開にするかを設定できます。

使用できる特殊な列は、次のとおりです。

* **special_item_status** - アイテムのステータスを指定します。指定できる値は、draft、private、publishです。
* **special_item_id** - Tainacanのデータベース内のアイテムIDを指定します。アイテムを再インポートする際に役立ち、既存のアイテムを更新するか、それらを無視して新しいアイテムだけを追加するかを、ユーザーが選べます。
* **special_document** - アイテムのドキュメントを指定できます。「ファイルと添付ファイルのインポート」を参照してください。
* **special_attachments** - 添付ファイルを指定できます。「ファイルと添付ファイルのインポート」を参照してください。
* **special_comment_status** - アイテムに対するコメントを受け付けるかどうかを指定します。指定できる値は、openまたはclosedです。既定値はclosedです。

例：

```csv
name, special_item_status, special_comment_status
item uno, draft,   closed
item due, private, closed
item tre, publish, open
```

### ファイルと添付ファイルのインポート

CSV内のアイテムに関連するファイルもインポートしたい場合は、CSV内の特殊な列を使えます。

使用できる特殊な列は2つあります。`special_document`は、アイテムのドキュメントを設定します。`special_attachments`は、1つまたは複数の添付ファイルを追加します。

special_documentの値の先頭には、「url:」「file:」「text:」のいずれかを付ける必要があります。これが、ドキュメントのタイプを示します。

例：

```csv
name, special_document
An image,file:http://example.com/image.jpg
A youtube video,url:http://youtube.com/?w=123456
A text,text:This is a sample text
```

special_attachmentsの値は、ファイルの一覧です。複数の添付ファイルを追加する場合は、「複数値セル区切り文字」オプションで設定した区切り文字を使います。

どちらの場合も、完全なURL、またはファイル名だけでファイルを指定できます。ファイル名だけで指定する場合は、サーバー上のファイルの場所をTainacanに伝えるため、以下のオプションを設定してください。その後、FTPなどを使ってファイルを直接アップロードすると、Tainacanがそれらをアイテムに追加します。

例：

```csv
name, special_attachments
An image,http://example.com/image.jpg
Many images,http://example.com/image.jpg||http://example.com/image2.jpg||http://example.com/image3.jpg
Images uploaded via FTP,myfolder/image.jpg||myfolder/image2.jpg
```

## 処理中のメタデータの作成

CSVファイル内の列を、コレクション内のメタデータに対応付ける際に、「メタデータを作成」オプションを選ぶことができます。すると、インポーターは、ファイルの処理中にメタデータを自動的に作成します。

既定では、公開のテキスト型メタデータが作成されますが、CSVのヘッダーで、メタデータのタイプやその他の特性をTainacanに指定できます。

各列の名前を宣言する最初の行に、インポーターがmetadatum_idを作成するときに使う情報を追加できます。

メタデータに関する各情報は、パイプ文字「|」で区切ります。

最初の情報はメタデータ名、2番目はメタデータタイプでなければなりません。

例：

```csv
Name,Subject|taxonomy,Date of creation|date
```

標準で対応しているタイプは、次のとおりです。

* text
* textarea
* taxonomy - このタイプを使うと、新しいタクソノミーが作成されます。
* date - 値はYYYY-MM-DD形式で指定する必要があります。
* numeric
* relationship - 値は、関連するアイテムのIDでなければなりません。

タイプの後にキーワードを追加して、その他の特性を指定できます。

* multiple - 複数の値を持つことができます。
* required - 必須です。
* display_yes - 一覧に表示します。
* display_no - 既定では一覧に表示しません。
* display_never - 一覧には表示しません。
* status_public - すべての人に表示します。
* status_private - 編集者だけに表示します。
* collection_key_yes - このメタデータをコレクションキーに設定します。同じ値を持つ2つのアイテムは存在できません。

複数の特性を組み合わせた例：

```csv
Name,Subject|taxonomy|multiple|required,Internal code|numeric|required|collection_key_yes|status_private
```
