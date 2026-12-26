# デザイントークン

LANE の管理画面のトークン。値は Figma（[デザイン方針](index.md) の「取り込み元」）の Variables・スタイルと、対応表のフレームで使われている値を写す。Variables の取り込むモードは Color コレクションの Light だけ。

CSS カスタムプロパティの名前は、Variables の WEB codeSyntax（Figma の参照コードが `var(--…)` に書く名前）をそのまま使う。Variables の無い値だけ、`--text-*`・`--leading-*`・`--space-*` などの名前を付ける。色は OKLCH で書き、HEX を併記する。OKLCH は HEX に戻して Figma の HEX と一致する。

## カラー

### Primitives

Figma の Primitives コレクション（モード Value）。直接使わず、下の Color のトークンから参照する。

| トークン | Figma | OKLCH | HEX |
| --- | --- | --- | --- |
| `--lane-raw-canvas` | color/canvas | `oklch(96.3% 0.002 145.6)` | `#F2F3F2` |
| `--lane-raw-surface` | color/surface | `oklch(100% 0 0)` | `#FFFFFF` |
| `--lane-raw-sidebar` | color/sidebar | `oklch(98.9% 0.004 121.6)` | `#FBFCF9` |
| `--lane-raw-input` | color/input | `oklch(99% 0.003 128.5)` | `#FBFCFA` |
| `--lane-raw-soft` | color/soft | `oklch(97.2% 0.004 121.6)` | `#F5F6F3` |
| `--lane-raw-hover` | color/hover | `oklch(96.7% 0.007 124.4)` | `#F3F5F0` |
| `--lane-raw-selected` | color/selected | `oklch(94.7% 0.017 128.7)` | `#EAF0E4` |
| `--lane-raw-ink` | color/ink | `oklch(29.5% 0.009 159.5)` | `#292E2B` |
| `--lane-raw-muted` | color/muted | `oklch(62.8% 0.014 149.1)` | `#838B84` |
| `--lane-raw-line` | color/line | `oklch(94.7% 0.005 134.9)` | `#ECEEEB` |
| `--lane-raw-border` | color/border | `oklch(91.2% 0.014 128.6)` | `#DFE4DA` |
| `--lane-raw-primary` | color/primary | `oklch(32.9% 0.021 142.4)` | `#2F382E` |
| `--lane-raw-primaryHover` | color/primaryHover | `oklch(42.5% 0.035 135.8)` | `#465340` |
| `--lane-raw-green` | color/green | `oklch(57.6% 0.064 136)` | `#68825C` |
| `--lane-raw-amber` | color/amber | `oklch(59.7% 0.094 75.5)` | `#A07739` |
| `--lane-raw-info` | color/info | `oklch(62.4% 0.031 243.4)` | `#788A99` |
| `--lane-raw-danger` | color/danger | `oklch(54.7% 0.114 30.2)` | `#A95447` |
| `--lane-raw-warningSurface` | color/warningSurface | `oklch(97% 0.011 89.7)` | `#F8F5ED` |
| `--lane-raw-focus` | color/focus | `oklch(47.9% 0.061 133.8)` | `#4F6541` |
| `--lane-raw-textSecondary` | color/textSecondary | `oklch(51.198% 0.02226 140.465)` | `#606A5E` |
| `--lane-raw-textInfo` | color/textInfo | `oklch(51.7% 0.039 236.6)` | `#536C7C` |
| `--lane-raw-textWarning` | color/textWarning | `oklch(52.4% 0.084 73.4)` | `#87622E` |
| `--lane-raw-textSuccess` | color/textSuccess | `oklch(50.1% 0.061 137)` | `#536C49` |
| `--lane-raw-controlBorder` | color/controlBorder | `oklch(63.6% 0.033 136.2)` | `#82907C` |

補助文字 `#606A5E` と選択面 `#EAF0E4` のコントラスト比は 4.86:1、白地では 5.64:1。

### Color（Light）

Figma の Color コレクション。画面はこのトークンを使う。値はすべて同名の Primitives を参照する。用途は Figma の Variables の scope（塗り・文字・線）から決まる。

| トークン | Figma | 参照先 | 用途（scope） | Figma での使われ方 |
| --- | --- | --- | --- | --- |
| `--lane-canvas` | canvas | `--lane-raw-canvas` | 塗り | AppHeader の地 |
| `--lane-surface` | surface | `--lane-raw-surface` | 塗り | Input・Dialog・MediaTile の地、Primary の Button の文字 |
| `--lane-sidebar` | sidebar | `--lane-raw-sidebar` | 塗り | Sidebar |
| `--lane-input` | input | `--lane-raw-input` | 塗り | P09 のフレームだけで使う |
| `--soft` | soft | `--lane-raw-soft` | 塗り | SegmentedControl の地、Primary の Button の Disabled |
| `--hover` | hover | `--lane-raw-hover` | 塗り | 各コンポーネントの Hover、ResponseRow の Selected |
| `--selected` | selected | `--lane-raw-selected` | 塗り | NavigationItem・ContentRow・IconButton の Selected |
| `--ink` | ink | `--lane-raw-ink` | 塗り・文字・線 | 本文の文字 |
| `--muted` | muted | `--lane-raw-muted` | 塗り・文字・線 | P08 の 3 フレームの塗り |
| `--line` | line | `--lane-raw-line` | 線 | ContentRow・KeyValueRow の区切り、MediaTile・Toolbar の枠 |
| `--lane-border` | border | `--lane-raw-border` | 線 | Input・SearchInput・Secondary の Button・RichText・Dialog の枠 |
| `--lane-primary` | primary | `--lane-raw-primary` | 塗り | Primary の Button の地 |
| `--lane-primaryHover` | primaryHover | `--lane-raw-primaryHover` | 塗り | Primary の Button の Hover |
| `--green` | green | `--lane-raw-green` | 塗り・文字・線 | 対応表のフレームでは使わない |
| `--amber` | amber | `--lane-raw-amber` | 塗り・文字・線 | P15 参照の不整合の 2 フレームの線 |
| `--lane-info` | info | `--lane-raw-info` | 塗り・文字・線 | 対応表のフレームでは使わない |
| `--lane-danger` | danger | `--lane-raw-danger` | 塗り・文字・線 | Danger の Button の文字。破棄・削除・利用解除・削除を伴う保存期間の適用 |
| `--lane-warningSurface` | warningSurface | `--lane-raw-warningSurface` | 塗り | 注意を示す面（P09 入力エラー・競合など） |
| `--lane-focus` | focus | `--lane-raw-focus` | 線 | 各コンポーネントの Focus の輪郭 |
| `--lane-textSecondary` | textSecondary | `--lane-raw-textSecondary` | 塗り・文字・線 | 補助の文字、StatusIndicator の Neutral |
| `--lane-textInfo` | textInfo | `--lane-raw-textInfo` | 塗り・文字・線 | InlineNotice・StatusIndicator の Info。参照先の同時公開などの影響 |
| `--lane-textWarning` | textWarning | `--lane-raw-textWarning` | 塗り・文字・線 | Input の Error の枠、InlineNotice の Warning |
| `--lane-textSuccess` | textSuccess | `--lane-raw-textSuccess` | 塗り・文字・線 | 成功の文字（StatusIndicator の Success） |
| `--lane-controlBorder` | controlBorder | `--lane-raw-controlBorder` | 線 | 一覧の選択中・P15・P19 権限の変更などのフレームの線 |

## タイポグラフィ

### 書体

| トークン | 値 | 用途 |
| --- | --- | --- |
| `--font-base` | `"Noto Sans JP", sans-serif` | 全体の書体。Google Fonts から 400・500 を読み込む |
| `--font-latin` | `"Noto Sans JP", sans-serif` | 英数字の補助表示。本文と同じ書体を使う |

### ウェイトと字間

| トークン | 値 | Figma |
| --- | --- | --- |
| `--font-weight-regular` | `400` | Regular |
| `--font-weight-medium` | `500` | Medium |
| `--tracking-normal` | `0` | 全テキストの letterSpacing 0px |

### サイズ

| トークン | 値 |
| --- | --- |
| `--text-10` | `10px` |
| `--text-11` | `11px` |
| `--text-12` | `12px` |
| `--text-13` | `13px` |
| `--text-14` | `14px` |
| `--text-15` | `15px` |
| `--text-16` | `16px` |
| `--text-17` | `17px` |
| `--text-19` | `19px` |
| `--text-20` | `20px` |
| `--text-22` | `22px` |
| `--text-28` | `28px` |
| `--text-32` | `32px` |

### 行の高さ

| トークン | 値 |
| --- | --- |
| `--leading-16` | `16px` |
| `--leading-17` | `17px` |
| `--leading-19` | `19px` |
| `--leading-20` | `20px` |
| `--leading-22` | `22px` |
| `--leading-24` | `24px` |
| `--leading-25` | `25px` |
| `--leading-27` | `27px` |
| `--leading-28` | `28px` |
| `--leading-29` | `29px` |
| `--leading-32` | `32px` |
| `--leading-33` | `33px` |
| `--leading-37` | `37px` |
| `--leading-47` | `47px` |
| `--leading-53` | `53px` |

### テキストスタイル

Figma のローカルのテキストスタイル。どれも字間 0。

| スタイル | 書体 | ウェイト | サイズ | 行の高さ |
| --- | --- | --- | --- | --- |
| Title/19 | `--font-base` | `--font-weight-medium` | `--text-19` | `--leading-32` |
| Dialog/15 | `--font-base` | `--font-weight-medium` | `--text-15` | `--leading-25` |
| Body/14 | `--font-base` | `--font-weight-regular` | `--text-14` | `--leading-24` |
| Body/13 | `--font-base` | `--font-weight-regular` | `--text-13` | `--leading-22` |
| Control/13 | `--font-base` | `--font-weight-medium` | `--text-13` | `--leading-22` |
| Label/12 | `--font-base` | `--font-weight-regular` | `--text-12` | `--leading-20` |
| Control/12 | `--font-base` | `--font-weight-medium` | `--text-12` | `--leading-20` |
| Label/11 | `--font-base` | `--font-weight-regular` | `--text-11` | `--leading-19` |
| Meta/10 | `--font-base` | `--font-weight-regular` | `--text-10` | `--leading-17` |
| Docs/32 | `--font-base` | `--font-weight-medium` | `--text-32` | `--leading-53` |
| Docs/20 | `--font-base` | `--font-weight-medium` | `--text-20` | `--leading-33` |
| Latin/12 | `--font-latin` | `--font-weight-regular` | `--text-12` | `--leading-20` |
| Latin/10 | `--font-latin` | `--font-weight-regular` | `--text-10` | `--leading-17` |

### フレームで使われている組み合わせ

画面はテキストスタイルと、次の直接指定の組み合わせを使う。新しい要素は用途に合うテキストスタイルを優先する。

| 書体 | ウェイト | サイズ / 行の高さ |
| --- | --- | --- |
| `--font-base` | medium | 12/20, 13/20, 13/22, 14/24, 15/24, 15/25, 15/32, 16/27, 17/29, 19/32, 22/37, 28/47 |
| `--font-base` | regular | 10/20, 11/16, 11/19, 12/20, 12/24, 13/22, 13/28, 14/24, 15/25, 16/27, 17/29 |
| `--font-latin` | regular | 13/22 |

## スペーシング

### Metrics の余白

Figma の Metrics コレクションの `space/N`（scope は gap）。値は Primitives の `number/N`（`--lane-raw-N`）を参照し、N px になる。余白（padding）と間隔（gap）の両方に使う。

`--lane-space-N` の N: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 22, 23, 24, 25, 26, 27, 28, 29, 30, 32, 34, 35, 36, 38, 40, 42, 44, 48, 56, 60, 64, 68, 72, 80, 88, 96, 999

`--lane-raw-N`（Primitives の `number/N`）の N も同じ集合。

### Variables の無い余白

| トークン | 値 | 出現 |
| --- | --- | --- |
| `--space-100` | `100px` | P15 の受付管理のみ・開始不可の 5 フレームの padding |

## 角丸

Figma の Metrics コレクションの `radius/N`（scope は角丸）。値は `--lane-raw-N` を参照する。

| トークン | 値 | 使われ方 |
| --- | --- | --- |
| `--lane-radius-0` | `0` | Tab |
| `--lane-radius-5` | `5px` | Checkbox |
| `--lane-radius-8` | `8px` | Input、Select、SearchInput |
| `--lane-radius-9` | `9px` | Button、IconButton、NavigationItem |
| `--lane-radius-10` | `10px` | RichText、RepeatItem、ResponseRow、SegmentedControl |
| `--lane-radius-12` | `12px` | MediaTile、Dialog、メニュー・ポップオーバー・確認のフレーム |
| `--lane-radius-17` | `17px` | |
| `--lane-radius-18` | `18px` | |
| `--lane-radius-22` | `22px` | ナビゲーションを持つ画面のフレーム |
| `--lane-radius-999` | `999px` | 円形 |

### Variables の無い角丸

| トークン | 値 | 出現 |
| --- | --- | --- |
| `--radius-1` | `1px` | P08 選択中（40:2953）と P17 回答選択中（377:799） |

## 線の太さ

Variables は無い。フレームで使われている値をそのまま持つ。

| トークン | 値 | 使われ方 |
| --- | --- | --- |
| `--stroke-0-9` | `0.9px` | |
| `--stroke-1` | `1px` | 区切り線、枠 |
| `--stroke-1-2` | `1.2px` | |
| `--stroke-1-35` | `1.35px` | |
| `--stroke-1-5` | `1.5px` | |
| `--stroke-1-8` | `1.8px` | P21（316:2236・322:1454） |
| `--stroke-2` | `2px` | フォーカスの輪郭（各コンポーネントの Focus） |
| `--stroke-3` | `3px` | P02 申請済み（317:236） |
| `--stroke-5` | `5px` | P09 競合（35:2229）、P11（35:2438）、P07（317:179）、P21（316:2236・322:1454） |

## 影

Figma のエフェクトスタイル。どれも 1 層の drop shadow で、広がり 0。

| トークン | Figma | 値 |
| --- | --- | --- |
| `--shadow-menu` | Shadow/Menu | `0 8px 30px oklch(31.1% 0.049 134.2 / 0.08)`（`#26361C` 不透明度 0.08） |
| `--shadow-dialog` | Shadow/Dialog | `0 12px 40px oklch(25.3% 0.028 144.7 / 0.09)`（`#1A261A` 不透明度 0.09） |
| `--shadow-toast` | Shadow/Toast | `0 8px 30px oklch(31.1% 0.049 134.2 / 0.12)`（`#26361C` 不透明度 0.12） |

## 不透明度

| トークン | 値 | 使われ方 |
| --- | --- | --- |
| `--opacity-disabled` | `0.45` | Button・Input の Disabled。P15（485:3389）、P16（487:3726）、P28（426:1257・433:8816）、P18 再送待ち（427:356・433:8721・404:5729・432:8412） |
| `--opacity-50` | `0.5` | P09 公開済み（404:5522） |
| `--opacity-55` | `0.55` | P07（317:179） |

## トランジション

| トークン | 値 |
| --- | --- |
| `--transition-default` | `120ms ease-out` |

## ブレークポイント

モバイルファーストの `min-width`。未指定（640px 未満）がモバイルの基準。

| 名前 | 最小幅 | メディアクエリ |
| --- | --- | --- |
| (base) | 0px | （未指定） |
| `sm` | 640px | `@media (min-width: 640px)` |
| `md` | 768px | `@media (min-width: 768px)` |
| `lg` | 1024px | `@media (min-width: 1024px)` |
| `xl` | 1280px | `@media (min-width: 1280px)` |
| `2xl` | 1536px | `@media (min-width: 1536px)` |

CSS カスタムプロパティはメディアクエリの条件に使えないため、メディアクエリには数値を直接書く。デスクトップとモバイルを切り替える幅は [デザイン方針](index.md) の「レスポンシブ戦略」が定める。

## ビューポートで変わる値

デスクトップ（1440px のフレーム）とモバイル（390px のフレーム）で、次の値が変わる。どれも上のトークンにある。

| 対象 | デスクトップ | モバイル |
| --- | --- | --- |
| 画面の外側の余白 | 左右と下 `--lane-space-24`（Workspace margin） | `--lane-space-16`（Mobile content） |
| ヘッダーの内側の余白 | 上下 `--lane-space-16`、左右 `--lane-space-24`（AppHeader） | `--lane-space-16`（Mobile navigation） |
| 内容の要素の間隔 | フレームの値（`--lane-space-24` など） | `--lane-space-16`（Mobile content） |

## CSS

```css
:root {
  /* Primitives: color */
  --lane-raw-canvas: oklch(96.3% 0.002 145.6); /* #F2F3F2 */
  --lane-raw-surface: oklch(100% 0 0); /* #FFFFFF */
  --lane-raw-sidebar: oklch(98.9% 0.004 121.6); /* #FBFCF9 */
  --lane-raw-input: oklch(99% 0.003 128.5); /* #FBFCFA */
  --lane-raw-soft: oklch(97.2% 0.004 121.6); /* #F5F6F3 */
  --lane-raw-hover: oklch(96.7% 0.007 124.4); /* #F3F5F0 */
  --lane-raw-selected: oklch(94.7% 0.017 128.7); /* #EAF0E4 */
  --lane-raw-ink: oklch(29.5% 0.009 159.5); /* #292E2B */
  --lane-raw-muted: oklch(62.8% 0.014 149.1); /* #838B84 */
  --lane-raw-line: oklch(94.7% 0.005 134.9); /* #ECEEEB */
  --lane-raw-border: oklch(91.2% 0.014 128.6); /* #DFE4DA */
  --lane-raw-primary: oklch(32.9% 0.021 142.4); /* #2F382E */
  --lane-raw-primaryHover: oklch(42.5% 0.035 135.8); /* #465340 */
  --lane-raw-green: oklch(57.6% 0.064 136); /* #68825C */
  --lane-raw-amber: oklch(59.7% 0.094 75.5); /* #A07739 */
  --lane-raw-info: oklch(62.4% 0.031 243.4); /* #788A99 */
  --lane-raw-danger: oklch(54.7% 0.114 30.2); /* #A95447 */
  --lane-raw-warningSurface: oklch(97% 0.011 89.7); /* #F8F5ED */
  --lane-raw-focus: oklch(47.9% 0.061 133.8); /* #4F6541 */
  --lane-raw-textSecondary: oklch(51.198% 0.02226 140.465); /* #606A5E */
  --lane-raw-textInfo: oklch(51.7% 0.039 236.6); /* #536C7C */
  --lane-raw-textWarning: oklch(52.4% 0.084 73.4); /* #87622E */
  --lane-raw-textSuccess: oklch(50.1% 0.061 137); /* #536C49 */
  --lane-raw-controlBorder: oklch(63.6% 0.033 136.2); /* #82907C */

  /* Primitives: number */
  --lane-raw-0: 0px;
  --lane-raw-1: 1px;
  --lane-raw-2: 2px;
  --lane-raw-3: 3px;
  --lane-raw-4: 4px;
  --lane-raw-5: 5px;
  --lane-raw-6: 6px;
  --lane-raw-7: 7px;
  --lane-raw-8: 8px;
  --lane-raw-9: 9px;
  --lane-raw-10: 10px;
  --lane-raw-11: 11px;
  --lane-raw-12: 12px;
  --lane-raw-13: 13px;
  --lane-raw-14: 14px;
  --lane-raw-15: 15px;
  --lane-raw-16: 16px;
  --lane-raw-17: 17px;
  --lane-raw-18: 18px;
  --lane-raw-19: 19px;
  --lane-raw-20: 20px;
  --lane-raw-22: 22px;
  --lane-raw-23: 23px;
  --lane-raw-24: 24px;
  --lane-raw-25: 25px;
  --lane-raw-26: 26px;
  --lane-raw-27: 27px;
  --lane-raw-28: 28px;
  --lane-raw-29: 29px;
  --lane-raw-30: 30px;
  --lane-raw-32: 32px;
  --lane-raw-34: 34px;
  --lane-raw-35: 35px;
  --lane-raw-36: 36px;
  --lane-raw-38: 38px;
  --lane-raw-40: 40px;
  --lane-raw-42: 42px;
  --lane-raw-44: 44px;
  --lane-raw-48: 48px;
  --lane-raw-56: 56px;
  --lane-raw-60: 60px;
  --lane-raw-64: 64px;
  --lane-raw-68: 68px;
  --lane-raw-72: 72px;
  --lane-raw-80: 80px;
  --lane-raw-88: 88px;
  --lane-raw-96: 96px;
  --lane-raw-999: 999px;

  /* Color (Light) */
  --lane-canvas: var(--lane-raw-canvas);
  --lane-surface: var(--lane-raw-surface);
  --lane-sidebar: var(--lane-raw-sidebar);
  --lane-input: var(--lane-raw-input);
  --soft: var(--lane-raw-soft);
  --hover: var(--lane-raw-hover);
  --selected: var(--lane-raw-selected);
  --ink: var(--lane-raw-ink);
  --muted: var(--lane-raw-muted);
  --line: var(--lane-raw-line);
  --lane-border: var(--lane-raw-border);
  --lane-primary: var(--lane-raw-primary);
  --lane-primaryHover: var(--lane-raw-primaryHover);
  --green: var(--lane-raw-green);
  --amber: var(--lane-raw-amber);
  --lane-info: var(--lane-raw-info);
  --lane-danger: var(--lane-raw-danger);
  --lane-warningSurface: var(--lane-raw-warningSurface);
  --lane-focus: var(--lane-raw-focus);
  --lane-textSecondary: var(--lane-raw-textSecondary);
  --lane-textInfo: var(--lane-raw-textInfo);
  --lane-textWarning: var(--lane-raw-textWarning);
  --lane-textSuccess: var(--lane-raw-textSuccess);
  --lane-controlBorder: var(--lane-raw-controlBorder);

  /* Metrics: space */
  --lane-space-0: var(--lane-raw-0);
  --lane-space-1: var(--lane-raw-1);
  --lane-space-2: var(--lane-raw-2);
  --lane-space-3: var(--lane-raw-3);
  --lane-space-4: var(--lane-raw-4);
  --lane-space-5: var(--lane-raw-5);
  --lane-space-6: var(--lane-raw-6);
  --lane-space-7: var(--lane-raw-7);
  --lane-space-8: var(--lane-raw-8);
  --lane-space-9: var(--lane-raw-9);
  --lane-space-10: var(--lane-raw-10);
  --lane-space-11: var(--lane-raw-11);
  --lane-space-12: var(--lane-raw-12);
  --lane-space-13: var(--lane-raw-13);
  --lane-space-14: var(--lane-raw-14);
  --lane-space-15: var(--lane-raw-15);
  --lane-space-16: var(--lane-raw-16);
  --lane-space-17: var(--lane-raw-17);
  --lane-space-18: var(--lane-raw-18);
  --lane-space-19: var(--lane-raw-19);
  --lane-space-20: var(--lane-raw-20);
  --lane-space-22: var(--lane-raw-22);
  --lane-space-23: var(--lane-raw-23);
  --lane-space-24: var(--lane-raw-24);
  --lane-space-25: var(--lane-raw-25);
  --lane-space-26: var(--lane-raw-26);
  --lane-space-27: var(--lane-raw-27);
  --lane-space-28: var(--lane-raw-28);
  --lane-space-29: var(--lane-raw-29);
  --lane-space-30: var(--lane-raw-30);
  --lane-space-32: var(--lane-raw-32);
  --lane-space-34: var(--lane-raw-34);
  --lane-space-35: var(--lane-raw-35);
  --lane-space-36: var(--lane-raw-36);
  --lane-space-38: var(--lane-raw-38);
  --lane-space-40: var(--lane-raw-40);
  --lane-space-42: var(--lane-raw-42);
  --lane-space-44: var(--lane-raw-44);
  --lane-space-48: var(--lane-raw-48);
  --lane-space-56: var(--lane-raw-56);
  --lane-space-60: var(--lane-raw-60);
  --lane-space-64: var(--lane-raw-64);
  --lane-space-68: var(--lane-raw-68);
  --lane-space-72: var(--lane-raw-72);
  --lane-space-80: var(--lane-raw-80);
  --lane-space-88: var(--lane-raw-88);
  --lane-space-96: var(--lane-raw-96);
  --lane-space-999: var(--lane-raw-999);
  --space-100: 100px;

  /* Metrics: radius */
  --lane-radius-0: var(--lane-raw-0);
  --lane-radius-5: var(--lane-raw-5);
  --lane-radius-8: var(--lane-raw-8);
  --lane-radius-9: var(--lane-raw-9);
  --lane-radius-10: var(--lane-raw-10);
  --lane-radius-12: var(--lane-raw-12);
  --lane-radius-17: var(--lane-raw-17);
  --lane-radius-18: var(--lane-raw-18);
  --lane-radius-22: var(--lane-raw-22);
  --lane-radius-999: var(--lane-raw-999);
  --radius-1: 1px;

  /* Typography */
  --font-base: "Noto Sans JP", sans-serif;
  --font-latin: "Noto Sans JP", sans-serif;
  --font-weight-regular: 400;
  --font-weight-medium: 500;
  --tracking-normal: 0;
  --text-10: 10px;
  --text-11: 11px;
  --text-12: 12px;
  --text-13: 13px;
  --text-14: 14px;
  --text-15: 15px;
  --text-16: 16px;
  --text-17: 17px;
  --text-19: 19px;
  --text-20: 20px;
  --text-22: 22px;
  --text-28: 28px;
  --text-32: 32px;
  --leading-16: 16px;
  --leading-17: 17px;
  --leading-19: 19px;
  --leading-20: 20px;
  --leading-22: 22px;
  --leading-24: 24px;
  --leading-25: 25px;
  --leading-27: 27px;
  --leading-28: 28px;
  --leading-29: 29px;
  --leading-32: 32px;
  --leading-33: 33px;
  --leading-37: 37px;
  --leading-47: 47px;
  --leading-53: 53px;

  /* Stroke */
  --stroke-0-9: 0.9px;
  --stroke-1: 1px;
  --stroke-1-2: 1.2px;
  --stroke-1-35: 1.35px;
  --stroke-1-5: 1.5px;
  --stroke-1-8: 1.8px;
  --stroke-2: 2px;
  --stroke-3: 3px;
  --stroke-5: 5px;

  /* Shadow */
  --shadow-menu: 0 8px 30px oklch(31.1% 0.049 134.2 / 0.08);
  --shadow-dialog: 0 12px 40px oklch(25.3% 0.028 144.7 / 0.09);
  --shadow-toast: 0 8px 30px oklch(31.1% 0.049 134.2 / 0.12);

  /* Opacity */
  --opacity-disabled: 0.45;
  --opacity-50: 0.5;
  --opacity-55: 0.55;

  /* Transition */
  --transition-default: 120ms ease-out;

  /* Breakpoints（参照用。メディアクエリには数値を直接書く） */
  --bp-sm: 640px;
  --bp-md: 768px;
  --bp-lg: 1024px;
  --bp-xl: 1280px;
  --bp-2xl: 1536px;
}
```
