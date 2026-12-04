# BONKNOW FREAKS — AFTER LAST TRAIN

終電後のロンドン地下鉄をそのまま店にした、BONKNOW FREAKSの3Dオンラインストア。
ブラウザ（PC・スマホ）で店内を歩いて、ラックの服を1着ずつ「ディグ」して、そのままShopifyのレジへ進める。

## 構成
- `index.html` … サイト本体（Three.js、1ファイル完結。ビルド不要）
- `#catalog`（index.html内のJSON）… bonknowfreaks.com から取り込んだ商品データ
- `tools/build_products.py` … 商品データJSONを作るスクリプト

## 操作
- PC：WASD / 矢印で移動、ドラッグで見回す、服クリックでディグ（←→でめくる）
- スマホ：左手でスティック、右手でなぞって見回す、床タップで移動、服タップでディグ（スワイプでめくる）

## 購入の流れ
カートは Shopify のカートリンク（`https://bonknowfreaks.com/cart/{variantId}:{qty},...`）で本番ストアの決済へ進む。APIは不要。

## Shopify API 連携（任意）
`index.html` の `CONFIG.shopify`（domain: bonknowfreaks.com ＋ Headless の公開トークン）で接続済み。
- 開くたびに商品・在庫・価格をストアから読み込む（失敗時は内蔵データ `#catalog` で表示）
- コレクション `station` があればその商品だけ、無い・空なら全商品を新しい順に並べる
- 在庫数が取れるときは、残り1点のサイズに「LAST 1」タグを出す（取れなければ在庫あり/なしのみ）

## 公開
Vercel に静的サイトとしてデプロイ（main に push すると自動更新）。

## ダッシュボード（/admin）
運営（プレイ状況）とマーケティング（集客・CVR・商品の反応）をまとめた管理画面。
- `admin/index.html` … ダッシュボード本体（合言葉でログイン。`#demo` でデモデータ表示）
- `supabase/schema.sql` … 計測データの保存先（Supabase）の設計図
- 店のページの `CONFIG.analytics` と、`admin/index.html` の `SUPABASE_URL` / `SUPABASE_KEY` に同じ値を入れると計測が始まる
- 計測イベント：来訪（UTM・参照元・端末）、入店、5秒ごとの現在地、移動方法、ディグ、詳細、サイズ、カート、レジ、一覧、サウンド

## 改札〜通路（assets/station_upper.glb）
- お手本は閉鎖駅 Aldwych。ストランド側の入口（スタート）→ 切符売り場・改札 → 螺旋階段 → 下の乗り換えホール → 下り坂の通路 → 既存の階段 → ホーム（店）
- Blender のオブジェクト名は UP_H_（切符売り場）/ UP_L_（螺旋階段・通路）/ UP_P_（小物）。bk_bake.py の UpHall / UpLower / UpProps で焼き込み
- 歩ける場所と床の高さは index.html の WALK（Blender の寸法そのまま）。読み込めなければホームから始まる

## アバター・NPC（assets/rb/*.glb）
- Microsoft Rocketbox（MITライセンス）の大人12人（女性6・男性6）。歩き（walk_neutral）と立ち止まり（idle_neutral_01）も Rocketbox のモーション
- Blender（裏で別プロセス）で FBX → GLB に変換。アニメは Copy Transforms で見た目の姿勢を焼き込み（骨の向きの違いを吸収）。web_export/rocketbox/convert.py
- glTF-Transform でテクスチャ512px・キーフレーム間引き（1人あたり約0.7MB）
- 入口スタート時に12人から自分を選んで入店（localStorage に保存）。通路の角の鏡に映る／👤ボタンで3人称
- NPC：店の外18人・店の中4〜10人。止まると立ち姿にブレンド。遠い・別の階のNPCは描かない
- 店長タクローは今まで通り（MakeHuman）

## Blenderで作った駅（assets/station_baked.glb）
- 駅の空間（壁・床・線路・トンネル・出口・ラック・テーブル・サイン）は Blender で作り、光と影を焼き込んで書き出したもの
- 服・ラックの売り場名・発車標・ヘッドライトは Web 側で描画（商品データと連動するため）
- ハンガーは GLB 内の `ASSET_Hanger` を服ごとに複製して使う
- 読み込めなかったときは Web だけで作った駅で表示する
- Blender の元データ：`DEPT_POD_Movie/web_export/bonknow_station_web.blend`（コレクション WEB_Station を編集 → WEB_Bake で焼き込み → 書き出し）
