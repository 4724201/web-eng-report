# 第11回 Webエンジニアリング演習 レポート
## 学籍番号
4724201
## ServerとClientの分担図
app/todos/page.tsx（Server Component）
├── AddTodoForm.tsx（Client Component）
└── TodoList.tsx（Server Component）
    └── TodoItem.tsx（Server Component）
        └── ToggleButton.tsx（Client Component）

Server ComponentではTODO一覧の表示を担当し,
Client Componentでは入力やクリックなどのユーザー操作を担当する。

TodoListとTodoItemはServer Componentのままとし、クリックイベントが必要なToggleButtonだけをClient Componentにした。これにより、必要な部分だけをClient Componentにできる。

## Propsの型と境界を置いた理由
ToggleButton.tsxでは、受け取るPropsの型を以下のように定義した。

type ToggleButtonProps = {
  id: number;
  completed: boolean;
};

idはTODOを識別するための数値であり、completedはTODOが完了しているかどうかを表す真偽値である。

TodoItem.tsxからToggleButtonにidとcompletedを渡している。

<ToggleButton id={todo.id} completed={todo.completed} />

ToggleButton.tsxでは、受け取ったcompletedの値によってボタンの表示を切り替えている。

{completed ? "未完了に戻す" : "完了にする"}

Server ComponentとClient Componentの境界をToggleButtonに
置くことで、一覧表示はServer Componentで行い、
クリックイベントはClient Componentで処理できる。


## 入力とクリックの確認
AddTodoForm.tsxでは、useStateを使用して入力欄の値を管理した。

const [title, setTitle] = useState<string>("");

入力欄の内容が変更されるとStateが更新され、「入力中：」の後に入力した文字が表示されることを確認した。

ToggleButton.tsxでは、クリック時にTODOのIDをConsoleに出力するようにした。

<button
  onClick={() => {
    console.log(id);
  }}
>
  {completed ? "未完了に戻す" : "完了にする"}
</button>

ブラウザでTODO一覧を表示し、入力欄への文字入力とボタンのクリックを確認した。ボタンをクリックすると、対応するTODOのIDがブラウザのConsoleに表示された。