以下サイトを参考


- 以下にアクセス
  - https://console.firebase.google.com/
- プロジェクト作成
- ウェブアプリ作成
- コマンドでfirebaseをインストール
  - `npm install firebase`
- 



memo
```
次に Firebase を初期化し、使用するプロダクトの SDK の利用を開始します。

// Import the functions you need from the SDKs you need
import { initializeApp } from "firebase/app";
import { getAnalytics } from "firebase/analytics";
// TODO: Add SDKs for Firebase products that you want to use
// https://firebase.google.com/docs/web/setup#available-libraries

// Your web app's Firebase configuration
// For Firebase JS SDK v7.20.0 and later, measurementId is optional
const firebaseConfig = {
  apiKey: "AIzaSyCT3bAqHb0AMAc_eukqwJKpO5WZOnVzG90",
  authDomain: "account-book-5979e.firebaseapp.com",
  projectId: "account-book-5979e",
  storageBucket: "account-book-5979e.appspot.com",
  messagingSenderId: "892129250388",
  appId: "1:892129250388:web:b489b99e1d56b90b2371c1",
  measurementId: "G-Q0H9EE9L3Q"
};

// Initialize Firebase
const app = initializeApp(firebaseConfig);
const analytics = getAnalytics(app);
```