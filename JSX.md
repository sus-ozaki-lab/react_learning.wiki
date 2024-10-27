# JSXとは

「JavaScript XML」の略で、React要素を生成するJavaScriptの拡張構文です。HTMLタグが使用でき、JavaScriptに直接HTML/XLMと似た記述ができます。

ただし、classなどJavaScriptでは予約語にあたるものなどの一部使用できないものがあります。

# JSXのルール

JSXにはいくつかのルールがあります。ルールに従ってJSXを使っていきましょう。

## 最上位の要素は一つにする

「最上位の要素って？」とわからない人のために、まずは良い例とダメな例を記します。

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

　また、JSXでは複数の要素を並列で配置できないため、**最上位に1つの要素を配置しなければいけない**というルールがある。




# 要素




# 予約語
# 