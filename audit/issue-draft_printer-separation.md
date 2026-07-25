# Issue Draft: refactor: プリンターコードの分離 (printer.py)

**対象**: Memuro-Town/MADO-queue
**ステータス**: 下書き（upstream Issue作成前）

---

## Title

refactor: プリンターコードの分離 (printer.py)

## Body

### 背景

app.pyにプリンターコード（ESC/POSデータ構築、Windows/Linux印刷ロジック）が混在している。
printer.pyに分離することで、保守性が向上する。

### 現状

```
app.py:29-123
  - _build_escpos_data()    # ESC/POSバイト列構築
  - _print_windows()        # Windows: win32print
  - _get_usb_dev()          # USB デバイス取得
  - _print_linux()          # Linux: pyusb
  - print_ticket()          # メインエントリ
```

### 変更内容

1. `printer.py` を新規作成
2. 上記関数を `printer.py` に集約
3. app.py から `from printer import print_ticket` に変更

### 利点

- **保守性向上**: プリンター関連の変更が `printer.py` のみに限定される
- **テスト容易性**: プリンター未接続環境でもモック可能（`mock.patch` で対応可能に）
- **再利用性**: 他のモジュールから `from printer import print_ticket` で简单に利用可能
- **責任分離**: `app.py` はルート処理、`printer.py` は印刷処理と明確に分離
- **開発効率**: プリンター変更時の影響範囲が限定され、デバッグが容易に
- **コードの可読性**: `app.py` が短くなり、各モジュールの役割が明確に
- **拡張性**: 今後プリンターの種類が増ても `printer.py` のみの変更で対応可能

### 注意点

- **外部動作の変更なし**（pure refactor）
- 既存の環境変数設定（`PRINTER_NAME`, `PRINTER_VID`, `PRINTER_PID`）はそのまま維持
- 印刷2枚、ESC/POSコマンド仕様は変更なし

### 静的確認結果 (2026-07-25)

| チェック項目 | 結果 |
|------------|------|
| `import printer` | ✅ OK |
| 関数シグネチャ | ✅ `print_ticket(category, button_text, number, timestamp_str)` |
| 定数アクセス | ✅ `PRINTER_NAME`, `PRINTER_VID`, `PRINTER_PID` |
| インポート | ✅ `from printer import print_ticket` |

### テスト

- 既存テスト `test_app.py` がパスすること
- プリンター未接続環境でも `import printer` が可能であること

### AI使用情報

- 使用ツール: Claude (opencode)
- 範囲: 設計提案のみ
- 動作確認: 静的確認済み（未実行環境での検証）

---

## 検討事項

- [ ] upstream メンテナーの意見確認
- [ ] 既存Issueとの重複確認
- [ ] ブランチ名: `refactor/printer-separation`
