# ミニ会社セットアップ手順

## 構成
```
mini-company/
├── CLAUDE.md                          ← 会社憲章（全部門共通ルール）
└── .claude/
    ├── agents/
    │   ├── gas-engineer.md            ← 本業部門
    │   ├── content-strategist.md      ← 副業部門
    │   └── pmo-secretary.md           ← PMO（タスク管理）
    └── commands/
        ├── weekly-review.md           ← /weekly-review
        └── monthly-report.md          ← /monthly-report
```

## 導入手順
1. このフォルダごと、実際に作業するリポジトリ（またはホームディレクトリ配下の任意の作業フォルダ）にコピーする。
2. `claude` コマンドをそのフォルダで起動すると、`CLAUDE.md` が自動読込される。
3. 部門エージェントは自動的に文脈から呼び出されるほか、明示的に指定も可能：
   - 例：「gas-engineerに来月の水島店分析をやらせて」
   - 例：「content-strategistでnoteタイトル案を5本出して」
4. `/weekly-review`、`/monthly-report` と入力するとPMOが定型レビューを実行する。
5. Todoist MCPは接続済みの前提。Google Calendar/DriveのMCPも同様に利用可能。

## 運用上の注意
- CLAUDE.mdの「禁止事項」は代表の承認フローを守るための最終防波堤。エージェントが自走して外部送信・投稿を完了報告することはない設計。
- 匿名性リスクの評価はcontent-strategistの出力に必須項目として組み込み済み。抜けている場合は明示的に指摘して差し戻すこと。
- 3部門構成は初期版。実際に運用してみて業務量・境界が合わなければ、部門の追加・統合は代表の判断で随時行う（このスキルセット自体もテスタロッサ的に「動かしながら調整」で問題ない）。

## 今後の拡張候補（未着手・アイデア）
- Google Tasks完了タスクの自動アーカイブ（GAS日次トリガー設計案は既存メモ参照）をPMOのサブ機能として組み込む
- 既存の分析スキル（pachinko-monthly-analysis等）をgas-engineerのツールとして直接呼び出せるよう、スキルファイルをこのリポジトリ内にも複製する
