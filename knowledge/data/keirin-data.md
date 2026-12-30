# keirin-data の性質と期間

keirin-platform が集めたデータ（Private の keirin-data）の表、列の意味、空の値の意味、期間。データそのものはここに置かない。
詳しいスキーマは keirin-platform の docs/data-schema.md。

## DATA-KD-001 表と列

- 内容: 日ごとの CSV（`tables/<表>/YYYY/YYYY-MM-DD.csv`）で、キーは `date`＋`venue_code`＋`race_no`（＋`car_no`）。DuckDB でそのまま読める。
  - meetings（開催日）: `grade`（GP・G1・G2・G3・F1・F2）、`day_label`（初日・2日目・最終日など）、`time_slot`（DATA-KD-005）、`title`。
  - races（レース）: `race_class`（種目。例: Ａ級予選、Ｓ級決勝。全角）、`close_time`・`start_time`、`weather`・`wind_speed`（DATA-KD-007）、`entries`（出走数）。
  - entries（1行＝1選手×1レース）: `car_no`、`prefecture`・`age`・`term`、`class`・`prev_class`、`style`（脚質）、`score`、決まり手の回数 `nige`・`makuri`・`sashi`・`mark`、`back`・`home`・`start`、`win_rate`・`top2_rate`・`top3_rate`、`finish`・`finish_pos`（DATA-KD-004）、`margin`・`last_lap`、`kimarite`・`bh`、`notes`。
  - payouts（払戻）: `bet_type`、`combination`、`payout`（100円あたり）、`popularity`（DATA-KD-006）。未発売の券種は行がない。同着なら同じ券種が複数行。
  - lines（並び。1行＝1選手×1レース）: `line_no`、`line_pos`（1＝先頭、2＝番手…。競りは同じ位置）、`line_size`、`contested`、`formation`、`source`（DATA-KD-003）。
  詳細な出走表がないレースでは、`score` などの成績の列が空になる。
- 種別: データで確かめた事実
- 根拠: keirin-platform のパーサーとスキーマ
- 成立期間: 2026-10-04 以降の形式（それより前の raw も同じ表に読み替えている）
- 出典: keirin-platform:docs/data-schema.md@0850049 データスキーマ
- 最終確認日: 2026-11-01
- 依存: なし

## DATA-KD-002 収集の期間

- 内容: 2026-12-31 時点で、keirin-data の entries は 2024-01-01 から 2026-12-23 まで（1,088日分、途切れなし）。2024-01-01 までの遡りは 2026-12-14 に完了した。
  2026-12-24 からは KEIRIN.JP の停止で収集が止まっている。復旧したら、欠けた日を新しい順に埋める。
  期間を決める前に、実際にある日（`tables/entries/*/` のファイル）を確かめ、途切れがないかも見る。
- 種別: データで確かめた事実
- 根拠: keirin-data のファイルの一覧と、収集の設定
- 成立期間: 2026-12-31 時点。収集が進めば、新しい日が増える
- 出典: keirin-platform:CLAUDE.md@5d2f254 決定ログ 2026-12-30、keirin-platform:docs/weather.md@e770c13 期間と件数
- 最終確認日: 2026-12-31
- 依存: なし

## DATA-KD-003 lines 表は本物の並びだけ

- 内容: lines 表に入るのは、レース前の予想として出た本物の並びだけ。2026-11-17 時点で 2025-08-24 以降の毎日にあり、2026-10-04 まではオッズパーク、2026-10-05 からは KEIRIN.JP から取ったもの（`source` の列で分かる。SRC-OP-001、SRC-KJ-002）。
  この期間の男子のレースで、並びのないものは 24 だけ。2025-08-23 より前の並びは、まだない。
  府県（地区）から推定した並びは lines 表に入らず、予想の学習や表示のときだけその場で作る。推定の規則は、同じ地区の選手で1つのラインを作り、先頭は脚質（逃＞両＞追）、同じなら B の多い方、残りは得点の順。1人だけの追込は同じ方面のラインの後ろに付ける。
  推定の並びを本物の並び（2,313 レース）と比べると、同じラインとした組の適合率は 78%、再現率は 81%、番手の当たりは 82% で、並び全体が一致するのは約10%。推定の並びではラインの効果が控えめに出て、少ない現象の検証には粗い。
  ラインを扱う検証は、本物の並びがあるレースに限るか、推定であることを明記する。
- 種別: データで確かめた事実
- 根拠: keirin-platform の並びの取得と推定の実装
- 成立期間: 2026-11-17 時点。オッズパークからの遡りが進めば、過去分が増える
- 出典: keirin-platform:docs/lines.md@a63c051 実装、keirin-platform:docs/prediction.md@a63c051 モデル、keirin-platform:CLAUDE.md@a63c051 決定ログ 2026-11-07、keirin-platform:docs/line-positions.md@a63c051 期間と件数
- 最終確認日: 2026-11-17
- 依存: MECH-001、SRC-KJ-002、SRC-OP-001

## DATA-KD-004 着順の列

- 内容: `finish` は元の着順の文字列で、失格なども入る。`finish_pos` は数値にできたものだけの整数で、失格や落車などは空。欠場は `notes` に入る（「欠」を含む）。
  同着は同じ数値になる。上位3人を決めるときは、`finish_pos` と車番の順に並べて扱う（3着以内の同着は約1%のレース）。
- 種別: データで確かめた事実
- 根拠: keirin-platform のパーサーと予想の学習
- 成立期間: 期間の制約なし
- 出典: keirin-platform:docs/data-schema.md@0850049 entries、keirin-platform:docs/prediction.md@0850049 モデル
- 最終確認日: 2026-11-01
- 依存: なし

## DATA-KD-005 時間帯の列

- 内容: meetings の `time_slot`（day・night・midnight・morning）は、keirin-platform が持つ対応表から推定した値で、公式の項目ではない。
  ミッドナイトの車番の付け方（RULE-004）を使う分析では、この列でミッドナイトを分ける。
- 種別: データで確かめた事実
- 根拠: keirin-platform のパーサー
- 成立期間: 期間の制約なし
- 出典: keirin-platform:docs/data-schema.md@0850049 meetings
- 最終確認日: 2026-11-01
- 依存: なし

## DATA-KD-006 人気と払戻

- 内容: payouts の `popularity` は、的中した組番のその券種での人気順。「1番人気の目が的中した割合」としては使えるが、選手ごとのオッズや「1番人気の選手」は持っていない（BLIND-005）。
  「1番人気」の定義は出典によって違う（選手の単支持率、2車単のオッズ、3連単の1番人気の目など）ので、外部の数字と比べるときは定義をそろえる。
- 種別: データで確かめた事実
- 根拠: 払戻の取得元の項目
- 成立期間: 期間の制約なし
- 出典: keirin-platform:docs/keirin-theories.md@0850049 そのほかの注意
- 最終確認日: 2026-11-01
- 依存: なし

## DATA-KD-007 天候と風

- 内容: races の `weather` と `wind_speed`（m/s）はレースごとの値。2024-01-01〜2026-12-23 の 82,004 レースで、雨が 8,873（10.8%）、雪が 127、風速 3m/s 以上が 4,124（5.0%）、4m/s 以上が 1,015。中止などで天候のないレースが 89。
  屋内の前橋と小倉は、風速が全レース 0 で、`weather` が「雨」でも走路は濡れない。天候を扱う検証では、この2場を除く。
  風速は場と時間帯で大きく違う（3m/s 以上の割合は場によって 0〜29%、朝と深夜は少なく昼に多い）。比べるときは、場と時間帯をそろえる。
  風向き、雨の強さ、走路が濡れているかどうかは入っていない。雨上がりの濡れた走路は「曇」や「晴」に入る。
- 種別: データで確かめた事実
- 根拠: 収集データでの集計
- 成立期間: 2024-01-01〜2026-12-23 の集計
- 出典: keirin-platform:docs/weather.md@e770c13 期間と件数
- 最終確認日: 2026-12-31
- 依存: なし

## DATA-KD-008 出走表の B・H・S の回数は開催の間は変わらない

- 内容: entries の出走表の回数（`back`・`home`・`start`）は、同じ開催の間は変わらない。開催の途中で B や H を取っても、翌日の出走表の回数は同じ。
  開催をまたぐと、前の開催の全レースの分が足され、集計の期間から外れた分が引かれる。そのため、回数の差からレースごとの S（誰が S を取ったか）は復元できない。
  結果の `bh` に入るのは B と H だけで、S は入らない。
- 種別: データで確かめた事実
- 根拠: keirin-data での確認。同じ選手の翌日の出走 158,204 組で、B・H・S の回数の差がすべて 0（B を取った翌日も）
- 成立期間: 2025-08-24〜2026-11-15 の出走表で確かめた
- 出典: keirin-platform:docs/line-positions.md@840be1f 前受けと突っ張り先行
- 最終確認日: 2026-11-17
- 依存: RULE-007
