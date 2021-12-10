## Get data

To get a data from mysql table, using this class as a example:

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

to get a data with id just use Get() method:

```java
	User user = new User();
	user.Get('88e5bccd-0b36-47bd-ad21-3c41efce899e');
```

Get() will get the data with this id into Mysql table and return a `boolean`, if is `true` is successful getted and if is `false` was a error.

<br/>

## Verify data

to verify if can get the data use:

```java
	User user = new User();
	user.Get('88e5bccd-0b36-47bd-ad21-3c41efce899e');
	if(user.userUuid == null){
		// was no data
	}else{
		// was data
	}
```

if don't have data the columns will be null
