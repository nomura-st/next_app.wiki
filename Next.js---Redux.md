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
  - store.dispatch ： 
    Actionを渡してStoreを変更(Reducerが実行される)＝Eventを起動