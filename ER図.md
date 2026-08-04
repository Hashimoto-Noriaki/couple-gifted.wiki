### 画像

<img width="824" height="465" alt="スクリーンショット 2026-08-04 16 09 36" src="https://github.com/user-attachments/assets/9ed6a588-b419-4996-bb1c-01079ee3dc28" />

### ダウンロード
[couplegifted_er_diagram_cardinality.html](https://github.com/user-attachments/files/30691946/couplegifted_er_diagram_cardinality.html)

### 主キーと
- ***PK（主キー）***
その行を1つに特定するための番号です。「この行はどれか」を一意に決めます。
users テーブルの id がPKなら、id = abc123 と言えば、必ず1人の会員が決まります。同じ id を持つ行は2つと存在しません。
現実で言えばマイナンバーや社員番号にあたります。名前だと同姓同名がありますが、PKは重複しません。

- ***FK（外部キー）***
他のテーブルの行を指す番号です。「どことつながっているか」を表します。
reviews テーブルの spot_id がFKなら、その値は spots テーブルの id を指しています。つまり「このレビューは、あの店に対するもの」という情報です。