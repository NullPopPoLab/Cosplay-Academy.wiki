# CosPlay Party

一介のコスフェチであるNullPopPoが[Cosplay-Academy](https://github.com/jalil49/Cosplay-Academy)に興味をもったようです。  
しかし仕様的にｺﾚｼﾞｬﾅｲようです。  
  
というわけで、本家のソースいただいて理想形を追求してみる。  
なお、本家との互換性ないのであしからず。  

## 使い方

コイカツまたはコイカツサンシャイン  
にBepInExを載せた状態から。  
対応するKK*_CosplayParty.dllを BepInEx/plugins にぶっ込むよろし。  

### コーデカードのカテゴリ分類

各自  
UserData/coordinate/CosplayParty/outer/  
内にカテゴリフォルダを作ってコーデカードを整理していく感じ。  
フォルダを多階層にしてサブカテゴリに分けるのもあり。  
(ただしカテゴリのランダム選択はouter直下のフォルダだけ)  

コーデカードがKK/KKSで完全共通なら、片方の CosplayParty フォルダを  
ジャンクションにして共有するのもあり。  

カテゴリフォルダのうち、先頭が _ になっているものは  
カテゴリのランダム選択対象から除外されます。  
ランダム選択されたくないカテゴリを定義したいときはこっちで。  
また、先頭が ! になっているものはシステム予約とします。  
今後の更新で機能が追加されて名前かぶると意図しない動作をすることになるので  
ユーザ定義には使わないのが無難ということで。  

今のところ、以下のフォルダ名が特殊な扱いとなります。  
- !none (中身がない前提とする ここに中身入れちゃったら意図しない動作となる)
- !gym (体操着ランダム選択用)
- !swim (水着ランダム選択用)
- !nighty (お泊りランダム選択用)
- !bath (風呂場ランダム選択用)
- !kk (コイカツのみフォルダ内のコーデカードを有効とする)
- !kks (コイカツサンシャインのみフォルダ内のコーデカードを有効とする)

### プラグイン設定

設定画面のPlugin Settings/Cosplay Partyで設定するやつ

- Destination Ear Accessories
コーデカード側の耳アクセサリを有効にし、元のアクセサリと入れ替える  
- Destination Eye Accessories
コーデカード側の眼鏡アクセサリを有効にし、元のアクセサリと入れ替える  
- Destination Hat Accessories
コーデカード側の帽子アクセサリを有効にし、元のアクセサリと入れ替える  
他の頭系アクセサリと明確に区別されていることが前提  
髪型が帽子に載ってるとてっぺんハゲになる課題あり  
- Destination Head Accessories
コーデカード側の頭系アクセサリを有効にし、元のアクセサリと入れ替える  
髪型が全てコーデカード側で定義されていることが前提  
正式な髪型は変えようがないので混ざったりとか  
髪型が定義されていないコーデでつるっぱげになったりとかの課題あり  
- Destination Mouth Accessories
コーデカード側の口アクセサリを有効にし、元のアクセサリと入れ替える  
- Destination Nose Accessories
コーデカード側の鼻アクセサリを有効にし、元のアクセサリと入れ替える  
- Destination Tail Accessories
コーデカード側の腰後ろアクセサリを有効にし、元のアクセサリと入れ替える  
尻尾想定の機能だけど、テールリボンなんかも反応してしまう課題あり  
- Force Hair Color on accessories  
髪パーツの色を強制的に髪型に合わせる  
- KEEP ALL ACCESORIES  
(非推奨; 全アクセを維持した上でコーデカード側のアクセを追加する)
- After School Casual  
(廃止予定)  
- Enable Default in rolls  
(廃止予定)  
- Grab Normal uniforms for afterscool  
(廃止予定)  
- Find New Cards  
コーデカードの変更分反映  
- Update Cache  
キャッシュ更新  
- Reset Cache  
キャッシュ消して再構築 (実行中にコーデカード差し替えたら押しとく)  
- Reroll Choosen Sets  
カテゴリのランダム選択やりなおし (既に着ているコーデはそのまま)  
- Organize Folder Work  
(未調査)  
- Make Folder Structure in coordinate folder  
Cosplay Party 用コーデフォルダの共通部生成 (Path to coordinate folder変更したら押しとく)  
- Path to coordinate folder  
Cosplay Party 用コーデフォルダ指定  
- Dresscode  
コーデスロット毎に特定のフォルダを指定  
2階層以上奥を指定するときは、それぞれのフォルダ名を \ で繋ぐ (/ では無効)  
空になっているものはランダム選択される  
なお、裸カード1つだけ入れたフォルダを指定すると…(想定通り)  
- Enable Cosplay Party  
Cosplay Party の機能を有効にする
- On Coordinate Load Support  
コーデカードのロードに付随する動作を有効にする
- Force underware parts  
(封印中) インナー関連
- Randomize Underware  
(封印中) インナー関連
- Randomize Underware Only  
参照箇所なさげ
- Change generated outfit  
(未調査) エディット中の機能らしい
- Enable Maker Mode  
(封印中) エディット中にも有効とする
- Reset Sets  
(未調査) エディット中の機能らしい
- Randomize Underware: ACC_States  
参照箇所なさげ
- Enable Outfit Sets  
(未調査)  
- Assign available sets only  
参照箇所なさげ
- Do not Find Matching Sets  
参照箇所なさげ
- Outfit Picker Logic  
(未調査)  
- Koikatsu Outfit Change  
ストーリーヒロインも切り替え対象に含める
- Koikatsu Probability Behaviour  
(廃止予定)  
- Sunday Date Special  
コーデ切り替えタイミングに日曜日を追加
- Teachers dress up  
先生も切り替え対象に含める
- Update Frequency  
コーデ切り替えタイミング選択

## [現況](https://github.com/users/NullPopPoLab/projects/4/views/1)
