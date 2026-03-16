# vr-graph
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

ブラウザでA-Frameを使って3Dグラフを作成するためのJavaScriptライブラリです。

## デモ
[デモページ](https://code4fukui.github.io/vr-graph/)

## 機能
- 数学関数から3Dグラフを生成する
- 原点位置、スケール、z軸スケールをカスタマイズ可能
- 2つのサンプル関数をサポート: `z = Math.pow(x, 2) * Math.sin(y)` および `z = Math.sin(x) * Math.sin(y)`

## 使用方法
1. 必要なファイルをインクルードします:
   ```html
   <script type="module" src="https://js.sabae.cc/aframe.js"></script>
   <script type="module" src="showGraph.js"></script>
   ```
2. 希望のパラメータと共に `showGraph` 関数を呼び出します:
   ```javascript
   const f = (x, y) => {
     return Math.sin(x) * Math.sin(y);
   };

   const orgpos = { x: 0, y: 1.5, z: -1.2 };
   const scale = 5;
   const zscale = 0.3;
   showGraph(f, orgpos, scale, zscale);
   ```

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
