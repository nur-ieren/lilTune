# lilTune

[English](README.md)

Unity Editor上で、lilToonマテリアルの選択した設定を一括コピーするためのツールです。

## 概要

- **Unityバージョン：** 6000.0.67f1

## 機能

- **対象マテリアルの検索** — フォルダまたはGameObjectの階層から対象を収集
- **lilToon系シェーダーへの対応** — lilToonマテリアルや派生シェーダーを認識
- **設定の一括コピー** — 影、リムシェード、距離フェードの設定と関連キーワードをコピー
- **プレビューと一括処理** — 対象マテリアルを確認し、進捗表示とキャンセル

## 使い方
1. このリポジトリのファイルをUnityプロジェクト内の `Assets/nur_ieren/lilTune` に配置してください。
2. `nur_ieren > lilTune` を開きます。
3. フォルダ指定またはGameObject指定のいずれかを選択し、対象となるフォルダまたはGameObjectを指定します。
4. 対応するlilToon系シェーダーを使用したテンプレートマテリアルを指定します。
5. コピーする設定を選択します。
   - 影 (Shadow)
   - リムシェード (Rim Shade)
   - 距離フェード (Distance Fade)
   - 関連するシェーダーキーワードのON/OFF
6. `プレビュー` をクリックし、処理対象のマテリアルを確認します。
7. `一括上書きを実行` をクリックし、確認画面で実行を確定します。

### 注意事項

- テンプレートマテリアルは設定のコピー元として使用され、一括処理の対象から除外されます。
- コピーされるのは、選択したカテゴリのシェーダープロパティのみです。
- 対象マテリアルに存在しないプロパティはスキップされます。Color、Vector、Float、Range、Int、Textureの各型のプロパティがコピーされます。
- GameObject指定では、MeshRendererおよびSkinnedMeshRendererに割り当てられたマテリアルのみが収集されます。
- GameObject指定では、`EditorOnly` タグが付いたオブジェクトおよびその配下のレンダラーは対象外になります。

## 作者

- nur_ieren
- vor_ges

## ライセンス

このプロジェクトは [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0)（SPDX: `PolyForm-Noncommercial-1.0.0`）で提供します。

- 個人利用、趣味、研究、教育機関・非営利団体・公的機関などでの**非営利目的**の利用・改変・再配布が可能です
- 営利目的での利用（会社の業務での利用など）は許可されません
- 再配布する場合は、ライセンスの条件（または上記 URL）と、下記の `Required Notice` の行を付けてください
- OSI の定義する「オープンソース」ではなく、ソース公開型のライセンスです

`Required Notice: Copyright (C) 2026 vor_ges and nur_ieren`
