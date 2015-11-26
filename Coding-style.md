# コーディングスタイル
## ステートメント

# ネーミングルール
## 変数
### オート変数
全て小文字で_(アンダースコア)による接続。ただし変数名の最後は必ずアルファベットか数字
### メンバ変数
オート変数に準じる。変数名の最後に必ず_(アンダースコア)をつける

    int member_value_;
    float fps_;
    int attack_;
### const変数
全て大文字で_(アンダースコア)による接続

    const int CONST_VALUE = 0;
    const float FPS = 60.0f;
    constexpr int VERY_LARGE_NUMBER = 999999;

## 定数
## マクロ
## 型名
### クラス名
### 構造体名
### 列挙型