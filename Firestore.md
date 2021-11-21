## Firebase
### 1. 시작  
``` const db = getFirestore();```


### 2. document, collection 접근
```js
const docRef = doc(db, "doc경로");
const docRef2 = doc(docRef1, "collection2/documnet2");
```
doc경로는 collection/document/collection/document와 같이 짝수개로 이루어져야 함.

```js
const collectionRef = collection(db, "collection경로");
```
collection경로는 홀수개로 이루어져야 함.


### 3. setDoc
```js
setDoc(docRef, data, {merge:true});
```


### 4. addDoc
```js
addDoc(collectionRef, data)
```


### 5. getDoc
```js
const snapShot = await getDoc(docRef);
if(snapshot.exists()){
  console.log(JSON.stringify(snapShot.data()));
}
```


### onSnapshot : document 변경 감지
```js
onSnapshot(docRef, snapshot) =? {
  if(snapshot.exists()){
    console.log(JSON.stringify(snapShot.data()));
  }
}
```