Since this game is in constant development, there are times we have to do things that you're not really supposed to be able to do in Symfony2. I (Andrew) suspect they expect you to export and import SQL data or have some sort of tool to copy everything over, rather than doing SQL structure changes to the live database while it contains data.

So, this guide is going to include all the steps you need to take to load in new tables, to include new DataFixures, into an existing Symfony2 Doctrine2 Database. For this example, we're going to be working with the following:

* DataFixture/ORM/LoadPositionData.php
* Entity/PositionType.php
* Entity/RealmPosition.php
* Resources/config/doctrine/RealmPosition.orm.xml
* Resources/config/doctrine/PositionType.orm.xml

The goal here, in our example, is to extend the existing RealmPosition table to include a settable Type, which we'll load in as a DataFixture for initial population. We're doing a few other changes to that table, but the big one we care about for this example is the Type field, as it's mapped to the new PositionType table that we haven't added to the database yet.

So, what's the order of operations required? 

1. Ensure all your files are setup correctly and in the appropriate locations.

2. Run command: "php app/console doctrine:generate:entities BM2/SiteBundle/Entity/PositionType" 
> This is to fill the existing PositionType.php entity file with the correct references, as dictacted by the PositionType.orm.xml file.

3. Run command: "php app/console doctrine:schema:update --dump-sql"
> This will confirm the correct tables and edits are being made. If they are, continue, if not fix and try again.

4. Run command: "php app/console doctrine:schema:update --force"
> This will apply the previously listed SQL updates. For M&F, we'll always have some geodata updates when this is run, so don't freak out if you see some. There's usually 14.

5. Run command: "php app/console doctrine:generate:entities BM2/SiteBundle/Entity/RealmPosition" 
> This will correct the old RealmPosition entity file with the new rules, as dictacted by the RealmPosition.orm.xml file.

6. Run command: "php app/console doctrine:fixtures:load --fixtures=src/BM2/SiteBundle/DataFixtures/ORM/LoadPositionData.php --append" 
> This will load a specific DataFixture to the database. --append is important because otherwise you'll probably drop your entire database before loading. :)

And there you go. With that your new tables should be loaded in and fully operational. Just don't forget to edit everything else! Like your controllers or views or translation strings.