# Vue.js 3 + TypeScript チュートリアル

このチュートリアルでは、Vue.js 3 (Composition API) と TypeScript を使用したWebアプリケーション開発の基礎を学びます。Vite をビルドツールとして使用し、モダンな開発環境を構築します。

## 対象読者
- JavaScriptの知識はあるが、TypeScriptは初めての方
- Node.jsがすでにインストールされている方
- Mac環境での開発を想定しています

## 技術スタック
- Vue.js 3 (Composition API)
- TypeScript
- Vite
- `<script setup>` 構文

---

## Step 1: 環境構築とプロジェクト作成

### 目的
Vite を使用して、Vue.js 3 と TypeScript のプロジェクトをセットアップし、基本的な開発環境を構築します。

### 概要
Vite は、高速な開発サーバーと最適化されたビルドプロセスを提供するモダンなフロントエンドビルドツールです。このステップでは、Vite の `create-vue` コマンドを使って、Vue.js と TypeScript が設定されたプロジェクトを簡単に作成します。

### 手順

1. **プロジェクトの作成**
   ターミナルを開き、以下のコマンドを実行して新しいVueプロジェクトを作成します。プロジェクト名 (`my-vue-app` の部分) は任意です。

   ```bash
   npm create vue@latest
   ```

   コマンドを実行すると、いくつかの設定オプションが尋ねられます。以下のように選択してください。

   - `Project name:`: `my-vue-app` (または任意のプロジェクト名)
   - `Add TypeScript?`: `Yes`
   - `Add JSX Support?`: `No`
   - `Add Vue Router for Single Page Application development?`: `No` (このチュートリアルでは後で追加します)
   - `Add Pinia for State Management?`: `No` (このチュートリアルでは後で追加します)
   - `Add Vitest for Unit Testing?`: `No`
   - `Add an End-to-End Testing Solution?`: `No`
   - `Add ESLint for code quality?`: `Yes`
   - `Add Prettier for code formatting?`: `Yes`

2. **プロジェクトディレクトリへの移動と依存関係のインストール**
   作成されたプロジェクトディレクトリに移動し、必要な依存関係をインストールします。

   ```bash
   cd my-vue-app
   npm install
   ```

3. **開発サーバーの起動**
   以下のコマンドで開発サーバーを起動し、ブラウザでアプリケーションを確認します。

   ```bash
   npm run dev
   ```

   通常、`http://localhost:5173` (ポート番号は異なる場合があります) でアプリケーションにアクセスできます。

### コード例

特になし。上記のコマンドを実行するだけでプロジェクトが作成されます。

### 参考リンク
- Vite 公式ドキュメント: [https://vite.dev/](https://vite.dev/)
- Vue.js クイックスタート: [https://vuejs.org/guide/quick-start](https://vuejs.org/guide/quick-start)




---

## Step 2: TypeScript基礎とVue.jsでの使用方法

### 目的
TypeScript の基本的な概念を理解し、Vue.js コンポーネント内で型安全性を確保する方法を学びます。

### 概要
TypeScript は JavaScript に静的型付けを導入することで、開発時のエラーを減らし、コードの可読性と保守性を向上させます。このステップでは、基本的な型、インターフェース、そして Vue.js の `props` やイベントにおける型定義について学びます。

### 手順

1. **基本的な型定義**
   TypeScript では、変数宣言時に型を付与することができます。これにより、意図しない型の値が代入されることを防ぎます。

   ```typescript
   // src/types/basic.ts (新規作成)
   export type UserId = string;
   export type UserName = string;
   export type UserAge = number;

   export interface User {
     id: UserId;
     name: UserName;
     age: UserAge;
     isActive: boolean;
   }

   let greeting: string = "Hello, TypeScript!";
   let count: number = 123;
   let isDone: boolean = false;
   let user: User = {
     id: "u001",
     name: "Alice",
     age: 30,
     isActive: true,
   };
   ```

2. **Vue コンポーネントの `props` の型定義**
   Vue コンポーネントの `props` に型を定義することで、親コンポーネントから渡されるデータの型を強制し、開発時のエラーを防ぎます。

   ```vue
   <!-- src/components/UserProfile.vue (新規作成) -->
   <script setup lang="ts">
   import type { User } from '../types/basic';

   interface Props {
     user: User;
   }

   const props = defineProps<Props>();
   </script>

   <template>
     <div>
       <h2>{{ props.user.name }}</h2>
       <p>ID: {{ props.user.id }}</p>
       <p>Age: {{ props.user.age }}</p>
       <p>Status: {{ props.user.isActive ? 'Active' : 'Inactive' }}</p>
     </div>
   </template>
   ```

3. **イベントの型定義**
   コンポーネントからイベントを発火する際にも、`defineEmits` を使用してイベント名とペイロードの型を定義できます。

   ```vue
   <!-- src/components/ButtonWithEvent.vue (新規作成) -->
   <script setup lang="ts">
   interface Emits {
     (e: 'click', id: string): void;
     (e: 'change', value: number): void;
   }

   const emit = defineEmits<Emits>();

   const handleClick = () => {
     emit('click', 'btn-001');
   };

   const handleChange = () => {
     emit('change', Math.random());
   };
   </script>

   <template>
     <button @click="handleClick">Click Me</button>
     <button @click="handleChange">Change Value</button>
   </template>
   ```

### コード例

上記の `src/types/basic.ts`、`src/components/UserProfile.vue`、`src/components/ButtonWithEvent.vue` を作成し、`src/App.vue` で `UserProfile` を使用してみてください。

```vue
<!-- src/App.vue (修正) -->
<script setup lang="ts">
import UserProfile from './components/UserProfile.vue';
import ButtonWithEvent from './components/ButtonWithEvent.vue';
import type { User } from './types/basic';

const myUser: User = {
  id: "u002",
  name: "Bob",
  age: 25,
  isActive: false,
};

const handleButtonClick = (id: string) => {
  console.log(`Button clicked with ID: ${id}`);
};

const handleValueChange = (value: number) => {
  console.log(`Value changed to: ${value}`);
};
</script>

<template>
  <h1>My Application</h1>
  <UserProfile :user="myUser" />
  <ButtonWithEvent @click="handleButtonClick" @change="handleValueChange" />
</template>
```

### 参考リンク
- TypeScript 公式ドキュメント: [https://www.typescriptlang.org/docs/](https://www.typescriptlang.org/docs/)
- TypeScript ハンドブック: [https://www.typescriptlang.org/docs/handbook/intro.html](https://www.typescriptlang.org/docs/handbook/intro.html)
- Vue.js TypeScript サポート: [https://vuejs.org/guide/typescript/overview](https://vuejs.org/guide/typescript/overview)




---

## Step 3: Composition APIの基礎

### 目的
Vue.js の Composition API の主要な機能と、`<script setup>` 構文での利用方法を習得します。

### 概要
Composition API は、Vue 3 で導入されたロジックを整理・再利用するための強力な機能セットです。`setup` 関数（または `<script setup>` 構文）内で `ref`, `reactive`, `computed`, `watch` などの関数を使い、リアクティブな状態管理や副作用の処理を行います。`<script setup>` は、ボイラープレートコードを削減し、より簡潔な記述を可能にします。

### 手順

1. **`ref` と `reactive` によるリアクティブな状態管理**
   - `ref`: プリミティブ型（文字列、数値、真偽値など）やオブジェクトをリアクティブにするために使用します。`.value` プロパティで値にアクセスします。
   - `reactive`: オブジェクトをリアクティブにするために使用します。`.value` は不要で、直接プロパティにアクセスします。

   ```vue
   <!-- src/components/CompositionApiBasics.vue (新規作成) -->
   <script setup lang="ts">
   import { ref, reactive } from 'vue';

   // ref を使ったリアクティブな数値
   const count = ref(0);

   // reactive を使ったリアクティブなオブジェクト
   const state = reactive({
     message: 'Hello Vue 3',
     items: ['apple', 'banana', 'orange']
   });

   const increment = () => {
     count.value++;
   };

   const addItem = () => {
     state.items.push('grape');
   };
   </script>

   <template>
     <div>
       <h3>ref の例</h3>
       <p>Count: {{ count }}</p>
       <button @click="increment">Increment</button>

       <h3>reactive の例</h3>
       <p>Message: {{ state.message }}</p>
       <ul>
         <li v-for="item in state.items" :key="item">{{ item }}</li>
       </ul>
       <button @click="addItem">Add Item</button>
     </div>
   </template>
   ```

2. **`computed` による算出プロパティ**
   依存するリアクティブな値が変更されたときに自動的に再計算されるプロパティを作成します。キャッシュされるため、パフォーマンスが良いです。

   ```vue
   <!-- src/components/CompositionApiBasics.vue (続き) -->
   <script setup lang="ts">
   import { ref, reactive, computed } from 'vue';

   const firstName = ref('John');
   const lastName = ref('Doe');

   // 算出プロパティ
   const fullName = computed(() => {
     return `${firstName.value} ${lastName.value}`;
   });

   const messageLength = computed(() => state.message.length);
   </script>

   <template>
     <!-- ... 既存のコード ... -->

     <h3>computed の例</h3>
     <p>Full Name: {{ fullName }}</p>
     <p>Message Length: {{ messageLength }}</p>
   </template>
   ```

3. **`watch` によるリアクティブな値の監視**
   リアクティブな値の変化を監視し、値が変更されたときに特定の処理を実行します。`watchEffect` も同様の目的で使用されますが、依存関係を自動的に追跡します。

   ```vue
   <!-- src/components/CompositionApiBasics.vue (続き) -->
   <script setup lang="ts">
   import { ref, reactive, computed, watch, watchEffect } from 'vue';

   const question = ref('');
   const answer = ref('Thinking...');

   // question の変更を監視
   watch(question, async (newQuestion, oldQuestion) => {
     if (newQuestion.includes('?')) {
       answer.value = 'Searching for an answer...';
       // 実際のAPIコールなどをシミュレート
       await new Promise(resolve => setTimeout(resolve, 1000));
       answer.value = 'I have the answer!';
     } else {
       answer.value = 'Please ask a question.';
     }
   });

   // watchEffect の例
   watchEffect(() => {
     console.log(`Count is: ${count.value}`);
     console.log(`Message is: ${state.message}`);
   });
   </script>

   <template>
     <!-- ... 既存のコード ... -->

     <h3>watch の例</h3>
     <input v-model="question" placeholder="Ask a question" />
     <p>{{ answer }}</p>
   </template>
   ```

### コード例

上記の `src/components/CompositionApiBasics.vue` を作成し、`src/App.vue` で使用してみてください。

```vue
<!-- src/App.vue (修正) -->
<script setup lang="ts">
import UserProfile from './components/UserProfile.vue';
import ButtonWithEvent from './components/ButtonWithEvent.vue';
import CompositionApiBasics from './components/CompositionApiBasics.vue'; // 追加
import type { User } from './types/basic';

const myUser: User = {
  id: "u002",
  name: "Bob",
  age: 25,
  isActive: false,
};

const handleButtonClick = (id: string) => {
  console.log(`Button clicked with ID: ${id}`);
};

const handleValueChange = (value: number) => {
  console.log(`Value changed to: ${value}`);
};
</script>

<template>
  <h1>My Application</h1>
  <UserProfile :user="myUser" />
  <ButtonWithEvent @click="handleButtonClick" @change="handleValueChange" />
  <CompositionApiBasics /> <!-- 追加 -->
</template>
```

### 参考リンク
- Vue.js Composition API FAQ: [https://vuejs.org/guide/extras/composition-api-faq.html](https://vuejs.org/guide/extras/composition-api-faq.html)
- Vue.js `ref()`: [https://vuejs.org/api/reactivity-core.html#ref](https://vuejs.org/api/reactivity-core.html#ref)
- Vue.js `reactive()`: [https://vuejs.org/api/reactivity-core.html#reactive](https://vuejs.org/api/reactivity-core.html#reactive)
- Vue.js `computed()`: [https://vuejs.org/api/reactivity-core.html#computed](https://vuejs.org/api/reactivity-core.html#computed)
- Vue.js `watch()`: [https://vuejs.org/api/reactivity-core.html#watch](https://vuejs.org/api/reactivity-core.html#watch)
- Vue.js `watchEffect()`: [https://vuejs.org/api/reactivity-core.html#watcheffect](https://vuejs.org/api/reactivity-core.html#watcheffect)




---

## Step 4: コンポーネント設計とプロパティ

### 目的
再利用可能な Vue コンポーネントを設計し、`props` を使って親コンポーネントから子コンポーネントへデータを安全に渡す方法を学びます。

### 概要
Vue.js のコンポーネントは、UI を独立した再利用可能な部品に分割するための強力な機能です。`props` は、親コンポーネントから子コンポーネントへデータを渡すためのカスタム属性です。TypeScript と組み合わせることで、`props` の型安全性を確保し、開発時のエラーを減らすことができます。

### 手順

1. **基本的なコンポーネントの作成**
   まず、シンプルなコンポーネントを作成します。このコンポーネントは、`title` という `prop` を受け取って表示します。

   ```vue
   <!-- src/components/GreetingCard.vue (新規作成) -->
   <script setup lang="ts">
   interface Props {
     title: string;
     message?: string; // オプショナルなプロパティ
   }

   const props = defineProps<Props>();
   </script>

   <template>
     <div class="card">
       <h3>{{ props.title }}</h3>
       <p v-if="props.message">{{ props.message }}</p>
     </div>
   </template>

   <style scoped>
   .card {
     border: 1px solid #ccc;
     padding: 15px;
     margin: 10px 0;
     border-radius: 8px;
   }
   </style>
   ```

2. **`props` の型定義とデフォルト値**
   `defineProps` を使用して `props` の型を定義します。TypeScript のインターフェースや型エイリアスを活用できます。また、`withDefaults` を使用してデフォルト値を設定することも可能です。

   ```vue
   <!-- src/components/ProductDisplay.vue (新規作成) -->
   <script setup lang="ts">
   interface Product {
     id: number;
     name: string;
     price: number;
     inStock: boolean;
   }

   interface Props {
     product: Product;
     currencySymbol?: string;
   }

   const props = withDefaults(defineProps<Props>(), {
     currencySymbol: ">>> ", // デフォルト値の設定
   });
   </script>

   <template>
     <div class="product-card">
       <h4>{{ props.product.name }}</h4>
       <p>{{ props.currencySymbol }}{{ props.product.price }}</p>
       <p v-if="props.product.inStock">在庫あり</p>
       <p v-else>在庫なし</p>
     </div>
   </template>

   <style scoped>
   .product-card {
     border: 1px solid #eee;
     padding: 10px;
     margin: 5px 0;
     border-radius: 5px;
     background-color: #f9f9f9;
   }
   </style>
   ```

3. **イベントの発火 (`defineEmits`)**
   子コンポーネントから親コンポーネントへデータを渡すには、カスタムイベントを発火します。`defineEmits` を使用してイベントの型を定義します。

   ```vue
   <!-- src/components/CounterButton.vue (新規作成) -->
   <script setup lang="ts">
   interface Emits {
     (e: 'update:count', count: number): void;
   }

   const emit = defineEmits<Emits>();

   let currentCount = 0;

   const increment = () => {
     currentCount++;
     emit('update:count', currentCount);
   };
   </script>

   <template>
     <button @click="increment">Count: {{ currentCount }}</button>
   </template>
   ```

4. **スロット (`<slot>`)**
   スロットを使用すると、親コンポーネントから子コンポーネントにコンテンツを挿入できます。これにより、コンポーネントの柔軟性が向上します。

   ```vue
   <!-- src/components/CardWrapper.vue (新規作成) -->
   <template>
     <div class="wrapper-card">
       <header>
         <slot name="header"></slot>
       </header>
       <main>
         <slot></slot> <!-- デフォルトスロット -->
       </main>
       <footer>
         <slot name="footer"></slot>
       </footer>
     </div>
   </template>

   <style scoped>
   .wrapper-card {
     border: 2px dashed #a0a0a0;
     padding: 20px;
     margin: 15px 0;
     border-radius: 10px;
   }
   </style>
   ```

### コード例

上記のコンポーネントを作成し、`src/App.vue` で使用してみてください。

```vue
<!-- src/App.vue (修正) -->
<script setup lang="ts">
import UserProfile from './components/UserProfile.vue';
import ButtonWithEvent from './components/ButtonWithEvent.vue';
import CompositionApiBasics from './components/CompositionApiBasics.vue';
import GreetingCard from './components/GreetingCard.vue'; // 追加
import ProductDisplay from './components/ProductDisplay.vue'; // 追加
import CounterButton from './components/CounterButton.vue'; // 追加
import CardWrapper from './components/CardWrapper.vue'; // 追加
import type { User } from './types/basic';

const myUser: User = {
  id: "u002",
  name: "Bob",
  age: 25,
  isActive: false,
};

const handleButtonClick = (id: string) => {
  console.log(`Button clicked with ID: ${id}`);
};

const handleValueChange = (value: number) => {
  console.log(`Value changed to: ${value}`);
};

const handleCountUpdate = (newCount: number) => {
  console.log(`Counter updated to: ${newCount}`);
};

const sampleProduct = {
  id: 1,
  name: "Vue.js T-Shirt",
  price: 25.99,
  inStock: true,
};
</script>

<template>
  <h1>My Application</h1>
  <UserProfile :user="myUser" />
  <ButtonWithEvent @click="handleButtonClick" @change="handleValueChange" />
  <CompositionApiBasics />

  <h2>Step 4: コンポーネント設計とプロパティの例</h2>
  <GreetingCard title="Welcome!" message="This is a greeting from a component." />
  <GreetingCard title="Just a Title" />

  <ProductDisplay :product="sampleProduct" currencySymbol="$" />
  <ProductDisplay :product="{ id: 2, name: 'Vue Mug', price: 12.50, inStock: false }" />

  <CounterButton @update:count="handleCountUpdate" />

  <CardWrapper>
    <template #header>
      <h3>Card Header</h3>
    </template>
    <p>This is the default content inside the card.</p>
    <template #footer>
      <small>Card Footer</small>
    </template>
  </CardWrapper>
</template>
```

### 参考リンク
- Vue.js コンポーネントの基礎: [https://vuejs.org/guide/essentials/component-basics](https://vuejs.org/guide/essentials/component-basics)
- Vue.js `defineProps`: [https://vuejs.org/api/sfc-script-setup.html#defineprops](https://vuejs.org/api/sfc-script-setup.html#defineprops)
- Vue.js `defineEmits`: [https://vuejs.org/api/sfc-script-setup.html#defineemits](https://vuejs.org/api/sfc-script-setup.html#defineemits)
- Vue.js スロット: [https://vuejs.org/guide/components/slots](https://vuejs.org/guide/components/slots)




---

## Step 5: Vue Routerによるルーティング

### 目的
Vue Router を使用して、シングルページアプリケーション (SPA) のルーティング機能を実装します。

### 概要
Vue Router は Vue.js の公式ルーティングライブラリで、アプリケーションの URL とコンポーネントをマッピングし、ブラウザの履歴管理と連携して SPA のナビゲーションを可能にします。このステップでは、Vue Router のインストール、ルートの定義、そしてナビゲーションの方法を学びます。

### 手順

1. **Vue Router のインストール**
   プロジェクトのルートディレクトリで、以下のコマンドを実行して Vue Router をインストールします。

   ```bash
   npm install vue-router@4
   ```

2. **ルーターインスタンスの作成と設定**
   `src/router/index.ts` ファイルを新規作成し、ルーターインスタンスを定義します。ここでは、`createRouter` と `createWebHistory` を使用します。

   ```typescript
   // src/router/index.ts (新規作成)
   import { createRouter, createWebHistory } from 'vue-router';
   import HomeView from '../views/HomeView.vue';
   import AboutView from '../views/AboutView.vue';

   const router = createRouter({
     history: createWebHistory(import.meta.env.BASE_URL),
     routes: [
       {
         path: '/',
         name: 'home',
         component: HomeView,
       },
       {
         path: '/about',
         name: 'about',
         component: AboutView,
       },
     ],
   });

   export default router;
   ```

3. **ビューコンポーネントの作成**
   ルーティングされるページに対応するコンポーネントを作成します。

   ```vue
   <!-- src/views/HomeView.vue (新規作成) -->
   <template>
     <div>
       <h1>Home Page</h1>
       <p>Welcome to the home page!</p>
     </div>
   </template>
   ```

   ```vue
   <!-- src/views/AboutView.vue (新規作成) -->
   <template>
     <div>
       <h1>About Page</h1>
       <p>This is the about page.</p>
     </div>
   </template>
   ```

4. **アプリケーションへのルーターの組み込み**
   `src/main.ts` ファイルを修正し、作成したルーターインスタンスを Vue アプリケーションに組み込みます。

   ```typescript
   // src/main.ts (修正)
   import { createApp } from 'vue';
   import App from './App.vue';
   import router from './router'; // 追加

   const app = createApp(App);
   app.use(router); // 追加
   app.mount('#app');
   ```

5. **ナビゲーションリンクとルータービューの追加**
   `src/App.vue` を修正し、ナビゲーションリンク (`<RouterLink>`) と、ルーティングされたコンポーネントが表示される場所 (`<RouterView>`) を追加します。

   ```vue
   <!-- src/App.vue (修正) -->
   <script setup lang="ts">
   // ... 既存のインポートは省略 ...
   </script>

   <template>
     <nav>
       <RouterLink to="/">Home</RouterLink> |
       <RouterLink to="/about">About</RouterLink>
     </nav>

     <RouterView />

     <!-- ... 既存のコンポーネントの表示は省略 ... -->
   </template>

   <style scoped>
   nav {
     width: 100%;
     font-size: 12px;
     text-align: center;
     margin-top: 2rem;
   }

   nav a.router-link-exact-active {
     color: var(--color-text);
   }

   nav a.router-link-exact-active:hover {
     background-color: transparent;
   }

   nav a {
     display: inline-block;
     padding: 0 1rem;
     border-left: 1px solid var(--color-border);
   }

   nav a:first-of-type {
     border: 0;
   }
   </style>
   ```

### コード例

上記の `src/router/index.ts`、`src/views/HomeView.vue`、`src/views/AboutView.vue` を作成し、`src/main.ts` と `src/App.vue` を修正して、ルーティング機能を試してみてください。

### 参考リンク
- Vue Router 公式ドキュメント: [https://router.vuejs.org/](https://router.vuejs.org/)
- Vue Router インストール: [https://router.vuejs.org/guide/#installation](https://router.vuejs.org/guide/#installation)
- Vue Router ルート定義: [https://router.vuejs.org/guide/essentials/dynamic-matching.html](https://router.vuejs.org/guide/essentials/dynamic-matching.html)




---

## Step 6: Piniaによる状態管理

### 目的
Pinia を使用して、Vue.js アプリケーション全体の状態を効率的に管理する方法を学びます。

### 概要
Pinia は Vue.js の公式状態管理ライブラリであり、Vuex の後継としてよりシンプルで型安全な API を提供します。ストアを定義し、アプリケーションのどこからでも状態にアクセス・変更できるようになります。このステップでは、Pinia のインストール、ストアの定義、そしてコンポーネントでの使用方法を学びます。

### 手順

1. **Pinia のインストール**
   プロジェクトのルートディレクトリで、以下のコマンドを実行して Pinia をインストールします。

   ```bash
   npm install pinia
   ```

2. **Pinia ストアの作成**
   `src/stores/counter.ts` ファイルを新規作成し、カウンターのストアを定義します。Pinia のストアは `defineStore` 関数を使って定義します。

   ```typescript
   // src/stores/counter.ts (新規作成)
   import { defineStore } from 'pinia';

   export const useCounterStore = defineStore('counter', {
     state: () => ({
       count: 0,
       name: 'Eduardo',
     }),
     getters: {
       doubleCount: (state) => state.count * 2,
     },
     actions: {
       increment() {
         this.count++;
       },
       incrementBy(amount: number) {
         this.count += amount;
       },
     },
   });
   ```

3. **アプリケーションへの Pinia の組み込み**
   `src/main.ts` ファイルを修正し、作成した Pinia インスタンスを Vue アプリケーションに組み込みます。

   ```typescript
   // src/main.ts (修正)
   import { createApp } from 'vue';
   import { createPinia } from 'pinia'; // 追加
   import App from './App.vue';
   import router from './router';

   const app = createApp(App);
   const pinia = createPinia(); // 追加

   app.use(pinia); // 追加
   app.use(router);
   app.mount('#app');
   ```

4. **コンポーネントでのストアの使用**
   コンポーネント内でストアを使用するには、`useCounterStore()` を呼び出し、リアクティブな状態、ゲッター、アクションにアクセスします。

   ```vue
   <!-- src/components/CounterDisplay.vue (新規作成) -->
   <script setup lang="ts">
   import { useCounterStore } from '../stores/counter';
   import { storeToRefs } from 'pinia';

   const counterStore = useCounterStore();

   // state を直接参照するとリアクティブ性が失われるため、storeToRefs を使用
   const { count, name } = storeToRefs(counterStore);

   // getters は直接参照可能
   const doubleCount = counterStore.doubleCount;

   // actions は直接呼び出し可能
   const increment = () => {
     counterStore.increment();
   };

   const incrementByFive = () => {
     counterStore.incrementBy(5);
   };
   </script>

   <template>
     <div>
       <h3>Pinia Counter</h3>
       <p>Count: {{ count }}</p>
       <p>Double Count: {{ doubleCount }}</p>
       <p>Name: {{ name }}</p>
       <button @click="increment">Increment</button>
       <button @click="incrementByFive">Increment by 5</button>
     </div>
   </template>
   ```

### コード例

上記の `src/stores/counter.ts` を作成し、`src/main.ts` を修正し、`src/components/CounterDisplay.vue` を作成して `src/App.vue` で使用してみてください。

```vue
<!-- src/App.vue (修正) -->
<script setup lang="ts">
// ... 既存のインポートは省略 ...
import CounterDisplay from './components/CounterDisplay.vue'; // 追加
</script>

<template>
  <!-- ... 既存のコンポーネントの表示は省略 ... -->

  <h2>Step 6: Piniaによる状態管理の例</h2>
  <CounterDisplay />
</template>
```

### 参考リンク
- Pinia 公式ドキュメント: [https://pinia.vuejs.org/](https://pinia.vuejs.org/)
- Pinia インストール: [https://pinia.vuejs.org/getting-started/installation.html](https://pinia.vuejs.org/getting-started/installation.html)
- Pinia ストアの定義: [https://pinia.vuejs.org/core-concepts/stores.html](https://pinia.vuejs.org/core-concepts/stores.html)
- Pinia コンポーネントでの使用: [https://pinia.vuejs.org/core-concepts/state.html#accessing-state](https://pinia.vuejs.org/core-concepts/state.html#accessing-state)




---

## Step 7: API通信とデータ取得

### 目的
外部 API と通信し、データを取得して Vue.js アプリケーションに表示する方法を学びます。

### 概要
モダンな Web アプリケーションでは、バックエンド API からデータを取得して表示することが一般的です。このステップでは、JavaScript の標準機能である `fetch` API と `async/await` を使用して非同期通信を行い、データのローディング状態やエラーハンドリングを考慮したコンポーザブル関数を作成します。

### 手順

1. **API 通信用のコンポーザブル関数の作成**
   再利用可能な API 通信ロジックをカプセル化するために、コンポーザブル関数を作成します。これにより、ローディング状態、エラー、取得したデータを一元的に管理できます。

   ```typescript
   // src/composables/useFetch.ts (新規作成)
   import { ref, watchEffect } from 'vue';

   export function useFetch<T>(url: string) {
     const data = ref<T | null>(null);
     const error = ref<string | null>(null);
     const loading = ref<boolean>(true);

     const fetchData = async () => {
       loading.value = true;
       error.value = null;
       try {
         const response = await fetch(url);
         if (!response.ok) {
           throw new Error(`HTTP error! status: ${response.status}`);
         }
         data.value = await response.json();
       } catch (e: any) {
         error.value = e.message;
       } finally {
         loading.value = false;
       }
     };

     watchEffect(() => {
       fetchData();
     });

     return { data, error, loading };
   }
   ```

2. **API からデータを取得して表示するコンポーネントの作成**
   作成した `useFetch` コンポーザブル関数をコンポーネント内で使用し、API から取得したデータを表示します。ここでは、JSONPlaceholder のダミー API を使用します。

   ```vue
   <!-- src/components/PostList.vue (新規作成) -->
   <script setup lang="ts">
   import { useFetch } from "../composables/useFetch";

   interface Post {
     userId: number;
     id: number;
     title: string;
     body: string;
   }

   const { data: posts, error, loading } = useFetch<Post[]>(
     "https://jsonplaceholder.typicode.com/posts"
   );
   </script>

   <template>
     <div>
       <h3>API Communication Example</h3>
       <p v-if="loading">Loading posts...</p>
       <p v-else-if="error">Error: {{ error }}</p>
       <ul v-else>
         <li v-for="post in posts" :key="post.id">
           <h4>{{ post.title }}</h4>
           <p>{{ post.body }}</p>
         </li>
       </ul>
     </div>
   </template>
   ```

### コード例

上記の `src/composables/useFetch.ts` を作成し、`src/components/PostList.vue` を作成して `src/App.vue` で使用してみてください。

```vue
<!-- src/App.vue (修正) -->
<script setup lang="ts">
// ... 既存のインポートは省略 ...
import PostList from './components/PostList.vue'; // 追加
</script>

<template>
  <!-- ... 既存のコンポーネントの表示は省略 ... -->

  <h2>Step 7: API通信とデータ取得の例</h2>
  <PostList />
</template>
```

### 参考リンク
- Vue.js コンポーザブル: [https://vuejs.org/guide/reusability/composables.html](https://vuejs.org/guide/reusability/composables.html)
- MDN Web Docs - Fetch API: [https://developer.mozilla.org/ja/docs/Web/API/Fetch_API](https://developer.mozilla.org/ja/docs/Web/API/Fetch_API)
- MDN Web Docs - async function: [https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Statements/async_function](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Statements/async_function)


