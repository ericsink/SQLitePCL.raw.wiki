
You need at least version 1.2.1 of [sqlite-net-pcl](https://www.nuget.org/packages/sqlite-net-pcl).  This nuget package should be added to your portable library project but *not* to your app project.

In your app project, add a reference to the nuget package [SQLitePCLRaw.bundle_sqlcipher](https://www.nuget.org/packages/SQLitePCLRaw.bundle_sqlcipher/)

What happens here is that SQLite-net references bundle_green, but at build time, bundle_sqlcipher gets substituted in its place.

