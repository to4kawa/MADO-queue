# MADO-queue コードベース監査レポート

**日付**: 2026-07-25
**ブランチ**: refactor/planning
**ツール**: repomapper-go (Python固有アナライザー)
**upstream**: Memuro-Town/MADO-queue

---

## upstream設計意図の確認

**出典**: Memuro-Town/MADO-queue の README.md, ARCHITECTURE.md

| 項目 | 設計意図 |
|------|----------|
| 単一ファイル構成 | 現場の職員が作ったプロダクト。 simplicity を優先 |
| 互換コード (_WAITING_LIST_SQL) | 後方互換処理。ARCHITECTURE.mdで「誤って削除しないこと」と明記 |
| シングルトン管理 | 簡素さを優先。テスト容易性は二次的 |
| ログ出力 (print) | 最小限の監視。本番環境ではFlask/Waitressのログに依存 |

**設計思想**: 「速く処理する」より「丁寧に寄り添う」窓口応対を優先

---

## シンボルマップ (repomapper出力)

```
app.py:
  const BASE_DIR
  const DB_PATH
  const PRINTER_NAME
  const PRINTER_VID
  const PRINTER_PID
  func _build_escpos_data
  func _print_windows
  func _get_usb_dev
  func _print_linux
  func print_ticket
  @contextmanager
  func get_db
  func _parse_int
  func _is_valid_category
  @app.route('/')
  func home
  @app.route('/get_next_number', methods=['POST'])
  func get_next_number
  @app.route('/start_processing', methods=['POST'])
  func start_processing
  @app.route('/end_processing', methods=['POST'])
  func end_processing
  @app.route('/cancel_processing', methods=['POST'])
  func cancel_processing
  @app.route('/delete_ticket', methods=['POST'])
  func delete_ticket
  @app.template_filter('to_datetime')
  func to_datetime
  @app.route('/processing')
  func processing
  @app.route('/display')
  func display
  @app.route('/display_data')
  func display_data
  const _WAITING_LIST_SQL

config.py:
  const CATEGORY_START
```

---

## 問題一覧

### P1: 単一ファイルにルート関数が密集 (保守性)

**場所**: `app.py:191-535`
**問題**: 11個のルート関数が1ファイルに定義されている
**影響**: ファイルが長大（539行）、特定ルートの変更が他に影響するリスク

**upstream設計意図**: 現場の職員が作ったプロダクト。 simplicity を優先。分割は**次のステップ**として検討。

**推奨分割** (将来実装時):
```
routes/
  __init__.py
  ticket.py      # /get_next_number
  processing.py  # /start_processing, /end_processing, /cancel_processing
  display.py     # /display, /display_data
  admin.py       # /delete_ticket
```

---

### P2: プリンターコードがビジネスロジックに混在 (関心の分離)

**場所**: `app.py:29-123`
**問題**: ESC/POSデータ構築、Windows/Linux印刷ロジックがルート内に直接埋め込み
**影響**: プリンター変更時にapp.py全体に影響

**推奨**:
```python
# printer.py に分離
class ReceiptPrinter:
    def print(self, category, button_text, number, timestamp_str):
        ...
```

---

### P3: DB操作がルート内に直接埋め込み (テスト困難)

**場所**: `app.py:129-140` (get_db), 各ルート内
**問題**: SQLクエリがルート関数内に直接記述
**影響**: DB操作の単体テストが困難

**推奨**:
```python
# database.py に分離
def get_pending_tickets():
    ...
def create_processing_log(ticket_number, ...):
    ...
```

---

### P4: タイムゾーン処理が分散 (一貫性)

**場所**: 複数箇所 (205, 286-296, 344-366, 454-456, 477-481)
**問題**: タイムゾーン変換が各ルートで個別に実装
**影響**: タイムゾーン関連のバグが発生しやすい

**推奨**:
```python
# utils.py に集約
def to_jst(utc_time):
    ...
def get_current_jst():
    ...
```

---

### P5: エラーハンドリングがprintのみ (監視困難)

**場所**: 全ルート (253, 327, 376, 408, 447, 482, 530)
**問題**: 例外が `print()` で stderr に出力されるのみ
**影響**: 本番環境でのエラー監視が困難

**upstream設計意図**: 最小限の監視。本番環境ではFlask/Waitressのログに依存。

**推奨** (将来実装時):
```python
import logging
logger = logging.getLogger(__name__)

except Exception as e:
    logger.exception("get_next_number error")
    return jsonify({'error': 'Internal server error'}), 500
```

---

### P6: テンプレートフィルタがルートとは別定義 (構造不整合)

**場所**: `app.py:454-456`
**問題**: `@app.template_filter` がルート定義の後に配置
**影響**: ファイル末尾に埋もれ、見つけにくい

**推奨**: テンプレートフィルタは `filters.py` に分離

---

### P7: グローバル変数 `_usb_dev` のシングルトン管理 (状態管理)

**場所**: `app.py:84, 87-99`
**問題**: `global` ステートメントを使用したUSBデバイスのシングルトン管理
**影響**: テスト時の状態リセットが困難

**upstream設計意図**: 簡素さを優先。テスト容易性は二次的。

**推奨** (将来実装時): クラスベースの管理、または接続プール化

---

### P8: 旧形式との互換性コード (技術的負債)

**場所**: `app.py:164-184` (_WAITING_LIST_SQL)
**問題**: `event_log_id` が存在する新形式と旧形式の両方に対応するOR条件
**影響**: SQLが複雑、パフォーマンスへの影響

**upstream設計意図**: ARCHITECTURE.mdで「誤って削除しないこと」と明記。移行前に存在する過去の処理記録との後方互換のため。

**推奨** (将来実装時): 旧データの移行スクリプト作成後、互換コード削除

---

## 優先順位

| 優先度 | 問題 | 手間 | 効果 |
|--------|------|------|------|
| 高 | P1: ルート分割 | 中 | 保守性向上 |
| 高 | P5: ログ改善 | 低 | 監視可能性向上 |
| 中 | P2: プリンター分離 | 低 | 関心の分離 |
| 中 | P3: DB操作分離 | 中 | テスト容易性 |
| 中 | P4: タイムゾーン集約 | 低 | バグ防止 |
| 低 | P6: テンプレートフィルタ | 低 | 構造整理 |
| 低 | P7: シングルトン管理 | 中 | テスト容易性 |
| 低 | P8: 互換コード削除 | 高 | コード削減 |

---

## 次のアクション

1. `routes/` ディレクトリ作成
2. 各ルートをモジュールに分割
3. `printer.py` 作成
4. `database.py` 作成
5. `utils.py` 作成
6. ログ設定の改善
