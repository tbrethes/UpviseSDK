# Upvise Client Library for .NET

The Upvise Client Library for .NET allows you to make direct HTTPS calls to the Upvise Cloud Database, from any client program. runnning on a desktop or server machine. You can query any application table, download and upload files to your Upvise account.

**Current Version: v5.1**, released **December 28th, 2026**

[Programming guide & API Reference](https://www.upvise.com/dev/guide/webservice.htm)

Requirements:
.NET Framework v4.8.1 or higher
or .NET 6 or higher

Runtime Requirements:
Needs full access right to local path **C:\ProgramData\Upvise**  or user **HOME** folder for local cache.

Usage of the Upvise Client Library is suject to our [API Tems of Use](https://www.upvise.com/legal/apitermsofuse.htm)


# Release notes v5.1
## Fixes and improvements
1. The local cache is now safe when several threads or processes use the same database.
2. A program stopped while saving no longer makes later reads fail.
3. `select` with a `where` is faster, and so is the first full sync of a table.
4. After a failed `commitBatch`, later inserts, updates and deletes are sent correctly.
5. `where` accepts values with an apostrophe (O''Brien) and column names in any case.
6. Decimals in a `where` give the same result on every machine.
7. `lastServerDate` is set after each `select` and `selectSince`.
8. Null, true, false and `DateTime` values are sent correctly.
9. `Job.getFiles` and `Job.getForms` find the files and forms linked to a job.
10. `Form.toJson` keeps the link to the job or project.
11. `Contact.fromJson` reads `note` and `webpage`.
12. Changes to form templates are visible within 5 minutes, without a restart.

### Changes in behaviour
1. An incorrect `where` throws an error: `LIKE`, unknown column, text/number mismatch or unexpected text.
2. Decimals in a `where` must use a point: `price>0.5`, not `price>0,5`.
3. `Query.filename` no longer has quotes around the name.
4. A null value does not clear a column. To clear a text column, send `""`.
5. A failed batch is not kept: call `beginBatch` and add the records again.

### How to upgrade
1. Test your programs with 5.1, especially the `where` conditions.
2. Stop all programs that use 4.9, then replace the DLL.
3. The first read of each table is slower, because the whole table is downloaded once.

# Release notes v4.9
1. new optional **Query.useDriveCacheD = true** static property to use high speed D:\ local SSD drive for cache storage when deployed with Azure App Services
2. new optional twofa param and idp param in user creation method **User.createUser(Query query, string name, string email, string password, int userType = User.STANDARD, string roleid = "", bool twoFa = false, string idp = "")**

# Release notes v4.8
1. new optional **Query.enableMemoryCache = true** static property to use memory cache in addition to file cache

# Release notes v4.7
1. bug fixes and optimization

# Release notes v4.6
1. Local File Cache optimization to reduce lock duration

# Release notes v4.4

1. Fixed bug with table with no record in Query.select()

# Release notes v4.3

1. **Query.selectArchived(table, where, offset=0)** has a new optional **offset** param and returns only Query.MAX_ARCHIVE_COUNT records each time
2. **Query.MAX_ARCHIVE_COUNT** property

How to use the new offset and pagination for Query.selectArchived();
```
var where = ""; 
JSONObject[] forms;
int offset = 0;
do {
   forms = query.selectArchived(Form.TABLE, where, offset);
   offset += forms.Length;
   Console.WriteLine("record count:"  + forms.Length + " offset: " + offset);
} while (forms.Length == Query.MAX_ARCHIVE_COUNT)
```

# Release notes v4.2

1. **Query.downloadArchiveFile()** has been removed, please use Query.downloadFile()
2. **Query.selectSinceLastCall()** has been removed, please use Query.selectSince()
3. **Query.count()** has been removed, please use Query.select().length
4. **Query.enableSyncWhere** property has been removed

