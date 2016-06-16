
If you are using the popular @praeclarum SQLite-net library with Xamarin.Android, beginning with Android N, you need to bundle a native SQLite library with your app.  Here are the steps to do that:

1.  Use the PCL version of SQLite-net from nuget.  Its package ID is `sqlite-net-pcl`

2.  Make sure the `SQLitePCL.raw` package (which was brought in as a dependency of `sqlite-net-pcl`) is at 0.9.x.

3.  Add the nuget package `SQLitePCL.plugin.sqlite3.android`

4.  Somewhere in your app initialization code, add this line:

    SQLitePCL.raw.SetProvider(new SQLitePCL.SQLite3Provider_esqlite3())

