# フラクタル数値精度ラボ — WebGPU

ブラウザの WebGPU だけで、マンデルブロ集合などを深ズームする実験用ビューアです。  
単精度の崩壊、double-float、摂動法、double-double 参照軌道を同じ地点で切り替えて比較できます。サーバー不要・インストール不要、`index.html` を開くだけで使えます。

**🔗 デモを開く：** [https://celestial-globe.github.io/webgpu-fractal-precision-lab/](https://celestial-globe.github.io/webgpu-fractal-precision-lab/)  
（Pages を有効にしたあとで開きます）

## 精度モード

| モード | おおよその仮数 | 目安の限界倍率 |
| --- | --- | --- |
| ① f32 直接 | 24 bit | ×5×10⁴ |
| ② double-float 直接 | ≈48 bit | ×10¹² |
| ③ 摂動法 + f64 参照 | 53 bit | ×10¹³ |
| ④ 摂動法 + double-double 参照 | ≈106 bit | ×10²⁵ |

③④ はマンデルブロ集合専用です。他の種類は対応する直接反復だけが選べます。

## フラクタル

マンデルブロ / ジュリア / バーニングシップ / トリコーン / ケルティック / バッファロー / フェニックス / ニュートン (z³−1) / マルチブロ / 垂直マンデルブロ

## 操作

- ドラッグで移動、ホイール・ピンチ・ダブルクリックでズーム
- ドラッグ中は再計算せず、直前フレームを平行移動・拡大して追従
- プリセットで 10⁶〜10¹⁸ の深ズーム地点へジャンプ（マンデルブロ）

## 高速化

- 摂動モード: 5 次の系列近似で序盤の反復をスキップ
- マンデルブロ: カージオイドと周期 2 バルブの早期判定
- 直接反復: 周期検出で内部点を打ち切り
- 参照軌道と系列係数のキャッシュ
- 変更があるフレームだけ描画

右下の表示に参照軌道の点数と `SA`（飛ばした反復数）が出ます。

## 使い方

1. 最新の Chrome / Edge、または Safari 17 以降で `index.html` を開く
2. 精度モードとフラクタル種類を切り替えて、同じ地点での崩壊と復元を比較する

## ローカルで動かす

```bash
git clone https://github.com/Celestial-globe/webgpu-fractal-precision-lab.git
cd webgpu-fractal-precision-lab
# index.html をダブルクリックして開くだけ
```

## GitHub Pages で公開する

1. GitHub のリポジトリ画面で **Settings → Pages** を開く
2. Source を Deploy from a branch にし、Branch を `main` / `/(root)` に設定して保存
3. 数分後、https://celestial-globe.github.io/webgpu-fractal-precision-lab/ でアクセス可能になります

## 技術

- 依存ライブラリなし。素の HTML / CSS / JavaScript / WGSL のみ
- 計算はブラウザ内のみ。外部サーバーには送信しません

## ライセンス

[MIT License](LICENSE)
