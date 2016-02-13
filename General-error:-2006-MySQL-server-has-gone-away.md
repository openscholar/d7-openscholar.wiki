![Screen shot of OpenScholar "MySQL server has gone away" page](http://i1163.photobucket.com/albums/q541/Ethan_Mallove/Screen%20Shot%202016-02-13%20at%2012.43.40%20PM.png)

Additional uncaught exception thrown while handling exception.

Original

PDOException: SQLSTATE[HY000]: General error: 2006 MySQL server has gone away: DELETE FROM {semaphore} WHERE (name = :db_condition_placeholder_0) AND (value = :db_condition_placeholder_1) ; Array ( [:db_condition_placeholder_0] =&gt; menu_rebuild [:db_condition_placeholder_1] =&gt; 56798203756bf6ae691a252.08854840 ) in lock_release() (line 254 of /Applications/MAMP/D73X/www/includes/lock.inc).

Additional

PDOException: SQLSTATE[HY000]: General error: 2006 MySQL server has gone away: SELECT ff.* FROM {filter_format} ff WHERE (status = :db_condition_placeholder_0) ORDER BY weight ASC; Array ( [:db_condition_placeholder_0] =&gt; 1 ) in filter_formats() (line 427 of /Applications/MAMP/D73X/www/modules/filter/filter.module).

Uncaught exception thrown in session handler.

PDOException: SQLSTATE[HY000]: General error: 2006 MySQL server has gone away: SELECT 1 AS expression FROM {sessions} sessions WHERE ( (sid = :db_condition_placeholder_0) AND (ssid = :db_condition_placeholder_1) ); Array ( [:db_condition_placeholder_0] =&gt; 9FqENF4uydoB6WeQwGg028TyixfOGrpf4YhbPunh5L0 [:db_condition_placeholder_1] =&gt; ) in _drupal_session_write() (line 209 of /Applications/MAMP/D73X/www/includes/session.inc).

Uncaught exception thrown in shutdown function.

PDOException: SQLSTATE[HY000]: General error: 2006 MySQL server has gone away: DELETE FROM {semaphore} WHERE (value = :db_condition_placeholder_0) ; Array ( [:db_condition_placeholder_0] =&gt; 56798203756bf6ae691a252.08854840 ) in lock_release_all() (line 269 of /Applications/MAMP/D73X/www/includes/lock.inc).
