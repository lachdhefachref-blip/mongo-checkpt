task1 :
create a database called contact
![alt text](image.png)
task2 :
Create a collection called "contactlist"
db.createCollection("contactlist")
![alt text](image-1.png)
task3 :
db.contactlist.insertMany([
  { lastName: "Ben", firstName: "Moris", email: "ben@gmail.com", age: 26 },
  { lastName: "Kefi", firstName: "Seif", email: "kefi@gmail.com", age: 15 },
  { lastName: "Emilie", firstName: "brouge", email: "emilie.b@gmail.com", age: 40 },
  { lastName: "Alex", firstName: "brown", age: 4 },
  { lastName: "Denzel", firstName: "Washington", age: 3 }
])
![alt text](image-2.png)
task4 :
Display all the information about only one person using his ID.
db.contactlist.findOne({ _id: ObjectId("69931e7f401471850a735189") })
![alt text](image-3.png)
task5 :
Display all the contacts with an age >18.
db.contactlist.find({ age: { $gt: 18 } })
![alt text](image-4.png)
task6 :
Display all the contacts with an age>18 and name containing "ah".
db.contactlist.find({ age: { $gt: 18 }, lastName: /ah/ })
task7 :
Change the contact's first name from"Kefi Seif" to "Kefi Anis".
db.contactlist.updateOne(
  { lastName: "Kefi", firstName: "Seif" },
  { $set: { firstName: "Kefi Anis" } }
).
![alt text](image-5.png)

