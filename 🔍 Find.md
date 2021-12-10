## Find data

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

to get a data with where just use Find() method:

```java
	User user = new User();
	user.Find('name = "Gump"');
```

Find() will get the data with this where into Mysql table and return a `boolean`, if is `true` is successful finded and if is `false` was a error.

<br/>

## Verify data

to verify if can get the data use:

```java
	User user = new User();
	user.Find('name = "Gump"');
	if(user.userUuid == null){
		// was no data
	}else{
		// was data
	}
```

if don't have data the columns will be null

<br/>

## Find more than one data

with you wanna get more than one data you can use Next():

```java
	User user = new User();
	user.Find('name like "G%"');
	do{
		sout(user.name);
	}while(user.Next())
```
