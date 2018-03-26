## Setting up a server using SilverWolf.DayZ!

### Step 1: Setting up a MySQL database.

MySQL is a Relational Database Management System using the Structured Query Language.

For information on its setup and installation, visit the [Official Setup Page](https://dev.mysql.com/doc/mysql-getting-started/en/).

### Step 2: Installing the plugin.

When you download any version of the plugin past `v1.1`, you will receive a `.zip` containing quite a bit of `.dll`s.

The file at the root of the `.zip`, named `SilverWolf.DayZ.dll` belongs in the `Plugins/` folder in your Rocket Server directory.

![](https://i.imgur.com/5MdbXG0.png)

### Step 3: Installing the libraries.

Place everything from the `Libraries/` folder into the `Libraries/` folder of you RocketMod installation.

![](https://i.imgur.com/AGvqJ51.png)

### Step 4: Generate the configuration file.

Simply run the server now to have it generate its files.

You will most likely get an error. (This is normal as MySQL isn't setup yet)

### Step 5: Configure MySQL.

Inside the configuration file, you'll find a section like this:

```xml
<DatabaseSettings>
    <Database>unturned</Database>
    <Username>root</Username>
    <Password>toor</Password>
    <Address>127.0.0.1</Address>
    <Port>3306</Port>
    <TableName>dayz_humanity</TableName>
</DatabaseSettings>
```

Change all the settings in here to match the style of your MySQL database.

I would recommend to keep the `TableName` the same unless you are running multiple servers using this plugin.

### Step 6: Return to the [Home Page](https://github.com/ChubbyQuokka/SilverWolf.DayZ/wiki) and go through every single Feature Page to properly configure each feature.