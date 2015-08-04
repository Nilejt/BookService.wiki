Lab with  purpose to create familiarity with WebAPI and its implementations. When using webApi with MVC, the program automatically compiles a value controller along with a WebApi folder that mimics the Route config folder in some ways. 

2. Controllers and Models
Following commit involved creating new models and the accompanying controllers. The controllers (Authors/BooksController) allow the information in the model classes (Author and Books) to have query-able data. The information stored will be ID (key for the books), author, title, genre and price. The program will only have one database referred from the BookServiceContext model. 

3. Seeding the database
3rd step of the exercise involved taking steps to seed information into the database. In order to achieve that, the Configuration class is set in place to handle the seeding requirements. The "Seed" method is then called to add the data. In order to make sure data isn't added twice there is also "Add/Update" to be sure that duplicate information is not stored into the collection. 

4. Seeding the database*.

5. Intro to Javascript.
This section of the lab required using Install-Package in the package manager to download the appropriate KnockoutJs scripts. Knockout is a javascript library that allows the user to create responsive website for end users. 