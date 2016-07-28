Welcome to the MongoDB.Context wiki!

This project aims to simplify access to (and modification of) MongoDB entities, by wrapping and tracking changes made within the scope of a context.

The official MongoDB C# driver, while powerful, is not as simple to use for simple CRUD - in my experience, I found myself using the Builders<> class far too often and the code became messy quickly.

Inspiration was definitely drawn from the Linq2Sql DataContext syntax, as shown below.

Desired Syntax:

    using (var ctx = new MongoDbContext()) 
    { 
        var entity = ctx.Entities.Find(z => z.Foo == "Bar").SingleOrDefault();
        entity.Baz = 1;

        ctx.SubmitChanges();
    }