# state管理

## useState

一番基本的なState管理ができるhooksです。

例
```jsx
// const [state変数, stateの更新関数] = useState(初期値)
const [state, setState] = useState(initialState)
```

## useReducer

`useState`に比べてやや複雑になりますが、以下のような場合には`useReducer`のほうが適しています。

- 複数の値を操作する必要がある複雑なロジック
- 前のstateに基づいた次のstateを操作したいとき

例
```jsx
// reducer関数
// const reducer = (1つ前のState, action) => State
// actionは基本、type と payload を持っている
const reducer = (state, action) => {
  switch (action.type) {
    case "ACTION_NAME":
      return { ...state, newState }
    default:
      return state;
  }
}

// const [state変数, reducerの実行関数] = useReducer(reducer関数, 初期値)
const [state, dispatch] = useReducer(reducer, initialState)

```

### 複数の値を操作するuseReducer

例として名前と電話番号を入力するフォームを実装してみます。

例
```jsx
import { useReducer, Reducer } from "react";

// Stateの型
type State = {
  name: string;
  telNum: string;
};

// Actionの型
type Action = {
  type: "UPDATE_NAME" | "UPDATE_TEL";
  payload: string;
};

// reducer関数
const reducer: Reducer<State, Action> = (state, action) => {
  switch (action.type) {
    case "UPDATE_NAME":
      return { ...state, name: action.payload };
    case "UPDATE_TEL":
      return { ...state, telNum: action.payload };
    default:
      return state;
  }
};

// 初期値の設定
const initialState: State = {
  name: "",
  telNum: "",
};

const App = () => {
  const [state, dispatch] = useReducer(reducer, initialState);

  return (
    <>
      <div>
        <label>名前: </label>
        <input
          value={state.name}
          onChange={(e) => {
            dispatch({
              type: "UPDATE_NAME",
              payload: e.target.value,
            });
          }}
        />
      </div>
      <div>
        <label>電話番号: </label>
        <input
          value={state.telNum}
          onChange={(e) => {
            dispatch({
              type: "UPDATE_TEL",
              payload: e.target.value,
            });
          }}
        />
      </div>
      <div>
        <h3>入力内容</h3>
        <p>名前: {state.name}</p>
        <p>電話番号: {state.telNum}</p>
      </div>
    </>
  );
};

export default App;
```

<img width="723" alt="スクリーンショット 2024-12-10 151651" src="https://github.com/user-attachments/assets/42fd8f7e-7530-4a1d-8d6f-fc5de8f90a16">

この例のように複数のプロパティを扱う場合、`useState`だとstateを別々で扱う必要がありますが、  
`useReducer`を使うことで**1つのstate**にすることができます。  
また、**reducerがstateに依存した関数ではない非依存な純粋関数**なので、テストの記述がしやすく、可読性があがるなどのメリットがあります。

## State 管理とは

React アプリケーションが複雑になると、複数のコンポーネント間で共有するデータや状態を管理する必要が出てきます。このような場合、効率的に State を管理する仕組みが必要です。

State 管理には以下の目的があります。

1. **一貫性のある状態管理**  
   アプリ全体で状態の整合性を保つ。

2. **コンポーネント間のデータ共有**  
   複数のコンポーネント間で状態をスムーズにやり取りする。

3. **パフォーマンスの最適化**  
   再描画を必要最小限に抑え、アプリのパフォーマンスを向上させる。

---

## 状態管理の方法

### 1. **Props を使う方法**

State を親コンポーネントで管理し、子コンポーネントに Props として渡します。

#### 例：親子コンポーネント間のデータ共有

```js
import { useState } from "react";

const Child = ({ count, increment }) => {
  return (
    <div>
      <h1>カウント: {count}</h1>
      <button onClick={increment}>増やす</button>
    </div>
  );
};

const Parent = () => {
  const [count, setCount] = useState(0);

  const increment = () => setCount((prev) => prev + 1);

  return <Child count={count} increment={increment} />;
};

export default Parent;
```

#### 説明

- **State を親コンポーネントで管理**: `Parent` コンポーネントで State（count）を保持。
- **Props を使って子コンポーネントに値と関数を渡す**: `Child` コンポーネントは受け取った Props を利用して State を表示・更新。

##### Propsのバケツリレー

コンポーネントに適切に分割されたある程度の規模のReactアプリケーションの場合、ルートコンポーネントとから最下層のコンポーネントまで5層以上になることが多いです。
下層のコンポーネントで使いたいがために不要なPropsの受け渡しをしていくことを**バケツリレー**といます。  

**バケツリレーの弊害**

* コードが複雑化する。  
    （多階層にわたってバケツリレーをしてしまうと一つのコンポーネントが持つPropsが肥大し、「何をするためのコンポーネントか」がわかりずらくなってしまいます）
* 本来必要のないPropsを受け取ることで他の場所で再利用できないコンポーネントになってしまう。

* 再レンダリングが必要ないにも関わらずState更新時に再レンダリングされてしまう

グローバルなState管理の仕組みを用いることでコンポーネント間でPropsを受け渡すことなく値を共有することが可能となります。
#### 利点・欠点

- **Props を利用**することで、親から子へのデータ伝達が可能。
- ただし、コンポーネントが増えると Props の受け渡しが煩雑になる。

---

### 2. **Context を使う方法**

React の Context API を使用して、Props を使わずにデータを共有できます。

#### ContextでのグローバルStateの基本的な使い方

Contextは以下の手順で扱います。

1. React.createContextでContextの器を作成する  
    Contextを保持するためのプロバイダーコンポーネントを作成します。

2. 作成したContextのProviderでグローバルStateを扱いたいコンポーネントを囲む  
    Contextの値を参照できるようにするためには**Provider**でContextの値を参照したいコンポーネント群を囲む必要があります。  
    Providerコンポーネントは何でも囲めるようにPropsとしてChildrenを受け取るようにすることがポイントです。
3. Stateを参照したいコンポーネントでReact.useContextを使う。  
    Contextの値を使用するコンポーネント側でuseContextを使いその引数に対称のContextを指定するだけで参照することができます。

#### 例：Context API を用いた状態管理

```js
import { createContext, useContext, useState } from "react";

// Context を作成
const CounterContext = createContext();

const CounterProvider = ({ children }) => {
  const [count, setCount] = useState(0);
  return (
    <CounterContext.Provider value={{ count, setCount }}>
      {children}
    </CounterContext.Provider>
  );
};

const CounterDisplay = () => {
  const { count } = useContext(CounterContext);
  return <h1>カウント: {count}</h1>;
};

const CounterButton = () => {
  const { setCount } = useContext(CounterContext);
  return <button onClick={() => setCount((prev) => prev + 1)}>増やす</button>;
};

const App = () => (
  <CounterProvider>
    <CounterDisplay />
    <CounterButton />
  </CounterProvider>
);

export default App;
```

#### 説明

- **グローバル Context を作成**: `CounterContext` を定義。
- **Provider を使って値を供給**: `CounterProvider` コンポーネント内で State（count）を管理し、全ての子コンポーネントに値を渡す。
- **子コンポーネントで useContext を使用**: `CounterDisplay` や `CounterButton` が Context を利用して State を取得・更新。

#### **Context API の利点**

Props ドリリングを回避し、任意のコンポーネントで直接 State を使用可能。

#### **欠点**

コンテキストの更新により、不要な再描画が発生する場合がある。

---

#### 再レンダリングに注意
再レンダリングのタイミングとして**Contextオブジェクトが何か更新されたときはuseContextを参照しているコンポーネントはすべて再レンダリング**されます。そのため、一つのContextに属性の異なるいろんなStateを詰め込むのは避ける必要があります。

Providerはネストすることができます。なので以下のように複数のProviderでコンポーネントを囲むことが可能です。

```bash
return (
    <AdminFlagProvider>
        <OtherProvider>
            <App />
        </OtherProvider>
    </AdminFlagProvider>
)
```
このように再レンダリングの影響が大きい場合はContextに持たせる値を考慮することで再レンダリングを最適化することが重要です。


### 3. **外部ライブラリを使う方法**

大規模アプリケーションでは、Redux、Recoil、MobX などの外部ライブラリを使用して State を効率的に管理します。
## Redux
ReduxはFluxアーキテクチャに則り設計されており、単一方向にしかデータが流れないのが特徴です。

* **Store**  
    ReduxではすべてのStateはStoreと呼ばれるオブジェクト内に保持されます。Stateを更新するときも参照するときもStoreに対して行います。

* **Action Dispatch**  
    ReduxではAction(「こういうことが起きた」と定義するもの)をDispatch(送信)します。そうすることでState更新の契機を作ることができます。

* **Reducer**
    送信されたActionを受け取るのがReducerといいます。これは「現在のState」と「受け取ったAction」に応じて新たなStateを返却する関数です。ReducerがあらたなStateを返却することでStoreのStateが更新されます。


## Recoil

Recoilは状況管理ライブラリの一つです。導入と実装のハードルが低く、文法もuseStateに似たようなuse~~といった形でなじみやすいです。またRecoilの場合はデータストアをいくつも作成することが可能です。以下の二つやRecoilが提供するHooksを使用することでグローバルなStateをuseState感覚で扱うことができます。

* **Atom**  
    Atomはデータストアのことでアプリケーションでの一意の値をキーに設定することでデータの読み書きを行うことができます。初期値を設定することも可能です。

* **Selector**  
    SelectorはAtomからデータを取得して変換するものです。直接Atomから値を参照することもできますが、Selectorをしようすることで取得した値を変換する際などロジックを隠すことができます。
## Apollo Client
Apollo ClientはGraphQLAPIをクライアント側で効率よく操作するためのライブラリです。バックエンドとのやりとりにGraphQLを使用している場合選択肢に入ります。
もともとのデータの取得結果をキャッシュする機構が備わっており、「キャッシュが存在する場合はAPIを実行せずキャッシュの値を返却する」ということが可能でした。

* **Reactive variables**  
    Reactive variablesはAPIの取得結果のキャッシュとは別で任意に作成できるデータストアです。値が更新された際はその値を参照しているコンポーネントやクエリも合わせて更新されます。





## 状態管理の選択基準

- **小規模アプリケーション**  
  Props や Context API で十分。

- **中規模アプリケーション**  
  Context API を使用するか、状態の管理範囲を慎重に設計。

- **大規模アプリケーション**  
  Redux などの外部ライブラリを導入することで効率化。

---

## まとめ

- React では、Props、Context API、外部ライブラリを組み合わせて状態を管理する。
- アプリケーションの規模や要件に応じて、最適な方法を選択する。
- 状態管理を適切に行うことで、アプリケーションの可読性、保守性、パフォーマンスが向上する。