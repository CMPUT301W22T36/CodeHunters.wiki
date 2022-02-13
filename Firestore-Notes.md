# Will probably be deleted later.
## From [Firestore Data Model](https://firebase.google.com/docs/firestore/data-model):



  - Cloud Firestore is optimized for storing ***large collections*** of ***small documents***.
    - Each document contains a set of key-value pairs.
    - If either the collection or document does not exist, Cloud Firestore creates it.

### Documents
  - Simple document: 
      ```
      📄 alovelace
        first : "Ada"
        last : "Lovelace"
        born : 1815
      ```
  - Nested document:
      ```
      📄 alovelace
        name :
          first : "Ada"
          last : "Lovelace"
        born : 1815
      ```

### Collections
Collection = 🗂  
Document = 📄
```
🗂 users
    📄 alovelace
        first : "Ada"
        last : "Lovelace"
        born : 1815

    📄 aturing
        first : "Alan"
        last : "Turing"
        born : 1912
```


### References

  - You can create a reference whether or not data exists there.
  - Creating a reference does not perform any network operations.

#### Reference to document

```java
DocumentReference alovelaceDocumentRef = db.collection("users").document("alovelace");
```
For simplicity, documents can be referenced by path too:
```java
DocumentReference alovelaceDocumentRef = db.document("users/alovelace");
```

#### Reference to collection

```java
CollectionReference usersCollectionRef = db.collection("users");
```


### Subcollections

You can create a subcollection called messages for every room document in your rooms collection:
```
🗂 rooms

    📄 roomA

    name : "my chat room"

        🗂 messages

            📄 message1

            from : "alex"
            msg : "Hello World!"

            📄 message2

            ...

    📄 roomB

    ...
```
 - ***Deleting a document does not delete its subcollections!***


### Questions:
  - Does Firebase use a persistent or non-persistent connection? 
    - Can Firebase send unprompted data updates, and if so, how do we implement registration of handlers?

