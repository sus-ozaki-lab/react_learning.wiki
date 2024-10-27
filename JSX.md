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

# JSXのルール

JSXにはいくつかのルールがあります。ルールに従ってJSXを使っていきましょう。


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

例を見比べてみると、良い例では各要素が`<div>`~`</div>`で囲われているのに対し、ダメな例では要素が並列に配置されています。  
このように並列になっていると、「２つのエレメントを作ろうとしている」としてエラーになってしまいます。  
なので良い例のように`<div>`～`</div>`で囲い、**最上位の要素は一つ**にしましょう。  

もし`<div>`～`</div>`を使いたくないときは`<>`～`</>`で代用することもできます。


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

つづき


# 要素




# 予約語
# 