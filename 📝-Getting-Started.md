# Getting started

To get started we need to start Worm and declare your connection, use in main class:

```java
  public static void main(String[] args) {
			String host = "localhost";
			int port = 3306;
			String database = "worm_database";
			String user = "root";
			String password = "";

      WormConnection connection = new WormConnection(host, port, database, user, password);
      WormConnector.init(connection);
  }
}
```

<br/>

# Limitations

Worm has one limitation, when you create a `WormTable` and alter the columns the worm can't automatic update the mysql table, we recomend you drop the table in mysql then create `WormTable`
