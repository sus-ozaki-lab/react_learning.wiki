# State

## State とは

State は、React コンポーネントが内部で保持する「状態」を指します。画面上に表示されるデータや、ユーザーの操作によって変化する状態を管理するために使用します。State が更新されると、React はそのコンポーネントを再描画し、UI を更新します。

例えば以下のような状態を管理するのに使用されます。

- ボタンが押されたかどうか
- モーダルウィンドウの表示/非表示
- 入力フォームに入力された値
- エラーの有無
  State は、親コンポーネントから受け取る Props とは異なり、コンポーネント内部で変更が可能です。

---

## State の基本構文

関数コンポーネントでは、**useState** フックを利用して State を定義・管理します。

```js
import { useState } from "react";

const [state, setState] = useState(初期値);
```

| 記述     | 説明                                                     |
| :------- | :------------------------------------------------------- |
| state    | 現在の状態を保持する変数                                 |
| setState | state を更新するための関数                               |
| 初期値   | State の初期値。この値はコンポーネントの初期描画時に設定 |

---

## State の使い方

### 例 1：ボタンのクリックで状態を切り替える

```js
import { useState } from "react";

const LikeButton = () => {
  const [liked, setLiked] = useState(false); // 初期値は false

  const toggleLiked = () => setLiked(!liked); // true/false を切り替え

  return (
    <button onClick={toggleLiked}>{liked ? "いいね済み" : "いいね前"}</button>
  );
};

export default LikeButton;
```

#### 解説

- liked は現在の状態を保持。
- setLiked は状態を切り替える関数。
- setLiked(!liked)を実行するたびに、liked が true と false を切り替えます。

## State の更新方法

State の値を更新するには`setState`を使用します。更新方法には以下の 2 種類があります。

1. 値を直接指定する方法

   ```js
   setState(新しい値);
   ```

   現在の State を無視して、新しい値で上書きします。

2. 関数を指定する方法
   ```js
   setState((prevState) => 更新後の値);
   ```
   現在の State を利用して、新しい値を計算します。複数回の更新でも意図した値を確実に反映させるため、この方法が推奨されます。

### 例 2：カウントの増加

```js
import { useState } from "react";

const Counter = () => {
  const [count, setCount] = useState(0); // 初期値 0

  const incrementDirect = () => {
    setCount(count + 1); // 現在の値に 1 を加える
    setCount(count + 1); // 再度 1 を加える（意図通りに動作しない場合あり）
  };

  const incrementWithFunction = () => {
    setCount((prev) => prev + 1); // 現在の値に 1 を加える
    setCount((prev) => prev + 1); // もう一度 1 を加える
  };

  return (
    <div>
      <h1>カウント: {count}</h1>
      <button onClick={incrementDirect}>直接更新</button>
      <button onClick={incrementWithFunction}>関数で更新</button>
    </div>
  );
};

export default Counter;
```

---

## State の管理

#### 複数の State を持つ場合

- State を分割して管理する。

  ```js
  const [firstName, setFirstName] = useState("Mai");
  const [lastName, setLastName] = useState("Kaneko");
  ```

- オブジェクトにまとめて管理する。

```js
const [name, setName] = useState({ firstName: "Mai", lastName: "Kaneko" });

const updateFirstName = () => {
  setName((prev) => ({ ...prev, firstName: "Taro" })); // スプレッド演算子で他の値を保持
};
```

---

### Class コンポーネントでの State の使用方法

関数コンポーネントが主流ですが、Class コンポーネントで State を利用する方法もあります。

```js
import React, { Component } from "react";

class App extends Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 }; // 初期値
  }

  increment = () => {
    this.setState({ count: this.state.count + 1 }); // State を更新
  };

  render() {
    return (
      <div>
        <h1>カウント: {this.state.count}</h1>
        <button onClick={this.increment}>増やす</button>
      </div>
    );
  }
}

export default App;
```

---

## まとめ

- **State** はコンポーネントの現在の状態を表す値を保持する。
- **useState** フックを使えば、簡単に State を管理・更新できる。
- State の更新には `setState` を使い、関数を渡す方法が安全で推奨される。
- State を使うことで、動的に変化する Web アプリケーションを構築できる。
