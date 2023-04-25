# Login
```javascript
app.get('/', async (req, res) => {

if(req.query.username && req.query.password)   
{ //authenticated
  console.log("authenticated", req.query.username);

}
else
{
  //you aint 
  console.log("not", req.query.username);

}


  if(true){
    console.log("im authenticated!"); 

    let result = await cxnDB().catch(console.error); 
    // console.log("get/: ", result);
    res.render('index', {  courseData : result })
}
// else if(authenticated === false) {
//   console.log("im NOT authenticated!"); 
//   // authenticated = true;
//   res.redirect('/login');
// }
})

app.get('/login', async(req,res) => {

  res.render('login'); 

  // res.render('login', {  courseData : result })
})

```

# Documents

```javascript
app.get('/create', async (req, res) => {~

  //get data from the form 

  console.log("in get to slash update:", req.query.course_name);
  course_pull = req.query.course_name;
  console.log("in get to slash update:", req.query.description);
  desc_pull = req.query.description;
  console.log("in get to slash update:", req.query.count);
  count_pull = req.query.count;

  //update in the database. 
  client.connect;
  const collection = client.db("CISDB").collection("CISCourses");

  try {

    await collection.insertMany([
      { course_name: course_pull, description: desc_pull, count: count_pull },
    ]);
    // .then(result => {
    //   console.log(result); 
    //   res.redirect('/');
    // })
  } catch (error) {
    console.log("me no working");

  }
})
```
# Search Function
```javascript
    function myFunction() {
      var input, filter, cards, cardContainer, h5, title, i;
      input = document.getElementById("myFilter");
      filter = input.value.toUpperCase();
      cardContainer = document.getElementById("myItems");
      cards = cardContainer.getElementsByClassName("card");
      for (i = 0; i < cards.length; i++) {
        title = cards[i].querySelector(".card-body");
        if (title.innerText.toUpperCase().indexOf(filter) > -1) {
          cards[i].style.display = "";
        } else {
          cards[i].style.display = "none";
        }
      }
    }
```