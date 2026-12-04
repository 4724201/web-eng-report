# 第10回 Webエンジニアリング演習 レポート
## 学籍番号
4724201
## URLとファイルの対応
Next.jsのApp Routerでは、appディレクトリ内のフォルダとファイルの構成によってURLが決まる。

今回作成したページとURLの対応は以下のとおりである
URL           ファイル
/             app/page.tsx
/about        app/about/page.tsx
/todos        app/todos/page.tsx

app/todos/page.tsx を作成し、TODOページを追加した。また、next/linkのLinkを使用して、ホーム画面からTODOページへ移動できるようにした。
## layoutとchildrenの役割
app/layout.tsxは各ページに共通するレイアウトを定義するファイルである。

childrenは各ページの内容を受け取るためのものであり、{children}の位置に各ページ固有の内容が表示される。これにより、各ページで共通のナビゲーションを利用できる。

app/layout.tsxのコード↓

import type { ReactNode } from "react";
import Link from "next/link";
import "./globals.css";

type LayoutProps = { children: ReactNode };

export default function RootLayout({ children }: LayoutProps) {
  return (
    <html lang="ja">
      <body>
        <header>
          <nav>
            <Link href="/">Home</Link>
            <Link href="/about">About</Link>
            <Link href="/todos">TODO</Link>
          </nav>
        </header>
        {children}
      </body>
    </html>
  );
}
## 3ページの動作確認
3つのページが正しく表示されることを確認した。

・Homeページ（/）
見出し「Web Engineering TODO」と説明文が表示される。
TODOページへ移動するリンクが表示される。

・Aboutページ（/about）
見出し「このアプリについて」と説明文が表示される。
共通ナビゲーションからトップページやTODOページへ移動できる。

・TODOページ（/todos）
見出し「TODO」と説明文「TODO一覧は今後作成する。」が表示される。
共通ナビゲーションが表示される。


app/page.tsxのコード
import Link from "next/link";

export default function HomePage() {
  return (
    <main>
      <h1>Web Engineering TODO</h1>
      <p>Next.jsでTODOアプリを少しずつ作る。</p>
      <Link href="/todos">TODO</Link>
    </main>
  );
}


app/about/page.tsxのコード
export default function AboutPage() {
  return (
    <main>
        <h1>このアプリについて</h1>
        <p>TypeScriptとNext.jsの基本を学ぶためのTODOアプリである。</p>
    </main>
  );
}


app/todos/page.tsxのコード
export default function TodosPage() {
  return (
    <main>
      <h1>TODO</h1>
      <p>TODO一覧は今後作成する。</p>
    </main>
  );
}