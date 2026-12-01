# ロールと権限

このドキュメントは、Tainacan 0.15以降のロールと権限の実装を説明します。それより前のバージョンについては、旧版の[権限](/ja/dev/permissions.md)を参照してください。

開発者が仕組みを理解するためのリファレンスであり、一般ユーザー向けのドキュメントを作成する際の基礎にもなります。

また、十分に文書化されていない、WordPressの権限確認の仕組みについても説明します。

## Tainacanの権限

Tainacanは、WordPressにいくつかの権限を追加します。2つのグループに分かれます。

### 全体の権限

リポジトリ全体に関する権限です。

```php
'manage_tainacan' => [
    'display_name' => __('Manage Tainacan', 'tainacan'),
    'description' => __('Manage all Tainacan features and all Collections', 'tainacan')
],
'tnc_rep_edit_users' => [
    'display_name' => __('Manage Users', 'tainacan'),
    'description' => __('Manage users roles and permissions', 'tainacan')
],
'tnc_rep_edit_collections' => [
    'display_name' => __('Create Collections', 'tainacan'),
    'description' => __('Create new collections to the repository and edit its details', 'tainacan'),
    'dependencies' => [
        'upload_files'
    ]
],
'tnc_rep_delete_collections' => [
    'display_name' => __('Delete Collections', 'tainacan'),
    'description' => __('Delete their own collections from the repository', 'tainacan')
],
'tnc_rep_edit_taxonomies' => [
    'display_name' => __('Create and edit taxonomies', 'tainacan'),
    'description' => __('Create new taxonomies and edit its terms', 'tainacan')
],
'tnc_rep_edit_others_taxonomies' => [
    'display_name' => __('Edit all Taxonomies', 'tainacan'),
    'description' => __('Edit all taxonomies and terms, including taxonomies created by other users', 'tainacan')
],
'tnc_rep_delete_taxonomies' => [
    'display_name' => __('Delete Taxonomies', 'tainacan'),
    'description' => __('Delete taxonomies', 'tainacan')
],
'tnc_rep_delete_others_taxonomies' => [
    'display_name' => __('Delete all Taxonomies', 'tainacan'),
    'description' => __('Delete all taxonomies and terms, including taxonomies created by other users', 'tainacan')
],
'tnc_rep_edit_metadata' => [
    'display_name' => __('Manage Repository Metadata', 'tainacan'),
    'description' => __('Create/edit metadata in repository level', 'tainacan')
],
'tnc_rep_edit_filters' => [
    'display_name' => __('Manage Repository Filters', 'tainacan'),
    'description' => __('Create/edit filters in repository level', 'tainacan')
],
'tnc_rep_delete_metadata' => [
    'display_name' => __('Delete Repository Metadata', 'tainacan'),
    'description' => __('Delete metadata in repository level', 'tainacan')
],
'tnc_rep_delete_filters' => [
    'display_name' => __('Delete Repository Filters', 'tainacan'),
    'description' => __('Delete filters in repository level', 'tainacan')
],
'tnc_rep_read_private_collections' => [
    'display_name' => __('View private collections', 'tainacan'),
    'description' => __('Access to view and browse private collections', 'tainacan')
],
'tnc_rep_read_private_taxonomies' => [
    'display_name' => __('View private taxonomies', 'tainacan'),
    'description' => __('Access to private taxonomies information', 'tainacan')
],
'tnc_rep_read_private_metadata' => [
    'display_name' => __('View private repository metadata', 'tainacan'),
    'description' => __('Access to private metadata in repository level', 'tainacan')
],
'tnc_rep_read_private_filters' => [
    'display_name' => __('View private repository filters', 'tainacan'),
    'description' => __('Access to private filters in repository level', 'tainacan')
],
'tnc_rep_read_logs' => [
    'display_name' => __('View Logs', 'tainacan'),
    'description' => __('Access to activities logs. Note that activity logs might contain information on private collections, items and metadata.', 'tainacan')
],
```

*（一覧の取得元：`src/classes/class-tainacan-roles.php`）*

### コレクションの権限

各コレクションは、独自の権限の組を持ちます。`%d`は、コレクションのIDです。

```php
'manage_tainacan_collection_%d' => [
    'display_name' => __('Manage Collection', 'tainacan'),
    'description' => __('Manage all collection settings, items, metadata, filters, etc.', 'tainacan')
],
'tnc_col_%d_edit_users' => [
    'display_name' => __('Edit users permissions', 'tainacan'),
    'description' => __('Configure which roles and users have permission to perform actions in this collection', 'tainacan')
],
'tnc_col_%d_bulk_edit' => [
    'display_name' => __('Bulk edit items', 'tainacan'),
    'description' => __('Access to the Bulk edit items feature.', 'tainacan')
],
'tnc_col_%d_edit_metadata' => [
    'display_name' => __('Manage metadata', 'tainacan'),
    'description' => __('Create/edit metadata in this collection', 'tainacan')
],
'tnc_col_%d_edit_filters' => [
    'display_name' => __('Manage filters', 'tainacan'),
    'description' => __('Create/edit filters in this collection', 'tainacan')
],
'tnc_col_%d_delete_metadata' => [
    'display_name' => __('Delete metadata', 'tainacan'),
    'description' => __('Delete metadata in this collection', 'tainacan')
],
'tnc_col_%d_delete_filters' => [
    'display_name' => __('Delete filters', 'tainacan'),
    'description' => __('Delete filters in this collection', 'tainacan')
],
'tnc_col_%d_read_private_metadata' => [
    'display_name' => __('View private metadata', 'tainacan'),
    'description' => __('Access private metadata in this collection', 'tainacan')
],
'tnc_col_%d_read_private_filters' => [
    'display_name' => __('View private filters', 'tainacan'),
    'description' => __('Access private filters in this collection', 'tainacan')
],
'tnc_col_%d_read_private_items' => [
    'display_name' => __('View private items', 'tainacan'),
    'description' => __('Access to view private items in this collection', 'tainacan')
],
'tnc_col_%d_edit_items' => [
    'display_name' => __('Edit items', 'tainacan'),
    'description' => __('Create and edit items in this collection', 'tainacan'),
    'dependencies' => [
        'upload_files'
    ]
],
'tnc_col_%d_publish_items' => [
    'display_name' => __('Publish items', 'tainacan'),
    'description' => __('Publish items in this collection', 'tainacan'),
    'dependencies' => [
        'upload_files'
    ]
],
'tnc_col_%d_edit_others_items' => [
    'display_name' => __('Edit others items', 'tainacan'),
    'description' => __('Edit items created by other users in this collection', 'tainacan'),
    'dependencies' => [
        'upload_files'
    ]
],
'tnc_col_%d_edit_published_items' => [
    'display_name' => __('Edit published items', 'tainacan'),
    'description' => __('Edit items in this collection after they are published', 'tainacan'),
    'dependencies' => [
        'upload_files'
    ]
],
'tnc_col_%d_delete_items' => [
    'display_name' => __('Delete items', 'tainacan'),
    'description' => __('Delete items in this collection', 'tainacan'),
],
'tnc_col_%d_delete_others_items' => [
    'display_name' => __('Delete others items', 'tainacan'),
    'description' => __('Delete items created by other users in this collection', 'tainacan'),
],
'tnc_col_%d_delete_published_items' => [
    'display_name' => __('Delete published items', 'tainacan'),
    'description' => __('Delete items in this collection after they are published', 'tainacan'),
],

```

*（一覧の取得元：`src/classes/class-tainacan-roles.php`）*

### 特別な権限

ほかの権限より優先する、特別な権限があります。

* `manage_tainacan`：この権限がある場合、`tnc_`で始まるすべての権限の確認は、`true`を返します。リポジトリとコレクションの両方の権限が含まれます。この権限を持つユーザーやロールは、「Tainacan管理者」と見なされます。
* `manage_tainacan_collection_%d`：対象のコレクションについてこの権限がある場合、`tnc_col_%s`で始まるすべての権限の確認は、`true`を返します。`%d`は、コレクションのIDです。この権限を持つユーザーやロールは、コレクション管理者であり、そのコレクションのすべての操作を行えます。
* `tnc_col_all_*`（すべてのコレクションの権限）：`tnc_col_%d`で始まる権限には、それぞれ、すべてのコレクションに適用する`tnc_col_all`権限があります。たとえば、`tnc_col_all_edit_items`があれば、`%d`をどの番号に置き換えた`tnc_col_%d_edit_items`の確認でも、`true`を返します。今後作成するコレクションも含め、すべてのコレクションに権限を割り当てる方法です。
* `manage_tainacan_collection_all`：上と同じ考え方です。この権限があれば、どのコレクションIDの、どのコレクション権限の確認でも、`true`を返します。すべてのコレクションのすべての操作を行えますが、ほかのリポジトリ権限は持たない場合があります。
* コレクションの所有者：`tnc_col_%d`権限を確認するとき、Tainacanは、ユーザーがそのコレクションの所有者（作成者）かを確認します。所有者であれば、その権限を持っていなくても、`true`を返します。つまり、自分のコレクションについては、すべてのユーザーに`manage_tainacan_collection_%d`が自動的に付与されたように動作します。

また、WordPress標準の`edit_users`権限があるユーザーは、常に`tnc_rep_edit_users`も持ちます。

## 既定のロール

既定では、WordPressの**管理者**と**編集者**に、`manage_tainacan`権限を付与します。

また、Tainacanは、次の権限を持つ3つのロールを作成します。

```php

'tainacan-administrator' => [
    'slug' => 'tainacan-administrator',
    'display_name' => 'Tainacan Administrator',
    'caps' => [
        'manage_tainacan' => true
    ]
],
'tainacan-editor' => [
    'slug' => 'tainacan-editor',
    'display_name' => 'Tainacan Editor',
    'caps' => [
        'tnc_rep_edit_collections' => true,
        'tnc_rep_delete_collections' => true,
        'tnc_rep_edit_taxonomies' => true,
        'tnc_rep_edit_others_taxonomies' => true,
        'tnc_rep_delete_taxonomies' => true,
        'tnc_rep_delete_others_taxonomies' => true,
        'tnc_rep_edit_metadata' => true,
        'tnc_rep_edit_filters' => true,
        'tnc_rep_delete_metadata' => true,
        'tnc_rep_delete_filters' => true,
        'tnc_rep_read_private_collections' => true,
        'tnc_rep_read_private_taxonomies' => true,
        'tnc_rep_read_private_metadata' => true,
        'tnc_rep_read_private_filters' => true,
        'tnc_rep_read_logs' => true,
        'manage_tainacan_collection_all' => true
    ]
],
'tainacan-author' => [
    'slug' => 'tainacan-author',
    'display_name' => 'Tainacan Author',
    'caps' => [
        'tnc_rep_edit_collections' => true,
        'tnc_rep_edit_taxonomies' => true,
        'tnc_rep_read_private_collections' => true,
        'tnc_rep_read_private_taxonomies' => true,
        'tnc_rep_read_private_metadata' => true,
        'tnc_rep_read_private_filters' => true,
    ]
],

```

## 権限の確認

各エンティティ（`Tainacan\Entities\Entity`のインスタンス）には、権限を確認するメソッドがあります。

* `can_edit([$user])`：ユーザーがエンティティを編集できるかを確認します。
* `can_delete([$user])`：ユーザーがエンティティを削除できるかを確認します。
* `can_read([$user])`：ユーザーがエンティティを閲覧できるかを確認します。
* `can_publish([$user])`：ユーザーがエンティティを公開できるかを確認します。

すべてのメソッドは、任意の`$user`引数を受け取ります。`$user`を省略すると、現在のユーザーを確認します。`$user`を指定すると、指定したユーザーが、その操作を行えるかを確認します。

これらのメソッドは、Tainacanのすべてのルールを考慮します。例を挙げます。

* アイテムが公開されていても、所属するコレクションが公開か非公開か、ユーザーに適切な`read_private_*`権限があるかも確認します。
* フィルターがリポジトリのものかコレクションのものかを判断し、適切な権限を確認して、ユーザーが閲覧・編集できるかを決めます。

そのため、これが推奨される権限確認の方法です。権限名を把握しておく必要もありません。

たとえば、`$item`がItemエンティティの場合は、次のようにします。

```php
// this
current_user_can( 'tnc_col_' . $item->get_collection_id() . '_edit_item', $item->get_id() );

// is the same as:
current_user_can( $item->get_capabilities()->edit_post, $item->get_id() );

// which is the same as simply
$item->can_edit();

```

エンティティのメソッドを使う、もう1つの利点は、匿名ユーザーにも対応することです。`current_user_can()`は、公開アイテムの閲覧を確認する場合でも、未ログインなら常に`false`を返します。`$item->can_read()`は、アイテムが公開されていれば、未ログインでも`true`を返します。

## !!! 権限確認に関する重要な注意 !!!

`insert`や`fetch`などのリポジトリのメソッドは、**ユーザーの権限を確認しません**。リポジトリからのアイテムの取得や挿入では、Tainacanは確認を行わないため、未ログインでも非公開アイテムを返したり、アイテムを挿入したりする場合があります。

取得、挿入、更新、作成、削除を行う場合は、操作を実行する前に、**自分のコードで権限を確認する必要があります**。

APIのエンドポイントは、適切に権限を確認します。

**例外が2つあります。**

アイテムやコレクションなどを取得する際、クエリに`post_status`を指定しなければ、WordPressは、その投稿タイプに対する現在のユーザーの`read_private_post`権限を確認します。公開投稿を返し、非公開投稿を含めるかは、ユーザーの権限に応じて決めます。

まとめると、次のとおりです。

* 必要な`post_status`を指定せずにエンティティを検索すると、権限を確認し、現在のユーザーが閲覧できる投稿だけを返します。ユーザーが閲覧できるすべての対象を返すには、この方法を使います。
* `post_status`を指定すると、現在のユーザーの権限に関係なく、投稿を返します。非公開投稿を検索する場合は、事前にユーザーの権限を確認する必要があります。APIのエンドポイントは、非公開のpost_statusを指定したのに適切な権限がなければ、リクエストを遮断します。

2つ目の例外は、`post_status`も`collection`も指定せず、アイテムを取得する場合です。リポジトリ全体の表示で、すべてのコレクションの全アイテムを取得したい場合が該当します。

この場合、Tainacanは、コレクションごとに権限を確認し、現在のユーザーが閲覧できるアイテムだけを返します。アイテムの公開・非公開に加え、非公開コレクション内の公開アイテムも考慮します。

繰り返しますが、`post_status`を明示的に指定すれば、確認を行わず、そのステータスのすべてのアイテムを返します。

## 実装方法

タームを除く、すべてのTainacanエンティティ（コレクション、アイテム、メタデータ、フィルター、ログ、タクソノミー）は、特定のカスタム投稿タイプの投稿として保存します。

各投稿タイプの権限の組は、各エンティティの`get_capabilities()`メソッドで取得できます。

明示的に宣言するものと、WordPressの`register_post_type()`に`capability_type`引数を渡して、自動生成するものがあります。

たとえば、コレクションの権限は`get_capabilities()`メソッドで宣言し、メタデータの権限は、クラスの`capability_type`属性を使って自動生成します。

カスタム投稿タイプの権限に慣れていなければ、[register_post_typeのドキュメント](https://developer.wordpress.org/reference/functions/register_post_type/)と[こちらの記事](http://justintadlock.com/archives/2010/07/10/meta-capabilities-for-custom-post-types)が、出発点になります。

タクソノミーの権限を、`classes/entities/class-tainacan-taxonomy.php`から見てみましょう。

```php
    public function get_capabilities() {

		return (object) [
			// meta
			'edit_post' => "tnc_rep_edit_taxonomy",
			'read_post' => "tnc_rep_read_taxonomy",
			'delete_post' => "tnc_rep_delete_taxonomy",

			// primitive
			'edit_posts' => "tnc_rep_edit_taxonomies",
			'edit_others_posts' => "tnc_rep_edit_others_taxonomies",
			'publish_posts' => "tnc_rep_edit_taxonomies",
			'read_private_posts' => "tnc_rep_read_private_taxonomies",
			'read' => "read",
			'delete_posts' => "tnc_rep_delete_taxonomies",
			'delete_private_posts' => "tnc_rep_delete_taxonomies",
			'delete_published_posts' => "tnc_rep_delete_taxonomies",
			'delete_others_posts' => "tnc_rep_delete_others_taxonomies",
			'edit_private_posts' => "tnc_rep_edit_taxonomies",
			'edit_published_posts' => "tnc_rep_edit_taxonomies",
			'create_posts' => "tnc_rep_edit_taxonomies"
		];

	}
```

多くの権限に、同じ`tnc_rep_edit_taxonomies`が設定されている点に注目してください。これは、仕組みを少し簡略化し、この権限を持つユーザーが、編集だけでなく、公開や公開済みタクソノミーの編集もできるようにしているためです。現在のTainacanでは、これらを分ける必要がありません。将来、必要になれば、操作ごとに権限を分ける可能性があります。

アイテムの権限は、所属するコレクションのIDを含むため、動的に生成します。そのため、コレクションのエンティティで、次のように宣言します。

```php
	function get_items_capabilities() {

		$id = $this->get_id();

		return (object) [
			// meta
			'edit_post' => "tnc_col_{$id}_edit_item",
			'read_post' => "tnc_col_{$id}_read_item",
			'delete_post' => "tnc_col_{$id}_delete_item",

			// primitive
			'edit_posts' => "tnc_col_{$id}_edit_items",
			'edit_others_posts' => "tnc_col_{$id}_edit_others_items",
			'publish_posts' => "tnc_col_{$id}_publish_items",
			'read_private_posts' => "tnc_col_{$id}_read_private_items",
			'read' => "read",
			'delete_posts' => "tnc_col_{$id}_delete_items",
			'delete_private_posts' => "tnc_col_{$id}_delete_items",
			'delete_published_posts' => "tnc_col_{$id}_delete_published_items",
			'delete_others_posts' => "tnc_col_{$id}_delete_others_items",
			'edit_private_posts' => "tnc_col_{$id}_edit_others_items",
			'edit_published_posts' => "tnc_col_{$id}_edit_published_items",
			'create_posts' => "tnc_col_{$id}_edit_items"
		];
	}
```

## Tainacanが権限確認にフックする方法

ルールの大部分は、`src/classes/class-tainacan-roles.php`にあります。

主なフックは2つです。

1. `user_has_cap`へのフック：`user_can()`や`current_user_can()`が呼び出されると、WordPressはユーザーが対象の権限を持つか確認します。このフックで確認を変更し、前述の特別な権限を実装します。たとえば、`manage_tainacan`権限があるかを確認し、あれば、`tnc_`で始まるすべての権限の確認にtrueを返すのは、この部分です。

2. `map_meta_cap`へのフック：メタ権限の確認にフックし、フィルターとメタデータの権限確認のルールを適用します。フィルターやメタデータが、リポジトリとコレクションのどちらに属するかを確認し、対応する権限に変換します。たとえば、リポジトリなら`tnc_rep_edit_filters`、IDが12のコレクションなら`tnc_col_12_edit_filters`です。

アイテムのリポジトリ（`src/classes/repository/class-tainacan-items.php`）も、`map_meta_cap`フィルターにフックを追加します。`can_read`メタ権限の確認を拡張し、アイテムが属するコレクションの公開状態を確認します。公開アイテムでも、非公開コレクションに属する場合があるため、このフックで、`can_read`がその点を考慮するようにします。

## WordPressの権限確認の流れ

このセクションは、開発者がWordPressの権限確認を理解し、前述のフックの使い方を把握するための説明です。

まず、メタ権限について説明します。

### メタ権限

**メタ権限（metacaps）**は、状況に基づいて権限を確認するための権限です。どのユーザーやロールも、この権限そのものは持ちません。状況を確認し、実際に確認すべき基本権限を返すためだけに使います。

例：

`$post_ID `があり、現在のユーザーがその投稿を編集できるかを確認する場合は、次のようにします。

```php
current_user_can('edit_post', $post_ID);
```

メタ権限の確認では、常に1つ以上の追加パラメーターを渡します。これが、確認の状況です。

WordPressは、次のような点を確認します。

* 現在のユーザーは、この投稿の作成者か。
* この投稿は、すでに公開されているか。
* この投稿は、非公開か。

答えに応じて、対応する基本権限を確認します。

* 現在のユーザーが投稿の作成者なら、`edit_posts`（複数形に注意）を確認し、そうでなければ`edit_other_posts`を確認します。
* 公開済みなら、`edit_published_posts`を確認します。
* 非公開なら、`edit_private_posts`を確認します。

つまり、メタ権限は**実体のない権限**であり、**状況に応じて**、実際の**基本権限**に**変換**されます。

各カスタム投稿タイプには、3つのメタ権限があります。

* read_post
* edit_post
* delete_post

### 処理の流れ

メタ権限を理解したところで、処理の流れを見ていきましょう。

`current_user_can()`または`user_can()`を呼び出すと、最終的にWordPressは、[`WP_User::has_cap`](https://developer.wordpress.org/reference/classes/wp_user/has_cap/)を呼び出します。

最初にこのメソッドは、確認対象の`$cap`を、[`map_meta_cap`](https://developer.wordpress.org/reference/functions/map_meta_cap/)に渡します。この関数は、`$cap`がmeta_capかを確認し、追加パラメーターの状況に応じて、前述の点を確認します。その後、確認すべき`one or more`の権限を返します。

カスタム投稿タイプを登録するとき、`map_meta_cap`を`true`にすると、WordPressは、登録済み投稿タイプのメタ権限だと認識し、一般的なメタ権限を引数として、再び`map_meta_cap`を呼び出します。Tainacanのすべての投稿タイプは、この方法で登録しています。

たとえば、`movies`という投稿タイプに、`edit_post => edit_movie`というメタ権限を登録すると、`edit_post`を引数として、再び`map_meta_cap`を呼び出します。

再度呼び出された`map_meta_cap`は、「ユーザーが作成者か」「公開済みか」などを確認します。対象の投稿がカスタム投稿タイプに属することを踏まえて、その投稿タイプに登録された権限を取得し、対応する基本権限を`WP_User::has_cap`に返します。

`movies`の場合は、`edit_others_movies`などです。タクソノミーの投稿タイプの場合は、前述の定義のように、`edit_others_posts`に登録されたものが、`tnc_rep_edit_others_taxonomies`です。

`map_meta_cap`の最後では、戻り値を、同名の`map_meta_cap`フィルターにも通します。これにより、メタ権限を追加したり、標準のメタ権限の動作を変更したりできます。フィルター、メタデータ、アイテムの権限で、この仕組みを使います。

最後に、`WP_User::has_cap`は、`map_meta_cap`の戻り値を受け取り、確認すべきすべての権限が、ユーザーの権限の配列に存在するかを調べます。この確認は、`user_has_cap`フィルターを通るため、確認方法や戻り値を変更できます。ここにフックすることで特別な権限を実装し、直接その権限が付与されていなくても、trueを返せるようにします。

**処理の流れのまとめ：**

1. `current_user_can($cap, $context)`を呼び出します。`$context`は、通常はオブジェクトのIDです。

2. `WP_User::has_cap()`を呼び出します。

3. `$cap`を`map_meta_cap()`に渡します。

4. `$cap`がメタ権限かを確認し、状況に応じて、確認すべき基本権限の配列を返します。
4.1 $capがカスタム投稿タイプのメタ権限なら、`map_meta_cap`は、投稿タイプのメタ権限（`read_post`、`edit_post`、`delete_post`）のいずれかを渡して、自分自身を再び呼び出します。
4.2 2回目の呼び出しでは、これらのメタ権限の通常の確認を行い、その投稿タイプの対応する基本権限を返します。

5. `map_meta_cap`の戻り値は、`map_meta_cap`フィルターを通ります。

6. `WP_User::has_cap()`は、`map_meta_cap`が返したすべての権限が、ユーザーの権限一覧に存在するかを確認して処理を終えます。この確認は、`user_has_cap`フィルターを通ります。
