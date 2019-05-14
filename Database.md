This a huge part contains 4 classs, so i only write how to use it.

## Connect to database
```Java
Database db = new MySQLCore(host,user,pass,database,port,max_connections,useSSL);
// Or use SQLite
Database db = new SQLiteCore(dbFile);
```

## Check connection type
```Java
if(db instanceof MySQLCore){
//MYSQL
}else if(db instanceof SQLiteCore){
//SQLITE
}else{
//We don't what it is, maybe is a null.
}
```

## Run SQL
```Java
db.execute(sql);
```

## PreparedStatement
```Java
PreparedStatement ps = db.getConnection().prepareStatement(sql);
...
```