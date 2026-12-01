# 第9回 Webエンジニアリング演習 レポート
## 学籍番号
4724201
## Stateの一覧と役割
todos：TODOリストのデータを保持する。各TODOのID、タイトル、完了状態、期限などを管理する。

title：入力欄に入力されているTODOのタイトルを保持する。入力内容が変更されるとStateが更新され、画面にも反映される。

## 完了ボタンから画面更新まで
TODOの完了状態を切り替えるために、App.tsxにtoggleTodo関数を実装した。

完了ボタンを押すとTodoItem.tsxのonToggle(todo.id)が呼び出され、Propsを通じて渡された関数が実行される。

TodoList.tsxはonToggleをPropsとして受け取り、各TodoItemに渡している。

Stateを管理しているのは親コンポーネントのApp.tsxである。toggleTodo 関数では、setTodosを使って対象のTODOのcompletedを反転させる。Stateが更新されるとReactが画面を再描画し、完了・未完了の表示が切り替わる。

## 空白入力を防ぐコードと確認結果
（空文字・空白のみ・前後空白・通常入力の結果）
入力された文字列の前後の空白を取り除くため、trim()を使用した。

    const normalizedTitle: string = title.trim();

    if (normalizedTitle === "") {
      return;
    }

normalizedTitleが空文字の場合は処理を終了することで、空欄や空白だけのTODOが追加されないようにした。また、TODOのタイトルには normalizedTitleを使用した。

動作確認の結果は以下のとおりである。

空文字・空白のみ：TODOは追加されなかった。
前後空白：前後の空白が取り除かれて追加された。
通常入力：TODOが追加され、追加後は入力欄が空になった。