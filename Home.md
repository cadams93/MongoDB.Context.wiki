Welcome to the MongoDB.Context wiki!

Desired Syntax (similar to Linq2Sql DataContext):

    using (var ctx = new MongoContext()) 
    { 
        var entity = ctx.Entities.Find(z => z.Foo == "Bar").SingleOrDefault();
        entity.Baz = 1;

        ctx.SubmitChanges();
    }