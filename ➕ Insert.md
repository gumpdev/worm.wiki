To insert into a table, using this class as a example:

```java
	public class User extends WormTable {
		@WormField(sqlType = "VARCHAR", length = 36, idColumn = true)
		String userUuid;
		@WormField(sqlType = "VARCHAR", length = 50)
		String name;
		@WormField(sqlType = "VARCHAR", length = 50, nullable = true, defaultValue = "NULL")
		String email;

		public User(){}
		public User(String userUuid, String name, String email){
			this.userUuid = userUuid;
			this.name = name;
			this.email = email;
		}
	}
```

to insert just use Insert() method:

```java
	User user = new User(UUID.randomUUID().toString(), "Gump", "contact@gump.dev");
	user.Insert();
```

Insert() will insert the class data into Mysql table and return a `boolean`, if is `true` is successful inserted and if is `false` was a error.
