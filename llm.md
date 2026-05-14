# Light Minimal Style Guide

這份 style guide 對應 `styles.css`，目標是讓之後產生任何 HTML 時，只要引入同一份 CSS，就能得到淡色系、簡單利落、可讀性穩定的基礎介面。

```html
<link rel="stylesheet" href="https://milkmidi.github.io/shared-styles/styles.css">
```

## Design Direction

- 風格：淡色系、乾淨、低干擾、留白清楚。
- Primary color：`#00d68f`。
- 適合用途：表單頁、工具頁、後台頁、內容頁、簡單 landing section。
- 介面重點：清楚的焦點狀態、穩定的間距、原生 HTML 元素即可使用。

## Color Tokens

| Token | Value | Usage |
| --- | --- | --- |
| `--color-primary` | `#00d68f` | 主要按鈕、焦點、連結強調 |
| `--color-primary-hover` | `#00bf7f` | 主要互動 hover |
| `--color-primary-soft` | `#e8fff7` | 淡色背景、提示區塊 |
| `--color-bg` | `#f7fbfa` | 頁面背景 |
| `--color-surface` | `#ffffff` | 卡片、表單容器 |
| `--color-border` | `#d9e7e3` | 邊框 |
| `--color-text` | `#17211f` | 主要文字 |
| `--color-muted` | `#66736f` | 次要文字 |
| `--color-danger` | `#e5484d` | 錯誤或危險操作 |

## Typography

- 英文字體使用 `Inter`，並保留系統字體 fallback。
- 內文基準為 `16px`，行高 `1.6`。
- 標題保持清楚但不誇張，適合工具型與內容型頁面。

建議標題層級：

```html
<h1>Page title</h1>
<p class="lead">Short supporting description.</p>
<h2>Section title</h2>
```

## Layout Helpers

```html
<main class="container">
  <section class="section">
    ...
  </section>
</main>
```

- `.container`：最大寬度與左右 padding。
- `.section`：標準上下間距。
- `.stack`：垂直排列內容。
- `.cluster`：水平排列按鈕或短元素，會自動換行。
- `.card`：獨立內容卡片，圓角固定在簡潔範圍。

## Buttons

原生 `button` 與 `.button` 都會套用主要樣式。

```html
<button type="button">Save</button>
<a class="button" href="#">Continue</a>
<button class="button-secondary">Cancel</button>
<button class="button-ghost">Preview</button>
<button class="button-danger">Delete</button>
```

Button variants：

- Default / `.button-primary`：主要行動。
- `.button-secondary`：次要行動。
- `.button-ghost`：低權重行動。
- `.button-danger`：刪除、移除、不可逆操作。

## Forms

`input`、`select`、`textarea` 可直接使用，包含 focus、disabled、placeholder 狀態。

```html
<form class="stack">
  <label for="name">Name</label>
  <input id="name" name="name" type="text" placeholder="Your name">

  <label for="role">Role</label>
  <select id="role" name="role">
    <option>Designer</option>
    <option>Engineer</option>
  </select>

  <label for="note">Note</label>
  <textarea id="note" name="note" rows="4"></textarea>

  <button type="submit">Submit</button>
</form>
```

建議表單結構：

- 每個欄位都使用 `label`。
- 輔助說明使用 `.help-text`。
- 錯誤訊息使用 `.error-text`。
- 必填、錯誤與成功狀態可用 `aria-invalid="true"` 或 `.is-invalid`、`.is-valid`。

```html
<label for="email">Email</label>
<input id="email" type="email" aria-invalid="true">
<p class="error-text">Please enter a valid email.</p>
```

## Tables

```html
<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Project A</td>
      <td><span class="badge">Active</span></td>
    </tr>
  </tbody>
</table>
```

## Feedback

```html
<p class="alert">Saved successfully.</p>
<p class="alert alert-danger">Something went wrong.</p>
<span class="badge">New</span>
```

## Accessibility Notes

- Focus 狀態使用明顯但不刺眼的 primary outline。
- 互動元素有 `:disabled` 狀態。
- 顏色不應是唯一資訊來源，錯誤狀態建議搭配文字說明。
- 建議按鈕與輸入框高度維持至少 `40px`，方便點擊與觸控。
