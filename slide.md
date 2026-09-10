# 3Dプリンタでクッキーを作ろう @ 老人発表会2026
53代 Tsuzu (@tsuzu_misw)

# 誰?
- 53代 Tsuzu (@_tsuzu_, @tsuzu_misw)
- ex-SysAd, ex-Web班長
- ソフトウェアエンジニア
    - Kubernetesでご飯食べてます

![icon](./assets/tsuzu-avatar.jpg)

# 背景
現役時代からよくプロ研発表会でGopherをネタにしていました。
![flappy_gopher_online](./assets/flappy_gopher_online.png)

# Gopherって誰？
- Go言語のマスコットキャラクター

![Gopher](./assets/gopher.svg)
![Go言語のロゴ](./assets/go-logo-blue.svg)

Gopher designed by Renée French / CC BY 3.0, vector by Takuya Ueda


# 3Dプリンタ
- 昨年のブラックフライデーで3Dプリンタを購入
- Bambu Lab P1S + AMS2 Pro (¥99,800)
    * 積層式 (FDM): 熱で溶かした樹脂を積み重ねて造形する方式

![3Dプリンタ](./assets/3d_printer_image.jpg)

# 印刷してる様子
![印刷してる様子](./assets/printing_3dbenchy.MP4)

# PLA Pure
* Bambu Labが出している食品接触安全基準認証済みのPLAフィラメント
* とはいえ、食品接触安全基準認証済みであっても、実際に食品に使用する際は自己責任

# そうだ、Gopherクッキーを作ろう...！

# 材料 / 道具
- 3Dプリンタ
- PLA Pureフィラメント
- CADソフト
- Inkscape / Illustrator
- クッキー生地 (詳細は省略)
- オーブン

# クッキー型を作ろう
# 1. 白黒で描く
    * 「抜く部分」と「残す部分」を決める。

![Gopherのイラスト](./assets/gopher_illustration.jpg)

# 2. InkscapeでイラストをSVGに
* 線を、編集できる形にする。

![Inkscapeで編集可能なパス](./assets/goper_inkskape_paths.jpg)

# 3. CADソフトで平面から立体を作成
* SVGをインポートして立体形状に変換

![CADで作成したGopherの顔モデル](./assets/gopher_face_model.jpg)
![CADで作成したGopherの外側モデル](./assets/gopher_outer_model.jpg)

# 4. STL形式でエクスポート

![3Dプリンタでの印刷準備](./assets/gopher_prepare_3dprint_on_bambu.jpg)

# 5. 3Dプリンタで印刷して完成！

![3Dプリンタで印刷したGopherのモデル](./assets/gopher_printed_3dmodels.jpg)

# 6. クッキー型を使ってクッキーを作る

![Gopherのクッキー型とカットした材料](./assets/gopher_and_cut_materials.jpg)

# 7. 量産

![量産したGopherクッキー](./assets/created_cut_materials.jpg)

# 8. 焼いて完成！

![焼き上がったGopherクッキー](./assets/baked_gophers.jpg)

# もう1種類作りました
* 最近Webでよく見るあの「Accept Cookies」ボタンを作りたい
![Accept Cookies](./assets/accept-cookies.webp)

# ステンシルを作る

![Accept Cookiesのステンシル](./assets/accept_stencil_fusion.jpg)

# 印刷！

![印刷したAccept Cookiesのモデル](./assets/accept_printed_model.jpg)

# 完成
同意しないと食べられないCookies

![完成したAccept Cookiesクッキー](./assets/accept_cookies.jpeg)

# 反省点
* 型が分厚すぎて羽ができてしまった
    * もう少し薄く設計すれば羽ができにくくなりそう
* 普通にお菓子作りが下手
    * よくわからず余ったココアパウダーかけまくったらヤバいGopherくんになってしまった
    * ![失敗したGopherクッキー](./assets/daed-gopher.jpeg)

# まとめ
* みんなも3Dプリンタを買おう
    * 意外とやすい(3万以下)、A1 miniなら結構コンパクト...！
    * 最近はAIが3Dモデルも作ってくれるよ
