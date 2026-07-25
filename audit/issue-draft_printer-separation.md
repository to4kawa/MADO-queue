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
2. 上記関数を `ReceiptPrinter` クラスに集約
3. app.py から `print_ticket()` をインポートする形に変更

### 利点

- プリンター変更時の影響範囲が限定される
- テスト容易性が向上（モック可能に）
- プリンター未接続環境での開発が容易になる

### 注意点

- **外部動作の変更なし**（pure refactor）
- 既存の環境変数設定（`PRINTER_NAME`, `PRINTER_VID`, `PRINTER_PID`）はそのまま維持
- 印刷2枚、ESC/POSコマンド仕様は変更なし

### テスト

- 既存テスト `test_app.py` がパスすること
- プリンター未接続環境でも `import printer` が可能であること

### AI使用情報

- 使用ツール: Claude (opencode)
- 範囲: 設計提案のみ
- 動作確認: 未実施

---

## 検討事項

- [ ] upstream メンテナーの意見確認
- [ ] 既存Issueとの重複確認
- [ ] ブランチ名: `refactor/printer-separation`
