[![er](https://user-images.githubusercontent.com/39422733/43244074-537ce6d0-90e4-11e8-9341-4d84b88955e5.png)](https://user-images.githubusercontent.com/39422733/43244074-537ce6d0-90e4-11e8-9341-4d84b88955e5.png)

# ブログテーブル（blog）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ステータス | INT(11) | | データのステータスを管理する |
| client_id | クライアントID | bigint(20) | FK | データのクライアントIDを管理する |
| blog_title | ブログタイトル | varchar(100) | | データのブログタイトルを管理する |
| blog_description | ブログ説明 | varchar(500) | | データのブログ説明を管理する |
| blog_keywords | ブログキーワード | varchar(500) | | データのブログキーワードを管理する |
| blog_author_name | ブログ著者名 | varchar(500) | | データのブログ著者名を管理する |
| blog_header_image | ブログヘッダー画像 | mediumblob | | データのブログヘッダー画像を管理する |
| blog_header_image_ext | ブログヘッダー画像ファイル名 | varchar(10) | | データのブログヘッダー画像ファイル名を管理する |
| blog_favicon_image | ファビコン画像 | mediumblob | | データのファビコン画像を管理する |
| blog_favicon_image_ext | ファビコン画像ファイル名 | varchar(10) | | データのファビコン画像ファイル名を管理する |
| blog_favicon180_image | ファビコン画像180 | mediumblob | | データのファビコン画像180を管理する |
| blog_favicon180_image_ext | ファビコン画像180ファイル名 | varchar(10) | | データのファビコン画像180ファイル名を管理する |
| blog_default_eye_catch_image | アイキャッチ画像 | mediumblob | | データのアイキャッチ画像を管理する |
| blog_default_eye_catch_image_ext | アイキャッチ画像ファイル名 | varchar(10) | | データのアイキャッチ画像ファイル名を管理する |
| analytics_ua_code | アナリティクスコード | varchar(50) | | データのアナリティクスコードを管理する |
| created_at | 登録日時 | datetime | | データの登録日時を管理する |
| updated_at | 更新日時 | datetime | | データの更新日時を管理する |

# ブログテーブル（blog_entry）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ステータス | INT(11) |  | データのステータスを管理する |
| client_id | クライアントID | bigint(20) | FK | データのクライアントIDを管理する |
| blog_id | ブログID | bigint(20) | FK | データのブログIDを管理する |
| blog_entry_code | ブログエントリーコード | bigint(20) |  | データのブログエントリーコードを管理する |
| title | タイトル | varchar(200) |  | データのタイトルを管理する |
| contents | 本文 | mediumtext |  | データの本文を管理する |
| posting_date | 投稿日時 | datetime |  | データの投稿日時を管理する |
| seo_title | SEOタイトル | varchar(200) |  | データのSEOタイトルを管理する |
| seo_description | SEOディスクリプション | varchar(500) |  | データのSEOディスクリプションを管理する |
| seo_keywords | SEOキーワード | varchar(200) |  | データのSEOキーワードを管理する |
| slug | スラッグ | varchar(50) |  | データのスラッグを管理する |
| eye_catch_image | アイキャッチ画像 | mediumblob |  | データのアイキャッチ画像を管理する |
| eye_catch_image_ext | アイキャッチ画像ファイル名 | varchar(10) |  | データのアイキャッチ画像ファイル名を管理する |
| view_count | ページビューカウント | bigint(20) |  | データのページビューカウントを管理する |
| created_at | 登録日時 | datetime |  | データの登録日時を管理する |
| updated_at | 更新日時 | datetime |  | データの更新日時を管理する |

# ブログテーブル（blog_entry_image）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| client_id | クライアントID | bigint(20) | FK | データのクライアントIDを管理する |
| blog_id | ブログID | bigint(20) | FK | データのブログIDを管理する |
| blog_entry_id | ブログエントリーID | bigint(20) | FK | データのブログエントリーIDを管理する |
| image_code | イメージコード | varchar(16) |  | データのイメージコードを管理する |
| image | 画像 | mediumblob |  | データの画像を管理する |
| image_ext | 画像ファイル名 | varchar(10) |  | データの画像ファイル名を管理する |
| created_at | 登録日時 | datetime |  | データの登録日時を管理する |
| updated_at | 更新日時 | datetime |  | データの更新日時を管理する |

# ブログテーブル（blog_category_master）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ステータス | INT(11) |  | データのステータスを管理する |
| client_id | クライアントID | bigint(20) | FK | データのクライアントIDを管理する |
| blog_id | ブログID | bigint(20) | FK | データのブログIDを管理する |
| blog_category_code | ブログカテゴリーコード | bigint(20) |  | データのブログカテゴリーコードを管理する |
| blog_category_slug | ブログカテゴリースラッグ | varchar(50) |  | データのブログカテゴリースラッグを管理する |
| category_name | カテゴリー名 | varchar(200) |  | データのカテゴリー名を管理する |
| sort_order | ソートオーダー | int(11) |  | データのソートオーダーを管理する |
| created_at | 登録日時 | datetime |  | データの登録日時を管理する |
| updated_at | 更新日時 | datetime |  | データの更新日時を管理する |

# ブログテーブル（blog_category）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ステータス | INT(11) |  | データのステータスを管理する |
| client_id | クライアントID | bigint(20) | FK | データのクライアントIDを管理する |
| blog_id | ブログID | bigint(20) | FK | データのブログIDを管理する |
| blog_entry_id | ブログエントリーID | bigint(20) |  | データのブログエントリーIDを管理する |
| blog_category_master_id | ブログカテゴリーマスターID | bigint(20) |  | データのブログカテゴリーマスターIDを管理する |
| created_at | 登録日時 | datetime |  | データの登録日時を管理する |
| updated_at | 更新日時 | datetime |  | データの更新日時を管理する |

# ブログテーブル（client）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ステータス | INT(11) |  | データのステータスを管理する |
| client_code | クライアントコード | varchar(12) |  | データのクライアントコードを管理する |
| client_name | クライアント名 | varchar(400) |  | データのクライアント名を管理する |
| mail_address | メールアドレス | varchar(500) |  | データのメールアドレスを管理する |
| password | パスワード | varchar(60) |  | データのパスワードを管理する |
| client_profile | クライアントプロフィール | mediumtext |  | データのクライアントプロフィールを管理する |
| client_profile_image | クライアントプロフィール画像 | mediumblob |  | データのクライアントプロフィール画像を管理する |
| client_profile_image_ext | クライアントプロフィール画像名 | varchar(10) |  | データのクライアントプロフィール画像名を管理する |
| client_copyright | クライアントコピーライト | varchar(50) |  | データのクライアントコピーライトを管理する |
| created_at | 登録日時 | datetime |  | データの登録日時を管理する |
| updated_at | 更新日時 | datetime |  | データの更新日時を管理する |

# ブログテーブル（client_auto_login）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ステータス | INT(11) |  | データのステータスを管理する |
| client_id | クライアントID | bigint(20) | FK | データのクライアントIDを管理する |
| c_key | 暗号キー | varchar(40) |  | データの暗号キーを管理する |
| expire | 有効期限 | datetime |  | データの有効期限を管理する |
| created_at | 登録日時 | datetime |  | データの登録日時を管理する |
| updated_at | 更新日時 | datetime |  | データの更新日時を管理する |

# ブログテーブル（blog_entry_code_sequence）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| client_id | クライアントID | bigint(20) | FK | データの更新日時を管理する |
| blog_id | ブログID | bigint(20) | FK | データのブログIDを管理する |
| sequence | 順序 | bigint(20) |  | データの順序を管理する |
| created_at | 登録日時 | datetime |  | データの登録日時を管理する |
| updated_at | 更新日時 | datetime |  | データの更新日時を管理する |

# ブログテーブル（blog_category_code_sequence）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| client_id | クライアントID | bigint(20) | FK | データのクライアントIDを管理する |
| blog_id | ブログID | bigint(20) | FK | データのブログIDを管理する |
| sequence | 順序 | bigint(20) |  | データの順序を管理する |
| created_at | 登録日時 | datetime |  | データの登録日時を管理する |
| updated_at | 更新日時 | datetime |  | データの更新日時を管理する |