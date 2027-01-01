# 設定とシナリオの例

作業フォルダに次の4つを写し、対象の画面に合わせて直す。項目名とセレクタは例なので、必ず対象のテンプレートで確かめる。

- [準備と実行](#準備と実行)
- [playwright.config.js](#playwrightconfigjs)
- [helpers.js](#helpersjs)
- [例1: 管理画面で保存し、開き直して確かめる](#例1-管理画面で保存し開き直して確かめる)
- [例2: メールフォームを送信し、管理画面で受信を確かめる](#例2-メールフォームを送信し管理画面で受信を確かめる)

## 準備と実行

初回だけ、利用者の了解を得て導入する。

```bash
npm init -y
npm install --save-dev --save-exact @playwright/test@1.66.1   # 版は固定する
npx playwright install chromium   # インストール済みの Chrome を使うなら不要
```

認証情報は、利用者が自分のターミナルで設定して実行する。

```bash
export BASE_URL='https://localhost'
export ADMIN_EMAIL='テスト用アカウントのメールアドレス'
read -s ADMIN_PASSWORD && export ADMIN_PASSWORD   # 入力は画面に出ない
npx playwright test
```

インストール済みの Chrome を使うときは `PW_CHANNEL=chrome`、画面を見ながら動かすときは `--headed` を付ける。

## playwright.config.js

```js
const { defineConfig } = require('@playwright/test');
const { BASE_URL } = require('./helpers');

module.exports = defineConfig({
  testDir: './tests',
  workers: 1, // 同じフォームやデータを順番に扱う
  retries: 0, // 再試行は二重送信になる
  reporter: 'list',
  use: {
    baseURL: BASE_URL,
    channel: process.env.PW_CHANNEL || undefined,
    ignoreHTTPSErrors: true,
    locale: 'ja-JP',
    screenshot: 'only-on-failure',
    trace: 'off', // ログインの入力値が記録に残るため
    video: 'off',
  },
});
```

## helpers.js

```js
const { expect } = require('@playwright/test');

const BASE_URL = process.env.BASE_URL || 'https://localhost';
const ADMIN_PATH = process.env.ADMIN_PATH || '/baser/admin';
const MARKER_PREFIX = 'PWTEST-'; // 片付けの目印

// ローカル以外では動かさない。テスト環境で使うときは、ホスト名を利用者に確かめて ALLOW_HOST で渡す
const { hostname } = new URL(BASE_URL);
const isLocal = /^(localhost|127\.0\.0\.1|.+\.localhost|.+\.test)$/.test(hostname);
if (!isLocal && hostname !== process.env.ALLOW_HOST) {
  throw new Error(`許可していない接続先です: ${hostname}`);
}

/** コンソールのエラーと 4xx / 5xx を集める。page.goto() の前に呼ぶ */
function watchProblems(page) {
  const problems = [];
  page.on('console', (message) => {
    if (message.type() === 'error') problems.push(`console: ${message.text()}`);
  });
  page.on('pageerror', (error) => problems.push(`pageerror: ${error.message}`));
  page.on('response', (response) => {
    if (response.status() >= 400) problems.push(`${response.status()}: ${response.url()}`);
  });
  return problems;
}

/** いま開いている画面に PHP のエラー表示がなく、集めた問題もないこと。画面が変わるたびに呼ぶ */
async function expectNoProblems(page, problems) {
  await expect(page.locator('body')).not.toContainText(/(Fatal error|Warning|Notice|Deprecated): /);
  expect(problems).toEqual([]);
}

/** 保存する。JavaScript が確認処理のあとで送信する画面もあるので、POST の応答と次の画面の表示まで待つ */
async function save(page) {
  await Promise.all([
    page.waitForResponse((r) => r.request().method() === 'POST' && r.request().isNavigationRequest()),
    page.waitForEvent('load'),
    page.locator('#BtnSave').click(),
  ]);
}

async function login(page) {
  const { ADMIN_EMAIL, ADMIN_PASSWORD } = process.env;
  if (!ADMIN_EMAIL || !ADMIN_PASSWORD) throw new Error('ADMIN_EMAIL と ADMIN_PASSWORD を設定してください');
  await page.goto(`${ADMIN_PATH}/baser-core/users/login`);
  await page.locator('input[name="email"]').fill(ADMIN_EMAIL);
  await page.locator('input[name="password"]').fill(ADMIN_PASSWORD);
  await page.locator('#BtnLogin').click();
  await expect(page, 'ログインできること（認証情報と二段階認証を確認）').not.toHaveURL(/\/users\/login/);
}

module.exports = { BASE_URL, ADMIN_PATH, MARKER_PREFIX, watchProblems, expectNoProblems, save, login };
```

## 例1: 管理画面で保存し、開き直して確かめる

`tests/save.spec.js`。`EDIT_PATH` は対象の編集画面、`#title` は対象の項目の `id` に直す。

**書き換えてよい確認用のデータ**を使う。既存のデータを使うと、値を戻しても更新日時は戻らず、エディタが本文を整形して保存し直すこともある。

```js
const { test, expect } = require('@playwright/test');
const { ADMIN_PATH, MARKER_PREFIX, watchProblems, expectNoProblems, save, login } = require('../helpers');

const EDIT_PATH = `${ADMIN_PATH}/bc-sample/samples/edit/${process.env.TARGET_ID}`;

test('編集した値が、開き直しても残っている', async ({ page }) => {
  const problems = watchProblems(page);
  await login(page);
  await page.goto(EDIT_PATH);

  const field = page.locator('#title'); // name ではなく id で指す（下の注意を参照）
  const original = await field.inputValue();
  const value = `${MARKER_PREFIX}${Date.now()}`;
  try {
    await field.fill(value);
    await save(page);

    await page.goto(EDIT_PATH); // 表示だけでなく、残った値を読む
    await expect(field).toHaveValue(value);
    await expectNoProblems(page, problems);
  } finally {
    await page.goto(EDIT_PATH);
    await field.fill(original);
    await save(page);
    await page.goto(EDIT_PATH);
    await expect(field, '元の値に戻ったこと').toHaveValue(original);
  }
});
```

- 管理画面には「ルール追加」用の隠しフォームがあり、`name` や `url` などの `name` 属性が編集フォームと重なる。`input[name="name"]` のような指定は2件に当たって失敗するので、`id` で指す。
- CKEditor のある画面では、エディタの表示（`.cke_contents` など）を待ってから保存する。
- 公開側への反映は、`browser.newContext()` で開いた**未ログインの画面**で確かめる。対象が公開状態・公開期間内であることを先に見る。
- 入力エラーの確認は、保存後にエラー文が出ることと、開き直して**元の値のまま**であることの両方を見る。
- 報告に画像を付けるときは、要所で `page.screenshot({ path: 'shots/名前.png', fullPage: true })` を足す（設定の `only-on-failure` は失敗時だけ残す）。

## 例2: メールフォームを送信し、管理画面で受信を確かめる

`tests/mail.spec.js`。項目は初期データの「お問い合わせ」の例。初期データでは**画像認証が有効**なので、先に外しておく。先に、メールの行き先がメールキャッチャーであることを確かめる。

```js
const { test, expect } = require('@playwright/test');
const { ADMIN_PATH, MARKER_PREFIX, watchProblems, expectNoProblems, login } = require('../helpers');

const FORM_PATH = process.env.FORM_PATH || '/contact/';
const LIST_PATH = `${ADMIN_PATH}/bc-mail/mail_messages/index/${process.env.MAIL_CONTENT_ID || '1'}`;

test('入力 → 確認 → 送信 → 管理画面で受信', async ({ page, browser }) => {
  const problems = watchProblems(page);
  const stamp = Date.now();
  const marker = `${MARKER_PREFIX}${stamp}`;
  const email = `pwtest-${stamp}@example.com`; // 実在の宛先に届かないドメイン
  const lines = ['1行目', '2行目 <b>太字にしない</b> & "引用"'];

  await page.goto(FORM_PATH);
  expect(await page.locator('input[name="auth_captcha"]').count(), '画像認証が無効なこと').toBe(0);
  await page.locator('input[name="name_1"]').fill('動作確認');
  await page.locator('input[name="name_2"]').fill(marker);
  await page.locator('input[name="email_1"]').fill(email);
  await page.locator('input[name="email_2"]').fill(email);
  await page.locator('select[name="root"]').selectOption({ index: 1 }); // 必須の選択項目
  await page.locator('textarea[name="message"]').fill(lines.join('\n'));
  await page.locator('#BtnMessageConfirm').click();

  await expect(page.locator('#BtnMessageSubmit'), '確認画面へ進むこと').toBeVisible();
  for (const text of [marker, email, ...lines]) {
    await expect(page.locator('.bs-mail-form')).toContainText(text);
  }
  await expectNoProblems(page, problems);
  await page.locator('#BtnMessageSubmit').click();
  await expect(page, '完了画面へ進むこと').toHaveURL(/\/thanks\/?$/);
  await expectNoProblems(page, problems);

  // 公開側は訪問者のまま保ち、管理画面は別のセッションで開く
  const context = await browser.newContext();
  const admin = await context.newPage();
  const adminProblems = watchProblems(admin);
  await login(admin);
  await admin.goto(LIST_PATH);
  const row = admin.locator('tr').filter({ hasText: marker });
  await expect(row, '1件だけ保存されていること').toHaveCount(1);

  await row.locator('a.btn-view').click();
  for (const text of [marker, email, ...lines]) {
    await expect(admin.locator('body')).toContainText(text);
  }
  await expectNoProblems(admin, adminProblems);
  await context.close();
});
```

外部サイトへの転送（OAuth の認可後の戻り先など）を確かめるときは、`page.route()` ではリダイレクト先を受け取れない。`page.on('request', ...)` で URL を見る。

メールの到着まで見るときは、メールキャッチャーの画面か API で、目印を含むメールが宛先ごとに1通ずつ届いたことを確かめる。見ていなければ「未確認」と報告する。

確認が終わったら、受信一覧の `PWTEST-` の行を、利用者の了解を得てから消す。
