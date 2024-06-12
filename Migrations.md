# How to start the process for a migration?
First of all is important to note that you need to add an entity in the `Domain` wich also need to have the respective name of the entity in the created folder:

![image](https://github.com/NicoZela23/Online-Learning-Management/assets/80793210/ece33a03-c460-4b4b-a6a2-10bbf720a71c)

After Defining the values that your entity will have you need to create a folder with the name of the entity you are working with inside the Repository layer, inside of this new folder will be your Repository and your configurations, we will focus more on the configuration file:

![image](https://github.com/NicoZela23/Online-Learning-Management/assets/80793210/82ae737d-587f-4fc2-ab5c-8c8dd21fe13f)

Inside your configuration you will need to define the ruleset that your table will follow with this structure **(This is just a base case all the builder methods to define realtions needs to be investigated acoording your tasks)**:
![image](https://github.com/NicoZela23/Online-Learning-Management/assets/80793210/70753690-27fe-4d65-9ddf-9f13923e3843)

## Migration config application
Now after everything is settep up we need to enter the `ApplicationDbContext.cs` file inside the `infrastructure/data` folder will have the builder for our models and their respective configuration

![image](https://github.com/NicoZela23/Online-Learning-Management/assets/80793210/10bc1ed8-6498-4eb8-8e8a-954bd13f33a2)

Whe need to define our `Dbset` for every entity worked so it need to follow this to be after the `ApplicationDbContext` constructor

> public DbSet<YourEntity> YourEntitie { get; set; }

And finally inside the `OnModelCreating` method we need to add in the builder our configuration using this structure:

> modelBuilder.ApplyConfiguration(new YourEntityConfiguration());

## Migration Commands

Now that everything is settep up in the codebase we need to enter the `Nuget Packet Manager Console`:
![image](https://github.com/NicoZela23/Online-Learning-Management/assets/80793210/f3b5b3b4-8b8b-4162-b97e-cad8c2475913)

It will display the packet manager console in the bottom part of our screns, inside this shell and after following the past steps you need to execute this two commands:

`add-migration "NameOfyourMigrationAdded"`

`update-database`

One after the other. Following this steps your migrations will be ready in your database!

## In case of update of the entity or Configuration?
In this case you need to follow the same past steps, just make sure to put both commads

`add-migration "NameOfWhatYouUpdateInTheMigration"`

`update-database`