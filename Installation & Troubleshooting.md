1. Open `mytcg/db.php` and change settings accordingly.
2. Upload files to server.
3. Run `yoursite.ext/mytcg/db.php`.
4. No errors? You're good to go!
5. In your navigation, add a link to `news.php`.

## Troubleshooting
If you receive errors, please look over the `db.php` file and make sure your settings are correct, as this is the common error.

### Settings
The settings in the `db.php` file look like this:
```
/*
// This file prevents you from having to repeat this info!
// MySQL database info
// ASK YOUR HOST IF YOU ARE UNSURE!
// $db_server = typically localhost
// $db_database = the database
// $db_password = the database password
// $db_user = the database user
*/
mysql_connect ('$db_server', '$db_user', '$db_password') ;
mysql_select_db ('$db_database');
```

The section you should change is not what is in the comments, but what is as followed:

```
mysql_connect ('$db_server', '$db_user', '$db_password');
mysql_select_db ('$db_database');
```

Make it look somewhat like this:

```
mysql_connect ('localhost', 'lizand_mytcg', 'gfd387*js^^G2*(HKjs8(^Hk');
mysql_select_db ('lizand_mytcg');
```

Changing the table names will only break the script, so let's not do that, okay? ;)