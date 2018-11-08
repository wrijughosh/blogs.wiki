If you have CosmosDB created in Azure and want to test from your NodeJS app simply try using this below which would connect the CosmosDB, Create a collection if not available, add values and will display

    var mongoClient = require("mongodb").MongoClient;
    var url = "mongodb://mongourl";

    mongoClient.connect(url, function (err, db) {
        if (err) throw err;    
        console.log("Connected to Db");
        var dbo = db.db("hrdb");
        dbo.createCollection("employees", function(err, res){
            if(err) throw err;
            
            //insert 
            var names = ["John", "Joe", "George", "Richard", "Bill", "Satya", "Glenn"];
            names.forEach(ele => {          
                var objEmployee = {name: ele, Company: "MSFT"};
                dbo.collection("employees").insertOne(objEmployee, function(err, res){
                if(err) throw err;
                console.log("The " + ele + " is inserted!!!");
                });
            });
        
            //Display
            dbo.collection("employees").find({}).toArray(function(err, result){
                if (err) throw err;
                console.log(result);
            });

            db.close();
        });
    });