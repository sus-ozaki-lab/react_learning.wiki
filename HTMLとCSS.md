# HTML

## HTMLでReactを動かす

`<script>`タグのsrc型外部ライブラリを読み込み、**CDN**を介することでHTMLファイルでReactが使えるようになります。
  
**CDN**とは *Content Delivery Network* の略で、WebサイトやWebアプリケーションのコンテンツをユーザーに配信するためのネットワークです。  
CDNを使うと、Node.jsなどをPCにインストールせずにReact.jsを使ったWebサイトやWebアプリケーションを開発することができ、手っ取り早く1番スムーズにReact.jsを動かすことができます。  
ただ、本番環境ではReact.jsのCDNを使うのは、動作パフォーマンスの面からオススメされていません。  

使い方は、空のHTMLファイルをデスクトップ上に作成し、HTMLファイルの`</body>`の直前に３つの`<script>`タグを貼り付けます。

例
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>React</title>
    <script crossorigin src="https://unpkg.com/react@17/umd/react.development.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@17/umd/react-dom.development.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
</head>
<body>
    ...中身...
</body>
</html>
```

これらは、unpkg.comというサイトにアップロードされているReactのスクリプトファイルをしています。  
このunpkg.comは「CDN」のサイトの1つで、ReactをHTMLで利用するうえでこの3つのスクリプトファイルが最も基本になります。  
これらはそれぞれ以下のような役割を果たします。

|コード|説明|
|---|---|
|react.js(react.development.js)|これがReactの本体となります。|
|react-dom.js(react-dom.development.js)|これはReactの仮想DOMのスクリプトファイルです。|
|babel(babel.min.js)|これはJSXの機能を利用するためのものです。|

中身の例
```html
<body>
    <div id="root"></div>
	<script type="text/babel">
		const App = () => (
			<div>Hello World</div>
		);
		ReactDOM.render(<App />, document.getElementById("root"));
	</script>
</body>
```

このscriptタグを見てみると、``type="text/babel"``となっています。  
このタグに書かれている内容は、Babelというコンパイラによってコンパイルされるようになります。  
JSXを使うには、このようにtype指定がされていないと文法エラーと判断されてしまうので注意が必要です。 


また、上記の例のような開発環境用(developmentモード)のCDNを利用する方法は学習やシンプルなモデルを作成するのには問題ありませんが、Webサイトが重くなってしまうため、本番環境での利用には適していません。  
圧縮・最適化された本番環境用のCDNは次の通りです。

例
```html
<script crossorigin src="https://unpkg.com/react@17/umd/react.production.min.js"></script>
<script crossorigin src="https://unpkg.com/react-dom@17/umd/react-dom.production.min.js"></script>
```
`17`の数字を置き換えると、Reactの特定バージョンを利用できます。


# CSS

ReactでCSSを扱う方法は複数あります。  

- CSS Modules  
- Inline Styles  
- Styled Components  
- CSS in JS  
- グローバルスタイル

ここではこの5つの方法についてまとめます。  

## CSS Modules

CSS Modules は従来のweb開発同様.cssや.scssファイルを定義していく方法です。React開発の場合はコンポーネントごとにCSSファイルを用意することが多いです。  
CSS Modulesの利点は従来のweb開発と比較的近い感覚でCSSを適用できるところです。  
また、CSSクラス名のスコープはコンポーネントごとに閉じられるため他のコンポーネントで同じ名前のクラス名を定義しても競合しません。 

### CSS Modulesの使用

まず、CSS Modulesを使用する際は以下のコマンドのいずれかを実行してください。

```jsx
npm install node-sass
```  
```jsx
yarn add node-sass
```  

次にコンポーネントと対になる形でCSSファイルを作成します。  
この時.cssでも.scssでも問題ありませんがこの時「ファイル名.module.css」という名称にする必要があるので注意してください。

例 
styles.module.css
```jsx
/* styles.module.css */
.myComponent {
  color: red;
  font-size: 18px;
}
```

```jsx
import React from "react";
import styles from "./styles.module.css";

const MyComponent: React.FC = () => {
  return <div className={styles.myComponent}>Hello, world!</div>;
};
```

## Inline Styles 

JavaScriptのオブジェクトの形でCSSのプロパティと値を指定しタグのStyleに設定することでスタイルを適用するものです。  

 注意点
* プロパティ名はキャメルケースにする。  
例```test-align → textAlign```
* 値は文字列か数値  
例```color: blue , margin: 0 ```
* 煩雑になりやすいため気を付ける


例  
直接記述する方法
 ```jsx
return (
    <div>
    <p style = {{color:bulue, textAlign: center}}>
    Hello World!!</p>
    </div>
)
 ```

事前に定義する方法
```jsx
const containerStyle = {
    width: "100%",
    padding: "16px",
};

const textStyle = {
    color: "bulue",
    textAlign: "center",
};

return (
    <div style = {conteinerStyle}>
        <p style = {textStyle}>Hello World</p>
    <div>
)
```

## Styled Components

**styled components**とはスタイルを当てたコンポーネントを定義するもので、これもCSS-in-JSと呼ばれるコンポーネントファイルに記述していくライブラリです。  
これまでとは異なりclassNameにクラスを指定するのではなく、スタイルを適用したコンポーネントを定義する方法になります。

### styled componentsの使用

まずStyled JSXを使用する際は以下のコマンドのいずれかを実行してください。

```jsx
npm install styled-components
```  
```jsx
yarn add styled-components
```  

コンポーネント内にCSSの記述をします。ただ、classNameにクラスを指定するのではなくスタイルを適用したコンポーネントを提議する方法になります。
styled.のあとにHTMLタグを指定することでタグを拡張した後でスタイルを適用できます。

例
```jsx
import styled from "styled-components";

const Scontainer = style.div
    border: solid 1px #aaa;
    corder-radius: 20px;
    padding: 8px;
    margin: 8px;
    display: flex;
    justify-content: space-around;
    align-items: center;
;

const Stitle = style.p
    margin: 0;
    color: #aaa;
;
}

export const StyledComponents = () => {
    return(
        <Scontainer>
            <Stitle>stytle componentsです</Stitle>
        </Scontainer>
    );
};
```

## CSS in JS

コンポーネントごとに JavaScript 内にスタイルを記述して適用する方法です。  
スタイルはコンポーネントレベルでスコープされます。styled-components や emotion など、さまざまなライブラリで CSS-in-JS を実現できます。

例
```jsx
import React from "react";
import { css } from "emotion";

const myComponentStyle = css`
  color: red;
  font-size:18px;
`;

const MyComponent: React.FC = () => {
   return <div className={myComponentStyle}>Hello, world!</div>;
};
```

## どの方法でスタイリングするか

- **グローバルスタイル**でサイト全体に適用したい設定（CSS 変数、リセットなど）を管理
- **CSS Modules** でコンポーネントごとのスタイルを管理
- 必要に応じて **styled-jsx** や**インラインスタイル**で補助的に使用

以下では実際にどのように使っていくかの例を挙げます。

## CSS Modules

CSS Modules では外部ファイル CSS ファイルを`~.module.css`というファイル名で用意し、スタイルの設定を記述します。コンポーネントではこのファイルをインポートし、スタイルを適用します。  
たとえば、`hero.module.css`として次のようなクラス名をセレクタとした CSS を用意します。

```css
/* hero.module.css */
.text {
  padding-top: calc(var(--displa) * 0.5);
  padding-bottom: calc(var(--display) * 0.7);
}

.title {
  font-size: var(--display);
  font-weight: 900;
  letter-spacing: 0.15em;
}

.subtitle {
  font-size: var(--samll-heading2);
}
```

そして、このファイルを`styles`としてコンポーネントにインポートします。(`styles`でなくても問題ありません)。

```js
import styles from "cssファイルのパス";
```

すると、`styles`は次のようなオブジェクトになります。

```css
{
  text:'hero_text__07Jr6',
  title:'hero_title__Xtz8n',
  subtitle:'hero_subtitle__6gcIF'
}
```

各プロパティーの**キー**はセレクタとして指定したクラス名です。**値**は、そのクラス名をもとにファイル名とハッシュを追加して生成された**ローカルなクラス名**です。

このローカルなクラス名を使うことで、他のコンポーネントで使われているクラス名を考慮する必要がなくなるとともに、クラス名によるローカルスコープが実現されます。ローカルなクラス名は元のクラス名をキーとしてアクセスできますので、次のように適用したい CSS のクラス名を指定します。

```js
//hero.js
import styles from "../../Chapter3/styles/hero.module.css";

export default function Hero({ title, subtitle, imageOn = false }) {
  return (
    <div>
      <div className={styles.text}>
        <h1 className={styles.title}>{title}</h1>
        <p className={styles.subtitle}>{subtitle}</p>
      </div>
      {imageOn && <figure> [画像] </figure>}
    </div>
  );
}
```

ここでは、`<div>`に`.text`、`<h1>`に`.title`、`<p>`に`.subtitle`の CSS を適用するように指定しています。

## グローバルスタイルを設定する

グローバルスタイルにはサイト全体に適用したい基本的な CSS の設定を記述していきます。  
スコープをかける必要はないため、CSS Modules ではなく通常の CSS ファイルを用意していきます。

```
.
└── src/
    ├── App.js
    ├── index.js
    └── index.css  ← ここに書き込む
```

### CSS 変数(デザイントークン)の設定を追加

デザインデータに用意されたカラー(色)、タイポグラフィ(フォントサイズ)、スペース(余白・間隔)の値を CSS 変数(カスタムプロパティ)として追加します。  
記述した変数はすべてのコンポーネントの CSS から参照できるようになります。

```css
:root {
  /* カラー(色) */
  --white: #ffffff;
  --gray-10: #eeeeee;
  --gray-25: #aaaaaa;
  --gray-50: #707070;
  --gray-75: #444444;
  --black: #222222;
  --accent: #0b87e0;

  /* タイポグラフィ(フォントサイズ) */
  --body: clamp(1rem, 0.95rem + 0.2vm, 1.125rem); /* 16-18px */
  --display: clamp(4.5rem, 1.83rem + 11.34vw, 10rem); /* 72-160 */
  --heading1: clamp(2rem, 1.3rem + 3vw, 4rem); /* 32-64px */
  --heading2: calc(var(--body) * 1.5); /* 24-27px */
  --heading3: calc(var(--body) * 1.2); /* 19.2-21.6px */
  --small-heading2: clamp(0.875rem, 4vw - 1rem, 1.6875rem); /* 14-27px */
  --samll-heading3: calc(var(--small-heading2) * 0.86); /* 12-23px */

  /* スペース(余白・間隔) */
  --space-xs: clamp(1.25rem, 1rem + 0.98vw, 1.875rem); /* 20-30px */
  --space-sm: calc(var(--space-xs) * 1.5); /* 30-45px */
  --space-md: calc(var(--space-xs) * 2); /* 40-60px */
  --space-lg: calc(var(--space-xs) * 3); /* 60-90px */
  --space-xl: calc(var(--space-xs) * 4); /* 80-120px */
  --space-jump: clamp(1.25rem, 0.35rem + 3.8vw, 3.75rem); /* 20-60px */
}
```

### 基本設定を追加

基本的なスタイルの設定を追加します。`<body>`には基本的なテキストの色、フォントファミリーフォントサイズを、`<h1>`、`<h2>`、`<h3>`には見出しのフォントサイズを指定します。い色とフォントサイズは最初に指定した CSS 変数でしています。

```css
/* 基本設定 */
body {
  color: var(--black);
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial,
    Helvetica, sans-serif;
  font-size: var(--body);
}

h1 {
  font-size: var(--heading1);
}

h2 {
  font-size: var(--heading2);
}

h3 {
  font-size: var(--heading3);
}
```

### リセットの設定を追加

コンポーネントごとのスタイルを効率よく指定していくため、ブラウザが標準で適用するマージンなどのスタイルをリセットする設定を追加します。

```css
/* リセット */
/* 主要要素のマージン、パディング、リストマークを削除 */
body,
h1,
h2,
h3,
p,
figure,
ul {
  margin: 0;
  padding: 0;
  list-style: none;
}

/* 横幅にパディングを含めて処理するように指定 */
*,
*::before,
*::after {
  box-sizing: border-box;
}

/* リンクの色を親要素にそろえ下線を削除 */
a {
  color: inherit;
  text-decoration: none;
}
```
