# 第12回 Webエンジニアリング演習 レポート
## 学籍番号
4724201
## Promiseとawaitの役割
Promiseは、非同期処理が将来返す結果を表す。

awaitはPromiseの処理が完了するまで待ち、結果を受け取るために使用する。

今回の実装では、server/todos.tsにTODOを取得する関数を作成した。

import"server-only";
import type{Todo}from"@/lib/types";

const todos: Todo[] = [ 
    {id:1,title:"Next.jsを学ぶ",completed:true},
    {id:2,title:"実行場所を分ける",completed:false},
];

export async function getTodos():Promise<Todo[]> {
    await new Promise<void>((resolve) =>setTimeout(resolve,1500));
    return todos;
}

## 4状態と表示ファイルの対応
今回の実装では、取得状態に応じて次のように表示を分けた。

取得中：loading.tsx で「TODOを読み込み中...」と表示する。
取得成功・1件以上：page.tsxからTodoListにデータを渡して一覧を表示する。
取得成功・0件：page.tsxで「登録されているTODOはない。」と表示する。
取得失敗：error.tsxでエラー内容を案内し、reset()による再試行ボタンを表示する。


## 0件表示の実装と確認
app/todos/page.tsx に三項演算子を使用した条件分岐を追加した。

import{ connection }from"next/server";
import{ getTodos }from"@/server/todos";
import { AddTodoForm } from "./components/AddTodoForm";
import { TodoList } from "./components/TodoList";

export default async function TodosPage() {
  await connection();
  const todos = await getTodos();
  return (
    <main>
      <h1>TODO</h1>
      <AddTodoForm />
      {todos.length === 0
        ? <p>登録されているTODOはない。</p>
        : <TodoList todos={todos} />}
    </main>
  );
}

todos.lengthが0の場合は「登録されているTODOはない。」と表示し、1件以上の場合はTodoListを表示する。

確認のため、server/todos.tsのreturn todosを一時的にreturn []に変更した。その結果、TODOの見出しと入力欄を残したまま、0件のメッセージが表示されることを確認した。

確認後はreturn todosに戻し、通常のTODO一覧が2件表示されることを確認した。

## アプリのリポジトリURL
https://github.com/4724201/web-eng-todo-app

## 確認した画面
- 読み込み中の画面
- TODO一覧が2件表示された画面
- TODOが0件の場合の画面
- TODO取得に失敗した場合の画面