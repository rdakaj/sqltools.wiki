# Defining object

We are going to create a class in Java that has the attributes of the object we are trying to represent in the MySQL Table. We are then going to use annotations to mark these objects

_**Example**_

`@SQLTable("web-user-table") `<br>
`public class WebUser {`<br>
    &emsp;`@SQLColumn(value = "column", searchable = true) public String username;`<br>
    &emsp;`@SQLColumn("password") public String password;`<br>
    &emsp;`@SQLColumn("id") public String id;`<br>
    &emsp;`@SQLColumn("token") public String token;`<br>
<br>
    &emsp;`public WebUser(String username, String password, String id, String token){`<br>
        &emsp;&emsp;`this.username = username;`<br>
        &emsp;&emsp;`this.password = password;`<br>
        &emsp;&emsp;`this.id = id;`<br>
        &emsp;&emsp;`this.token = token;`<br>
    &emsp;`}`<br>
`}`<br>

The SQLColumn that has the "searchable" value set to true will be the value that is searched for by default in the SQL Table