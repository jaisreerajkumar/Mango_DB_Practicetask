# MongoDB Basic Practice Task

## 📌 Objective
To understand the basics of MongoDB, its core commands, and apply the knowledge by performing CRUD operations and implementing a simple real-world use case.

---

## 🛠️ Tools & Technologies
- MongoDB
- MongoDB Shell / MongoDB Compass
- NoSQL Database

---

## 📂 Project Overview
This project demonstrates:
- Database and collection creation
- Insert, Read, Update, and Delete (CRUD) operations
- Usage of MongoDB query operators
- Implementation of a real-world use case

---

## 1️⃣ Database & Collection Setup

### Create Database
```js
use studentDB
Create Collection
js
Copy code
db.createCollection("students")
2️⃣ Insert Operations
Insert One Document
js
Copy code
db.students.insertOne({
  name: "Rahul",
  age: 22,
  course: "MERN Stack",
  status: "ongoing"
})
Insert Multiple Documents
js
Copy code
db.students.insertMany([
  { name: "Anita", age: 21, course: "Python", status: "completed" },
  { name: "Karan", age: 23, course: "MERN Stack", status: "ongoing" },
  { name: "Sneha", age: 20, course: "Java", status: "ongoing" }
])
3️⃣ Read Operations
Fetch All Documents
js
Copy code
db.students.find()
Fetch Students Enrolled in MERN Stack
js
Copy code
db.students.find({ course: "MERN Stack" })
4️⃣ Update Operations
Update a Single Document
js
Copy code
db.students.updateOne(
  { name: "Rahul" },
  { $set: { status: "completed" } }
)
Update Multiple Documents
js
Copy code
db.students.updateMany(
  { course: "MERN Stack" },
  { $set: { status: "completed" } }
)
5️⃣ Delete Operations
Delete One Document
js
Copy code
db.students.deleteOne({ name: "Sneha" })
Delete All Documents (Practice Purpose Only)
js
Copy code
db.students.deleteMany({})
6️⃣ Query Operators
$gt (Greater Than)
js
Copy code
db.students.find({ age: { $gt: 21 } })
$lt (Less Than)
js
Copy code
db.students.find({ age: { $lt: 22 } })
$in
js
Copy code
db.students.find({ course: { $in: ["MERN Stack", "Python"] } })
$and
js
Copy code
db.students.find({
  $and: [
    { course: "MERN Stack" },
    { status: "completed" }
  ]
})
$or
js
Copy code
db.students.find({
  $or: [
    { age: { $lt: 21 } },
    { status: "completed" }
  ]
})
$exists
js
Copy code
db.students.find({ status: { $exists: true } })
7️⃣ Real-World Use Case: Library System
Insert Books
js
Copy code
db.books.insertMany([
  { title: "MongoDB Basics", author: "John", price: 500, available: true },
  { title: "Node.js Guide", author: "Anna", price: 650, available: true },
  { title: "React Handbook", author: "Mark", price: 700, available: false }
])
Find Available Books
js
Copy code
db.books.find({ available: true })
Update Book Availability
js
Copy code
db.books.updateOne(
  { title: "MongoDB Basics" },
  { $set: { available: false } }
)
Delete Expensive Books
js
Copy code
db.books.deleteMany({ price: { $gt: 600 } })
✅ Outcome
By completing this task, you will be able to:

Perform CRUD operations confidently in MongoDB

Use MongoDB query operators effectively

Structure and manage data in a NoSQL database

Apply MongoDB concepts to real-world applications

👤 Author
Jayasree

📄 License
This project is created for learning and academic purposes.

yaml
Copy code

---

### ✅ Next Steps (Optional)
If you want, I can:
- Add **screenshots section** to README
- Make it **more professional**
- Add **MongoDB Compass steps**
- Customize for **college submission**

Just tell me 👍

