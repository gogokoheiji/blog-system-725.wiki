[![er](https://user-images.githubusercontent.com/39422733/43244074-537ce6d0-90e4-11e8-9341-4d84b88955e5.png)](https://user-images.githubusercontent.com/39422733/43244074-537ce6d0-90e4-11e8-9341-4d84b88955e5.png)

# ブログテーブル（blog）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ステータス | INT(11) | | データのステータスを管理する |
| client_id | クライアントID | bigint(20) | FK | データのクライアントIDを管理し、clientテーブルのidと紐付けられている |
| blog_title | ブログタイトル | varchar(100) | | データのブログタイトルを管理する |
| blog_description | ブログの説明 | varchar(500) | | データのブログの説明を管理する |
| blog_keywords | ブログのキーワード | varchar(500) | | データのブログのキーワードを管理する |
| blog_author_name | 投稿者名 | varchar(500) | | データの投稿者名を管理する |
| blog_header_image | ヘッダーイメージ | mediumblob | | データのヘッダーイメージ(バイナリファイル)を管理する |
| blog_header_image_ext | ヘッダーイメージファイル拡張子 | varchar(10) | | データのヘッダーイメージファイル拡張子を管理する |
| blog_favicon_image | favicon.ico | mediumblob | | データのfavicon.ico(バイナリファイル)を管理する |
| blog_favicon_image_ext | favicon.icoファイル拡張子 | varchar(10) | | データのfavicon.icoファイル拡張子を管理する |
| blog_favicon180_image | apple-touch-icon-180x180.png | mediumblob | | データのapple-touch-icon-180x180.png(バイナリファイル)を管理する |
| blog_favicon180_image_ext | apple-touch-icon-180x180.pngファイル拡張子 | varchar(10) | | データのapple-touch-icon-180x180.pngファイル拡張子を管理する |
| blog_default_eye_catch_image | デフォルトアイキャッチ画像 | mediumblob | | データのデフォルトアイキャッチ画像(バイナリファイル)を管理する |
| blog_default_eye_catch_image_ext | デフォルトアイキャッチ画像ファイル拡張子 | varchar(10) | | データのデフォルトアイキャッチ画像ファイル拡張子を管理する |
| analytics_ua_code | Google Analyticsコード | varchar(50) | | Google Analyticsコードを管理する |
| created_at | 登録日時 | datetime | | データの登録日時を管理する |
| updated_at | 更新日時 | datetime | | データの更新日時を管理する |

# ブログエントリーテーブル（blog_entry）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ステータス | INT(11) |  | データのステータスを管理する |
| client_id | クライアントID | bigint(20) | FK | データのクライアントIDを管理し、clientテーブルのidと紐付けられている |
| blog_id | ブログID | bigint(20) | FK | データのブログIDを管理し、blogテーブルのidと紐付けられている |
| blog_entry_code | ブログエントリーコード | bigint(20) |  | データのブログエントリーコードを管理する |
| title | 記事タイトル | varchar(200) |  | データの記事タイトルを管理する |
| contents | 記事本文 | mediumtext |  | データの記事本文を管理する |
| posting_date | 投稿日時 | datetime |  | データの投稿日時を管理する |
| seo_title | SEOタイトル | varchar(200) |  | データのSEOタイトルを管理する |
| seo_description | SEO DESCRIPTION | varchar(500) |  | データのSEO DESCRIPTIONを管理する |
| seo_keywords | SEO KEYWORDS | varchar(200) |  | データのSEO KEYWORDSを管理する |
| slug | SLUG | varchar(50) |  | データのSLUGを管理する |
| eye_catch_image | アイキャッチ画像 | mediumblob |  | データのアイキャッチ画像(バイナリファイル)を管理する |
| eye_catch_image_ext | アイキャッチ画像ファイル拡張子 | varchar(10) |  | データのアイキャッチ画像ファイル拡張子を管理する |
| view_count | ページビューカウント | bigint(20) |  | データのページビューカウントを管理する |
| created_at | 登録日時 | datetime |  | データの登録日時を管理する |
| updated_at | 更新日時 | datetime |  | データの更新日時を管理する |

# ブログエントリーイメージテーブル（blog_entry_image）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| client_id | クライアントID | bigint(20) | FK | データのクライアントIDを管理し、clientテーブルのidと紐付けられている |
| blog_id | ブログID | bigint(20) | FK | データのブログIDを管理し、blogテーブルのidと紐付けられている |
| blog_entry_id | ブログエントリーID | bigint(20) | FK | データのブログエントリーIDを管理し、blog_entryテーブルのidと紐付けられている |
| image_code | イメージコード | varchar(16) |  | データのイメージコードを管理する |
| image | 画像 | mediumblob |  | データの画像(バイナリファイル)を管理する |
| image_ext | 画像ファイル拡張子 | varchar(10) |  | データの画像ファイル拡張子を管理する |
| created_at | 登録日時 | datetime |  | データの登録日時を管理する |
| updated_at | 更新日時 | datetime |  | データの更新日時を管理する |

# ブログカテゴリーマスターテーブル（blog_category_master）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ステータス | INT(11) |  | データのステータスを管理する |
| client_id | クライアントID | bigint(20) | FK | データのクライアントIDを管理し、clientテーブルのidと紐付けられている |
| blog_id | ブログID | bigint(20) | FK | データのブログIDを管理し、blogテーブルのidと紐付けられている |
| blog_category_code | カテゴリーコード | bigint(20) |  | データのカテゴリーコードを管理する |
| blog_category_slug | スラッグ | varchar(50) |  | データのスラッグを管理する |
| category_name | カテゴリー名 | varchar(200) |  | データのカテゴリー名を管理する |
| sort_order | 表示順序 | int(11) |  | データの表示順序を管理する |
| created_at | 登録日時 | datetime |  | データの登録日時を管理する |
| updated_at | 更新日時 | datetime |  | データの更新日時を管理する |

# ブログカテゴリーテーブル（blog_category）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ステータス | INT(11) |  | データのステータスを管理する |
| client_id | クライアントID | bigint(20) | FK | データのクライアントIDを管理し、clientテーブルのidと紐付けられている |
| blog_id | ブログID | bigint(20) | FK | データのブログIDを管理し、blogテーブルのidと紐付けられている |
| blog_entry_id | ブログエントリーID | bigint(20) | FK | データのブログエントリーIDを管理し、blog_entryテーブルのidと紐付けられている |
| blog_category_master_id | ブログカテゴリーマスターID | bigint(20) | FK | データのブログカテゴリーマスターIDを管理し、blog_category_masterテーブルのidと紐付けられている |
| created_at | 登録日時 | datetime |  | データの登録日時を管理する |
| updated_at | 更新日時 | datetime |  | データの更新日時を管理する |

# クライアントテーブル（client）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ステータス | INT(11) |  | データのステータスを管理する |
| client_code | クライアントコード | varchar(12) |  | データのクライアントコードを管理する |
| client_name | クライアント名 | varchar(400) |  | データのクライアント名を管理する |
| mail_address | メールアドレス | varchar(500) |  | データのメールアドレスを管理する |
| password | パスワード | varchar(60) |  | データのパスワードを管理する |
| client_profile | クライアントプロフィール | mediumtext |  | データのクライアントプロフィールを管理する |
| client_profile_image | クライアントプロフィール画像 | mediumblob |  | データのクライアントプロフィール画像(バイナリファイル)を管理する |
| client_profile_image_ext | クライアントプロフィール画像ファイル拡張子 | varchar(10) |  | データのクライアントプロフィール画像ファイル拡張子を管理する |
| client_copyright | クライアントコピーライト | varchar(50) |  | データのクライアントコピーライトを管理する |
| created_at | 登録日時 | datetime |  | データの登録日時を管理する |
| updated_at | 更新日時 | datetime |  | データの更新日時を管理する |

# クライアントオートログインテーブル（client_auto_login）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ステータス | INT(11) |  | データのステータスを管理する |
| client_id | クライアントID | bigint(20) | FK | データのクライアントIDを管理し、clientテーブルのidと紐付けられている |
| c_key | 暗号キー | varchar(40) |  | データの暗号キーを管理する |
| expire | 有効期限 | datetime |  | データの有効期限を管理する |
| created_at | 登録日時 | datetime |  | データの登録日時を管理する |
| updated_at | 更新日時 | datetime |  | データの更新日時を管理する |

# ブログエントリーコードシークエンステーブル（blog_entry_code_sequence）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| client_id | クライアントID | bigint(20) | FK | データのクライアントIDを管理し、clientテーブルのidと紐付けられている |
| blog_id | ブログID | bigint(20) | FK | データのブログIDを管理し、blogテーブルのidと紐付けられている |
| sequence | 順序 | bigint(20) |  | データの順序を管理する |
| created_at | 登録日時 | datetime |  | データの登録日時を管理する |
| updated_at | 更新日時 | datetime |  | データの更新日時を管理する |

# ブログカテゴリーコードシーケンステーブル（blog_category_code_sequence）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| client_id | クライアントID | bigint(20) | FK | データのクライアントIDを管理し、clientテーブルのidと紐付けられている |
| blog_id | ブログID | bigint(20) | FK | データのブログIDを管理し、blogテーブルのidと紐付けられている |
| sequence | 順序 | bigint(20) |  | データの順序を管理する |
| created_at | 登録日時 | datetime |  | データの登録日時を管理する |
| updated_at | 更新日時 | datetime |  | データの更新日時を管理する |