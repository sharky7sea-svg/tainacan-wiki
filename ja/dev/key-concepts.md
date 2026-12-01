# 基本概念

製品を使う人にとっての用語の意味（リポジトリを利用する際のコレクション、アイテム、タクソノミーとは何か）は、[基本概念](/ja/general-concepts)で説明しています。このページでは、これらの用語とWordPressでの保存方法、PHPのリポジトリとの対応を示します。レコードの作成と読み取りについては[内部API](/ja/dev/internal-api.md)を参照してください。REST API、管理アプリケーション、バックグラウンド処理については[アーキテクチャ](/ja/dev/architecture.md)で説明しています。

## 保存方法

| 概念 | 保存先 | リポジトリ |
| --- | --- | --- |
| コレクション | 投稿タイプ`tainacan-collection` | `tainacan_collections()` |
| メタデータ | 投稿タイプ`tainacan-metadatum` | `tainacan_metadata()` |
| メタデータセクション | 投稿タイプ`tainacan-metasection` | `tainacan_metadata_sections()` |
| アイテム | 投稿タイプ`tnc_col_{id}_item` | `tainacan_items()` |
| アイテムのメタデータ値 | 投稿メタ、タームとの関連付け、またはアイテムのコアプロパティ | `tainacan_item_metadata()` |
| フィルター | 投稿タイプ`tainacan-filter` | `tainacan_filters()` |
| タクソノミー | 投稿タイプ`tainacan-taxonomy` | `tainacan_taxonomies()` |
| ターム | タクソノミー`tnc_tax_{id}`内のターム | `tainacan_terms()` |

`{id}`はコレクションIDまたはタクソノミーIDです。コレクションを保存すると`tnc_col_{id}_item`が登録されます。タクソノミーを保存すると`tnc_tax_{id}`が登録されます。

## 関係

アイテムは1つのコレクションに属します。コレクションが、そのアイテムの投稿タイプになります。

メタデータ（metadatum）はフィールドの定義です。あるアイテムにおけるそのフィールドの値は、別のオブジェクトである`Item_Metadata_Entity`として扱われ、`tainacan_item_metadata()`を通じて書き込まれます。タイトルと説明は、アイテムのプロパティであると同時に、コアメタデータでもあります。

コレクションIDが`default`のメタデータは、リポジトリのメタデータです。`tainacan_metadata()->fetch_by_collection()`は、これをすべてのコレクションに含めます。子コレクションは親のメタデータとフィルターを継承し、独自のものを追加できます。

タクソノミーは共有されます。コレクションは、`Tainacan\Metadata_Types\Taxonomy`タイプのメタデータを通じてタクソノミーを使用します。そのメタデータの値は、1つまたは複数のタームIDです。

フィルターは、1つのメタデータに結び付いたファセット検索の操作部品です。アイテムを読み込むクエリそのものではありません。アイテムのクエリは、`tainacan_items()->fetch()`を通じて実行します。

## 拡張ポイント

メタデータタイプは、`Tainacan\Metadata_Types\Text`など、ある種類のフィールドを定義するPHPクラスです。フィルタータイプは、`Tainacan\Filter_Types\Selectbox`など、検索の操作部品を定義するPHPクラスです。それぞれに管理画面用のWebコンポーネントがあります。プラグインから、さらにタイプを登録できます。[メタデータタイプの作成](/ja/dev/creating-metadata-type.md)と[フィルタータイプの作成（原文未執筆）](/ja/dev/creating-filters-type.md)を参照してください。
