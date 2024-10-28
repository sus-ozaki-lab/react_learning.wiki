# JSXとは

「JavaScript XML」の略で、React要素を生成するJavaScriptの拡張構文です。HTMLタグが使用でき、JavaScriptに直接HTML/XLMと似た記述ができます。

また、複雑で分かりにくいReact要素をシンプルに見やすくしてくれるものです。

**JSXを使わないコード**
```jsx
const App = () => {
  return React.createElement(
  'div','{}',[
      React.createElement(
          'h2','{}',"Hello!"
      ),
      React.createElement(
          'h4','{}',
          "React sample page"
      ),
      React.createElement(
          'ul','{}',[
              React.createElement(
                  'li','{}',
                  "First"
              ),
              React.createElement(
                  'li','{}',
                  "Second"
              ),
          ]
      ),
  ])
}
```

**JSXを使ったコード**
```jsx
const App = () => {
    return (
      <div>
        <h2>Hello!</h2>
        <h4>React sample page</h4>
        <ul>
            <li>First</li>
            <li>Second</li>
        </ul>
      </div>
    )
}
```

同じ内容でもこんなにも見やすさが変わります。


# JSX構文

## 要素

JSXでは、例のように要素（タグ）を使ってコンポーネントを表現することができます。

例
```jsx
const heading = <h1>Hello</h1>;
```

### 入れ子の要素

JSX要素はHTMLのように入れ子することができます。
要素に直接テキストを書くことも可能です。

例
```jsx
const element = (
    <div>
      <h1>React<h1>
      <br />
      <h2>Start<h2>
    </div>
  );
```

### 空白と要素

JSXでは要素間のスペースは無視されます。

例
```jsx
const element = (
    <p>
      This is a
      <strong>pen</strong>
    </p>
);
```

これの描画結果は「This is apen」です。「This is a pen」としたい場合は以下のようにしてください。

例
```jsx
const element = (
    <p>
      This is a{" "}
      <strong>pen</strong>
    </p>
);
```

## 属性

### 標準HTML属性

JSXではHTML属性と同じように要素に属性を与えることができる。

例
```jsx
const element = <img src="image.jpg" alt="A beautiful scene" />;

```

class属性はJaveScriptの予約語のため代わりにclassNameを使用します。

例
```jsx
const element = <h1 className="greeting">Hello, world!</h1>;
```

### スタイル属性

HTMLではスタイル属性は一般的に文字列でしたが、JSXではスタイル属性はオブジェクトでなければなりません。

例
```jsx
<div style={{ backgroundColor: "yellow", color: "blue" }}>Hello!</div>;
```

## 予約語

既存のキーワードとして予約されている物で、変数や関数などでは使用できません。  
JSXは、Reactで使用されるJavaScriptの拡張構文なので、JavaScriptの予約語であるclassやforは使えません。  
JSXはclassName属性を使用し、label要素のfor属性についてはhtmlFor属性を使用しましょう。

## フラグメント

JSXでは親要素内にすべての子要素を入れる必要があります。

フラグメントを使うと一つの親要素なしに複数の要素を同時に返すことができます。また`<div>`などと違い不要なDOMは生成されないため、エラー回避のためだけに外側を囲いたい場合は有効な手段です。

例
```jsx
import { Fragment } from "react"

const App = (
    <Fragment>
      <h1>こんにちは</h1>
      <p> お元気ですか</p>
    </Fragment>
);    
```

また、簡潔にフラグメントを表現するためには`<>...</>`という短縮型がよく使われています。

例
```jsx
const App = (
    <>
      <h1>こんにちは</h1>
      <p> お元気ですか</p>
    </>
);
```

# JSXを使用するにあたっての注意点(ルール)

JSXにある決まりをいくつかピックアップしました。
ルールに従ってJSXを使っていきましょう。


## 最上位の要素は一つにする

まずは良い例とダメな例を記します。

**良い例**
```jsx
// No Error
function App() {
    return (
      <div>
        <h1>React</h1>
        <p>アウトプット</p>;
      </div>
     );
}
export default App;
```

**ダメな例**
```jsx
// Error
function App() {
    return <h1>React</h1><p>アウトプット</p>;
}
export default App;
```

例を見比べてみると、良い例では各要素が`<div>...</div>`で囲われているのに対し、ダメな例では要素が並列に配置されています。  
このように並列になっていると、「２つのエレメントを作ろうとしている」としてエラーになってしまいます。  
なので良い例のように`<div>...</div>`で囲い、**最上位の要素は一つ**にしましょう。  

もし`<div>`～`</div>`を使いたくないときはフラグメントの`<>...</>`で代用することもできます。


## 要素は閉じる

HTMLでは閉じる必要がない要素でも、JSXでは必ず閉じる必要があります。  
HTMLでは`<hr>`は閉じなくても良いですが、JSXでは`<hr />`としなければなりません。  

```jsx
function App() {
  return (
    <div>
      <h1>React</h1>
      <hr />
      <p>アウトプット</p>;
    </div>
  );
}
```


## class は className と書く

JSXでは`<div class="○○">`というのを`<div className="○○">`と書く必要があります。  
なぜかというと、JSXはJavaScriptの値であり、JavaScriptにはclassという予約語があるからです。  
そのため、`<div class="○○">`と書いてしまうと予約語のclassと混合してしまいわからなくなってしまいます。  

```jsx
function App() {
  return (
    <div className="hero">
      <h1>React</h1>
      <p>アウトプット</p>;
    </div>
  );
}
```

## style 属性の値は{{}}の中に書く

HTMLのように

```jsx
// Error
function App() {
  return (
    <div>
      <h1 style="color:red; font-size:48px;">React</h1>
      <p>アウトプット</p>;
    </div>
  );
}
```

と書くとエラーとなってしまう。  
よって、`style`属性の値は文字列ではなく、キャメルケースのプロパティを持つオブジェクトとして指定する必要があります。

```jsx
// No Error
function App() {
  return (
    <div>
      <h1 style={{ color: "red", fontSize: "48px" }}>React</h1>
      <p>アウトプット</p>;
    </div>
  );
}
```
