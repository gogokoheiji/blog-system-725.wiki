[![er](https://user-images.githubusercontent.com/39422733/43244074-537ce6d0-90e4-11e8-9341-4d84b88955e5.png)](https://user-images.githubusercontent.com/39422733/43244074-537ce6d0-90e4-11e8-9341-4d84b88955e5.png)

# ブログテーブル（blog）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ステータス | INT(11) | | データのステータスを管理する |
| client_id | クライアントID | bigint(20) | FK | データのステータスを管理する |
| blog_title | ブログタイトル | varchar(100) | | データのステータスを管理する |
| blog_description | ブログ本文 | varchar(500) | | データのステータスを管理する |
| blog_keywords | ブログ本文 | varchar(500) | | データのステータスを管理する |
| blog_author_name | ブログ著者 | varchar(500) | | データのステータスを管理する |
| blog_header_image | ブログヘッダー画像 | mediumblob | | データのステータスを管理する |
| blog_header_image_ext | ステータス | varchar(10) | | データのステータスを管理する |
| blog_favicon_image | ステータス | mediumblob | | データのステータスを管理する |
| blog_favicon_image_ext | ステータス | varchar(10) | | データのステータスを管理する |
| blog_favicon180_image | ステータス | mediumblob | | データのステータスを管理する |
| blog_favicon180_image_ext | ステータス | varchar(10) | | データのステータスを管理する |
| blog_default_eye_catch_image | ステータス | mediumblob | | データのステータスを管理する |
| blog_default_eye_catch_image_ext | ステータス | varchar(10) | | データのステータスを管理する |
| analytics_ua_code | ステータス | varchar(50) | | データのステータスを管理する |
| created_at | ステータス | datetime | | データのステータスを管理する |
| updated_at | ステータス | datetime | | データのステータスを管理する |

# ブログテーブル（blog_entry）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ID | INT(11) |  |  |
| client_id | ID | bigint(20) |  |  |
| blog_id | ID | bigint(20) |  |  |
| blog_entry_code | ID | bigint(20) |  |  |
| title | ID | varchar(200) |  |  |
| contents | ID | mediumtext |  |  |
| posting_date | ID | datetime |  |  |
| seo_title | ID | varchar(200) |  |  |
| seo_description | ID | varchar(500) |  |  |
| seo_keywords | ID | varchar(200) |  |  |
| slug | ID | varchar(50) |  |  |
| eye_catch_image | ID | mediumblob |  |  |
| eye_catch_image_ext | ID | varchar(10) |  | auto increment |
| view_count | ID | bigint(20) |  | auto increment |
| created_at | ID | datetime |  | auto increment |
| updated_at | ID | datetime |  | auto increment |

# ブログテーブル（blog_entry_image）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| client_id | ID | bigint(20) | FK |  |
| blog_id | ID | bigint(20) | FK |  |
| blog_entry_id | ID | bigint(20) | FK |  |
| image_code | ID | varchar(16) |  |  |
| image | ID | mediumblob |  |  |
| image_ext | ID | varchar(10) |  |  |
| created_at | ID | datetime |  |  |
| updated_at | ID | datetime |  |  |

# ブログテーブル（blog_category_master）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | bigint(20) | PK | auto increment |
| status | ID | INT(11) |  |  |
| client_id | ID | bigint(20) | FK |  |
| blog_id | ID | bigint(20) | FK |  |
| id | ID | INT(11) |  |  |
| id | ID | INT(11) |  |  |
| id | ID | INT(11) |  |  |
| id | ID | INT(11) |  |  |
| id | ID | INT(11) |  |  |
| id | ID | INT(11) |  |  |

# ブログテーブル（blog_category）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |

# ブログテーブル（client）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |

# ブログテーブル（client_auto_login）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |

# ブログテーブル（blog_entry_code_sequence）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |

# ブログテーブル（blog_category_code_sequence）
| 物理名 | 論理名 | 型 | key | memo |
|--------------------|-----------------------|-----------|-----|--------------------------------------------|
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |
| id | ID | INT(11) | PK | auto increment |