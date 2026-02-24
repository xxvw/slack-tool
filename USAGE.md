# Slack Auto-Reply Tool - 使い方ガイド

## 概要
Claude Code のカスタムスラッシュコマンド `/slack-reply` を使って、Slackの未返信メッセージを自動検出・返信するツールです。

## 主な機能
- **未返信メッセージの自動検出**: 直近24時間のDM・メンションから未返信を特定
- **会話の要約**: スレッドの流れを3行以内で自動要約
- **TODO抽出**: メッセージから発生するアクションアイテムを自動抽出
- **MTG検出 & カレンダー登録**: ミーティング情報を検出しGoogle Calendarに自動登録
- **返信案の自動生成**: 適切な返信文を提案（送信前に必ず確認）

## セットアップ

### 1. 前提条件
- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) がインストール済み
- Node.js 18以上

### 2. MCP Server の設定
`~/.claude/settings.json` に以下のMCP Serverを追加してください：

#### Slack MCP Server
Slackワークスペースへの接続に必要です。
```json
{
  "mcpServers": {
    "slack": {
      "type": "url",
      "url": "<your-slack-mcp-server-url>"
    }
  }
}
```

#### Google Calendar MCP Server（オプション）
MTG検出時のカレンダー自動登録に必要です。
```json
{
  "mcpServers": {
    "google-calendar": {
      "type": "url",
      "url": "<your-google-calendar-mcp-server-url>"
    }
  }
}
```

### 3. コマンドファイルの配置
`commands/slack-reply.md` を以下のいずれかにコピーしてください：

- **個人用（全プロジェクト共通）**: `~/.claude/commands/slack-reply.md`
- **プロジェクト単位**: `<project-root>/.claude/commands/slack-reply.md`

## 使い方

### 基本操作
1. Claude Code を起動
2. `/slack-reply` と入力して実行
3. 未返信メッセージ一覧が表示される
4. 各メッセージに対して以下のコマンドで対応：

| コマンド | 説明 |
|---------|------|
| `s` | 返信案をそのまま送信 |
| `e` | 返信内容を編集してから送信 |
| `cal` | ミーティング情報をGoogle Calendarに追加 |
| `skip` | この件は後回し |
| `q` | 処理を終了 |

### 複数コマンドの同時実行
コマンドはスペース区切りで同時に実行できます：
```
s cal   → 返信を送信 & カレンダー登録
```

### 使用例

```
$ claude
> /slack-reply

未返信メッセージ: 2件
1. @田中さん / #proj-general（3時間前）- 明日のMTGの件ですが...
2. @佐藤さん / DM（1時間前）- デプロイの確認お願いします...

【1/2】@田中さん from #proj-general（3時間前）
「明日のMTGの件ですが、14時からでよろしいですか？」

--- 会話の要約 ---
田中さんが明日のMTG時間を14時で提案

--- やること ---
□ MTG時間の確認・返答

--- ミーティング検出 ---
明日 14:00〜 MTG → Google Calendar登録可能

返信案: 14時からで大丈夫です。よろしくお願いします。

[s] 送信 / [e] 編集 / [cal] カレンダー追加 / [skip] スキップ / [q] 終了
> s cal
```

## 注意事項
- 返信は必ずユーザーの確認後に送信されます（自動送信はしません）
- カレンダー登録も確認後に実行されます
- 送信先（チャンネル/DM）は常に明示されます
- MCP Serverの認証設定は各自のアカウントで行ってください
