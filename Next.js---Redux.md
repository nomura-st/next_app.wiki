# Install
```
npm install redux react-redux @reduxjs/toolkit redux-logger --save
npm install @types/react-redux @types/redux-logger --save-dev
```

https://redux.js.org/tutorials/essentials/part-1-overview-concepts

## Term
- Action
  - = Event
- Reducer
  - = Event listener 
  - A reducer is a function that receives the current state and an action object, decides how to update the state if necessary, and returns the new state
    - calculate the new state value based on the state and action arguments
    - must not do any asynchronous logic, calculate random values, or cause other "side effects"
- Store
  - getState ： 現在の値を取得
  - configureStore ： 
    Reducerを渡してstoreを生成
```
export default configureStore({
  reducer: {
    counter: counterReducer
  }
})
```
  - 上記の場合、
    - state.counterを作る
    - Actionがdispatchされたとき、counterReducerがstate.counterを変更する

  - store.dispatch ： 
    Actionを渡してStoreを変更(Reducerが実行される)＝Eventを起動

- Slice ： 
    a collection of Redux reducer logic and actions for a single feature

```
export const xxxSlice = createSlice({
  name: 'sss',
  initialState: {
    value: ...
  },
  reducers: {
    xxx: state => {...}, // =>Reducer
    yyy: state => {...}, // =>Reducer
    zzz: state => {...}, // =>Reducer
  }
})

export const { xxx, yyy, zzz} = xxxSlice.actions // sss/xxxのようなActionを生成するAction Creator (Reducerと同じ名前)

const newState = xxxSlice.reducer(
  { value: 10 },
  xxxSlice.actions.xxx()  // sss/xxxアクションをreducerに渡してstore変更実行
)
```


## Hooks
- useSelector
  -  Redux storeはコンポーネントファイルに直接importできないので、セレクタ関数を渡して現在値を取得する(store.getState()の代わり)
```
useSelector((state) => state.xxxx)
```

- useDispatch
  -  Redux storeはコンポーネントファイルに直接importできないので、dispatch関数を取得する(store.dispatch(xxx())を直接実行する代わり)
```
const dispatch = useDispatch()
...
<button
  onClick={() => dispatch(increment())}
>
```

- useMemo
  - 以前行われた計算の結果をキャッシュし、useMemoが属するコンポーネントが再レンダリングしても、useMemoの第2引数（deps）が更新されていない場合は計算をスキップして以前の結果を使う

```
const result = useMemo(() => {
  return すごく重い計算(計算に必要ななんらかのデータ);
}, [計算に必要ななんらかのデータ]);
```



# RTK Query

## createApi
- Your application is expected to have only one createApi call in it
- If your app does fetch data from multiple servers, you can either specify full URLs in each endpoint, or if necessary create separate API slices for each server.
- With RTK Query, we typically export the entire "API slice" object itself, because it has several fields that may be useful.
- getPostsというエンドポイントを作ると、useGetPostsQuery (use + getPosts + Query/Mutation)というHookが作られる
- useGetPostsQueryのパラメータは1つ（複数の場合はオブジェクト化する）
- queriesとmutationsを"tags"で紐づける
  - tagTypes : createApiのrootに定義。使用するタグのリスト
  - providesTags : queriesにつけるタグ
  - invalidatesTags : mutationsにつけるタグ。同じタグが付いているqueriesを無効化する
- まったく同じクエリを別のコンポーネントで使用した場合、キャッシュが使用される
- 画面内の各コンポーネントが参照（使用）しているクエリが０（一度使ったクエリと同じものを使うコンポーネントがいなくなった）から一定時間（デフォルト６０秒）経過した場合、そのクエリのキャッシュを削除
  - 全データ取得queryと１データ変更mutationに同じタグをつけると、１データ変更ごとに毎回全データが再フェッチされてしまう
    - idのついたタグ `{type: 'Post', id}` を使用する

