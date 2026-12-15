# BluetoothLink

PC 上で動作する Bluetooth データ送受信ツール (C# / WinForms)。
2026 年の [ETロボコン](https://www.etrobo.jp/) ベーシッククラスの走行体に使われている、LEGO SPIKE Prime のラージハブに搭載されている Bluetooth との接続に用いたものです。
ハブ側のソフトウェアプラットフォームとしては、SPIKE-RT や Pybricks を想定しています。
実際には動かしたことがない機能も含んでおり、現状有姿のまま公開しています。

詳細は、src/BluetoothLink/README.md を参照してください。

**Bluetooth Classic (RFCOMM/SPP)** と **BLE (GATT)** の両方に対応し、以下の 3 機能を提供します。

1. **ペアリング** — デバイス検索、ペアリング / ペアリング解除
2. **サーバー / クライアント接続と双方向のデータ送受信**
3. **送受信データのファイル書き出し**

## 動作要件

| 項目 | 内容 |
| --- | --- |
| OS | Windows 10 バージョン 2004 (build 19041) 以降 / Windows 11 |
| ランタイム | .NET 10 デスクトップランタイム |
| ハードウェア | Bluetooth アダプター (BLE を使う場合は BLE 対応のもの) |
| ライブラリ | [32feet.NET](https://github.com/inthehand/32feet) `InTheHand.Net.Bluetooth` 4.2.4 / `InTheHand.BluetoothLE` 4.0.44 |


## ライセンス

[MIT License](LICENSE) で公開しています。

```
Copyright (c) 2026 EYES-SOFTWARE Co.,Ltd.
```

著作権表示とライセンス文を残していただければ、改変・再配布・商用利用のいずれも自由です。
本ソフトウェアは現状有姿で提供され、無保証です。

### 使用しているライブラリ

| ライブラリ | ライセンス |
| --- | --- |
| [32feet.NET](https://github.com/inthehand/32feet) `InTheHand.Net.Bluetooth` | MIT |
| [32feet.NET](https://github.com/inthehand/32feet) `InTheHand.BluetoothLE` | MIT |
