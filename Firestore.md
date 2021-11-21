## Firebase
### 1. 시작  
``` const db = getFirestore();```

### 2. document 접근
```js
const docRef = doc(db, "doc경로");
const docRef2 = doc(docRef1, "collection2/documnet2");
```
doc경로는 collection/document/collection/document와 같이 짝수개로 이루어져야 함.

### 3. setDoc
```js
setDoc(doc, data, {merge:true});
```
