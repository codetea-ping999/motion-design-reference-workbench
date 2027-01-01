# モーションデザイン・リファレンス集

AI制作のための14候補。後から必要な機能を選び出せる独立資料です。固定出典とライセンスは [sources.lock.json](sources.lock.json)、採用前の検証条件は [docs/QA.md](docs/QA.md)。

## affectUI — UIコンポーネント
- [固定出典](https://github.com/flohoeller/affectui/tree/c4ca5e1f70da04c2f360736ca4cae92480dca983)
- ライセンス: MIT
- エージェント状態・承認などのReact部品。既存Anti-Slop集約済み。React19、Pro/外部MCPは別条件。

## Lottie Web — UIモーション・再生
- [固定出典](https://github.com/airbnb/lottie-web/tree/bede03d25d232826e0c9dca1733d542d8a7754fb)
- ライセンス: MIT
- Lottie JSONを再生。LottieFiles Motion Design Skillとは別の実装層。既存技能を利用し素材・JSONの権利と外部参照を確認。

## Motion Canvas — 映像・説明
- [固定出典](https://github.com/motion-canvas/motion-canvas/tree/7b91435c301d530351dcf5ebb91dd139c002e405)
- ライセンス: MIT
- TypeScriptで時間軸のあるベクター映像、リアルタイムプレビュー。ナレーション付き説明映像の候補。

## Anime.js — UIモーション
- [固定出典](https://github.com/juliangarnier/anime/tree/271ec6787976305647d63cb4d406a8b3ca4fe447)
- ライセンス: MIT
- CSS/SVG/DOM等のキーフレームとタイムライン演出。Motionと同じ用途なら一方だけ選ぶ。

## gifenc — 書き出し
- [固定出典](https://github.com/mattdesl/gifenc/tree/27db5b982dba701ca440b55ea36fad3999040973)
- ライセンス: MIT
- ブラウザ/NodeのGIFエンコード。色数・透明・ディザリングの制約があり、MP4の代替ではない。

## Remotion Agent Skills — 映像・制作技能
- [固定出典](https://github.com/remotion-dev/skills/tree/82b4a2d87e24bab5384976b91a8aa2ed3da4162a)
- ライセンス: Remotion License（独自条件）
- 既存研究/制作スキル補足で相互参照。個人・営利組織3人以下など無償条件あり、組込み製品の再販等は制約。5.0変更予告、導入時再確認。

## Konva — UI編集・素材操作
- [固定出典](https://github.com/konvajs/konva/tree/2e31c02b71ee76f034e808897e91cc85721aeaad)
- ライセンス: MIT
- 2D Canvasのシーングラフ、ドラッグ、変形、注釈、書き出し。Studio赤ペン・素材編集の有力候補。

## Ola — 数値補間
- [固定出典](https://github.com/franciscop/ola/tree/b269059c570405421acfcc55c84b3347cbeb0674)
- ライセンス: MIT
- 数値のリアルタイム補間。波形・メーター・パラメーターの表示用。readme.md（小文字）。

## Motion — UIモーション
- [固定出典](https://github.com/motiondivision/motion/tree/50300ac431f071ce3cc063a16f4712bcbac0e99f)
- ライセンス: MIT
- React・JS・Vueのアニメーション、状態遷移やジェスチャー。既存Fluent 2と組み合わせて動きだけ検証。

## Two.js — 2D描画
- [固定出典](https://github.com/jonobr1/two.js/tree/453776897ccc4514f4da5f0add186cd19f8dcc33)
- ライセンス: MIT
- SVG/Canvas/WebGLを同一APIで描く。2Dベクター演出、図解、ビジュアライザー。

## LUME — 3D Web
- [固定出典](https://github.com/lume/lume/tree/6336e365f1c02af6316017bcd6d7f79bd2efe13b)
- ライセンス: MIT
- 3D/2D Web ComponentsとCSS3D/WebGL。Three.js既存経路との比較、別実装への全面置換はしない。

## Manim Community — 映像・説明
- [固定出典](https://github.com/ManimCommunity/manim/tree/10bfcc6300b49c516b4767150eee10fd255b65c9)
- ライセンス: MIT
- 数式・技術解説のコード映像。既存3b1b/manimと近縁だが別リポジトリ・互換性は別確認。

## TweenJS — 数値補間
- [固定出典](https://github.com/CreateJS/TweenJS/tree/6df2b9ce7e68d3d824cc490b67cab2bc3204810a)
- ライセンス: MIT（LICENSE.txt）
- 数値/CSSの補間と時間軸。EaselJSと親和、既存実装がCreateJS系の場合に優先。

## Shifty — 数値補間
- [固定出典](https://github.com/jeremyckahn/shifty/tree/cfef1157a8f9278e7ca4d4e5723c53faad8ed31e)
- ライセンス: MIT（package.json宣言、独立LICENSE未確認）
- 軽量TypeScript tween。Ola/TweenJSと重複用途、速度は同じ条件で実測するまで未判定。

## 優先候補
Konva（注釈・素材編集）、MotionまたはAnime.js（画面遷移）、Motion Canvas（説明映像）、gifenc（GIFプレビュー）。既存機能を保ち、実測で価値を確認してから採用。短縮リンクは解決候補であり投稿との完全一致は未確認。上流実行・導入・素材取得は未実施。

## 関連する既存集約
- https://github.com/codetea-ping999/ui-motion-quality-workbench
- https://github.com/codetea-ping999/motion-studio-workbench
- https://github.com/codetea-ping999/creative-coding-workbench
- https://github.com/codetea-ping999/grok-agent-skills-workbench

## 補足研究：モーション制作20候補

[20件の固定出典と検証条件](docs/MOTION_STUDIO_REFERENCES.md)。既存集約との重複を整理し、Rigby2D・Vork・ActionMesh V2を優先候補として分類。北冥の出典は同定候補、ActionMesh V2は非商用研究限定。上流は未実行・素材同梱なし。
