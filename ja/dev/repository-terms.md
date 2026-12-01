# ターム

タームはWordPressのタームです。Tainacanのタクソノミー用に作成されたWordPressのタクソノミー`tnc_tax_{id}`に属します。投稿ではなく、`fetch()`は`WP_Query`の引数を受け取りません。リポジトリは`tainacan_terms()`です。語彙自体は[タクソノミー](/ja/dev/repository-taxonomies.md)です。

## 作成

`set_taxonomy()`には、`$taxonomy->get_db_identifier()`で取得したWordPressのタクソノミースラッグを渡します。`set_name()`でタームの名前を設定します。タクソノミーが階層構造を持つ場合、`set_parent()`には親タームのIDを渡します。

```php
$term = new \Tainacan\Entities\Term();
$term->set_name( 'Drama' );
$term->set_taxonomy( $taxonomy->get_db_identifier() );

if ( $term->validate() ) {
	$term = tainacan_terms()->insert( $term );
}
```

`term_exists()`は、挿入前に語彙を確認します。ターム名と、タクソノミーのID、スラッグ、またはエンティティを渡してください。

`delete()`はタームを削除します。完全削除のフラグは影響しません。タームはゴミ箱に移動されず、常に削除されます。

## 読み取り

第1引数は[`get_terms()`](https://developer.wordpress.org/reference/functions/get_terms/ ":ignore")に従います。第2引数はタクソノミーで、ID、タクソノミーのエンティティ、またはそれらの一覧を指定します。結果はタームのエンティティの配列です。第1引数が数値の場合はタームIDを表し、1つのタームを返します。

```php
$terms = tainacan_terms()->fetch(
	array(
		'hide_empty' => false,
		'name'       => 'Drama',
	),
	$taxonomy
);
```

アイテムにタームを割り当てるには、タクソノミー型のメタデータを通じてタームIDを保存します。[アイテムのメタデータ](/ja/dev/repository-item-metadata.md#複数値とターム)を参照してください。

## クラスリファレンス

[リポジトリ（英語）](/dev/phpdoc/classes/Tainacan/Repositories/Terms.md) · [エンティティ（英語）](/dev/phpdoc/classes/Tainacan/Entities/Term.md) · [内部API](/ja/dev/internal-api.md)
