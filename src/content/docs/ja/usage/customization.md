---
title: カスタマイズ
description: テーマカラーの変更、Ghostty 設定との互換性、Calyx 管理キーの説明。
sidebar:
  order: 5
---

Settings のウィンドウは **Appearance**、**Sessions**、**Agents**、**LSP** の四つのペインに分かれています。
このページで扱う項目は Appearance ペインにあります。

## テーマカラー

Liquid Glass UI のテーマカラーは、Settings から変更できます。
プリセットが 8 種類用意されており、加えて任意の HEX 値やカラーピッカーで指定もできます。

特別なプリセットとして **Ghostty** があり、これは `~/.config/ghostty/config` の `background` と `foreground` を読み込みます。
それ以外のプリセットでは、Calyx が Ghostty の `background` を現在のテーマカラーで上書きし、OSC 11 応答、カーソル色、反転表示色がウィンドウ背景と揃うようにします。

文字色（前景色）はテーマカラーに応じて自動調整されます。

- **Ghostty プリセット**: Ghostty の `foreground` 設定に追従
- それ以外のプリセット: テーマカラーの明度に応じて白 / 黒を切り替え

ブラウザタブの上部に出るツールバーも、macOS 標準のマテリアルではなくテーマカラーに追従します。

[デモ動画](https://www.youtube.com/watch?v=cUYc7yzI_eM) で挙動を確認できます。

## ガラスの不透明度

Appearance ペインの **Glass** セクションで、ウィンドウの透明度を調整します。
その不透明度スライダーの下に **Apply opacity to cell backgrounds** があり、初期状態ではオフです。

オフのままだと、不透明度が効くのはウィンドウの背景だけで、背景色が明示されたセルは不透明のまま残ります。
エージェント CLI のプロンプト、Neovim、tmux などが、透けたウィンドウの中で不透明な板として見えるのはこのためです。
オンにすると同じ不透明度がそれらのセルにも届き、ターミナル全体が一枚の面として見えます。

切り替えはすでに開いているターミナルにも反映されるため、再起動は要りません。

Calyx はこの設定を Ghostty の `background-opacity-cells` として書き出し、そのキーは引き続き Calyx が管理します。
`~/.config/ghostty/config` に書いても反映されないため、変更はこのスイッチから行います。

## 透明度を下げる設定

Calyx のウィンドウのクロームは、一枚続きのガラスとして描かれます。
タイトルバー、タブバー、サイドバー、ターミナルが同じ面を共有していて、その境界に継ぎ目や細い線は引かれません。

システム設定のアクセシビリティにあるディスプレイで「透明度を下げる」をオンにすると、タイトルバーを含めてこの面全体が不透明になり、背景のグラデーションも描かれなくなります。
このとき、サイドバーと隣のペインのあいだにも線は引かれず、二つの面が地続きになります。

## Ghostty 設定との互換性

Calyx は Ghostty の設定ファイル `~/.config/ghostty/config` を読み込みます。
ほとんどのキーは保存時にホットリロードされます。
`window-width` と `window-height` は新しく作るウィンドウのサイズに適用されます。
復元されたウィンドウは保存時のサイズを維持します。

ただし、Liquid Glass UI に関わる一部のキーは Calyx 側で上書きします。

### Calyx が上書きするキー

- `background`
- `background-opacity`
- `background-blur`
- `background-opacity-cells`
- `foreground`

これらは Glass UI の見た目と整合させるため、Calyx が独自に管理しています。
ただし、**Ghostty** プリセットを選んでいるときは `background` と `foreground` に `~/.config/ghostty/config` の設定がそのまま使われます。
Settings の **Ghostty Config Compatibility** に、現時点で Calyx が管理しているキーの一覧が表示されます。
このうち `background-opacity-cells` だけは、Settings の専用のスイッチから変更できます。
詳細は [ガラスの不透明度](#ガラスの不透明度) を参照してください。

Calyx 0.47.0 以前は `font-codepoint-map` も管理し、絵文字の八つの範囲を Apple Color Emoji に割り当てていました。
この割り当てでは、同じ範囲にあるテキスト表示の記号までカラー絵文字になってしまうため、Calyx はこのキーを設定しなくなりました。
絵文字は Ghostty 自身のフォントフォールバックで表示され、テキスト表示と絵文字表示を切り替える異体字セレクタも尊重されます。
`font-codepoint-map` は利用者自身で設定できます。

## キーバインドアクション

Ghostty 設定の `keybind` 行は Calyx でも機能します。
標準的なターミナル操作（`new_tab`、`new_split`、`goto_split`、`goto_tab`、`toggle_fullscreen` など）に加えて、次のアプリレベルのアクションに対応しています。

| アクション | 効果 |
|---|---|
| `toggle_split_zoom` | フォーカス中のスプリットをタブ全体に拡大し、再実行で元に戻す |
| `prompt_surface_title` | フォーカス中のタブの名前編集を開く |
| `set_tab_title:<title>` | フォーカス中のタブ名を設定する |
| `copy_title_to_clipboard` | 現在のタイトルをクリップボードにコピーする |
| `move_tab:1` / `move_tab:-1` | フォーカス中のタブを右または左に移動する |
| `goto_window:next` / `goto_window:previous` | Calyx のウィンドウを切り替える |
| `close_all_windows` | すべてのターミナルウィンドウを閉じる |
| `toggle_maximize` | ウィンドウの最大化を切り替える |
| `reset_window_size` | ウィンドウを既定サイズに戻す |
| `toggle_command_palette` | コマンドパレットを開閉する |
| `toggle_tab_overview` | [Mission Map](/ja/usage/mission-map/) を開閉する |
| `check_for_updates` | Calyx のアップデートを確認する |

設定例:

```
keybind = super+shift+enter=toggle_split_zoom
keybind = super+ctrl+r=prompt_surface_title
```

## クリップボード貼り付け確認

Ghostty の `clipboard-paste-protection` 設定に従って、危険な可能性のある内容を貼り付ける前に確認ダイアログを表示します。
詳細は [セキュリティと通知](/ja/usage/security/) を参照してください。
