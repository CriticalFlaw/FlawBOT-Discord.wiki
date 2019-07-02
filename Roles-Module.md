## Group: Roles
<details><summary>color</summary>
<p>

* **Description**: Set the role color
* **Aliases**: clr
* **Parameters**: HEX color code to set for the role. Server role to recolor.

```
.roles color #F2A92B
```

</p>
</details>

<details><summary>create</summary>
<p>

* **Description**: Create a server role
* **Aliases**: new
* **Parameters**: New role name

```
.roles create admin
```

</p>
</details>

<details><summary>delete</summary>
<p>

* **Description**: Delete a server role
* **Aliases**: remove
* **Parameters**: Server role to delete

```
.roles delete admin
```

</p>
</details>

<details><summary>info</summary>
<p>

* **Description**: Retrieve role information
* **Aliases**: i
* **Parameters**: Server role information to retrieve

```
.roles info admin
```

</p>
</details>

<details><summary>inrole</summary>
<p>

* **Description**: Retrieve a list of users in a given role
* **Aliases**: None
* **Parameters**: Server role

```
.roles inrole admin
```

</p>
</details>

<details><summary>mention</summary>
<p>

* **Description**: Toggle whether this role can be mentioned by others
* **Aliases**: None
* **Parameters**: Server role to toggle

```
.roles mentionadmin
```

</p>
</details>

<details><summary>revoke</summary>
<p>

* **Description**: Remove a role from server user
* **Aliases**: None
* **Parameters**: Server user to get revoked. Server role to revoke from user

```
.roles revoke @CriticalFlaw admin
```

</p>
</details>

<details><summary>revokeall</summary>
<p>

* **Description**: Remove all role from server user
* **Aliases**: None
* **Parameters**: Server user to get revoked

```
.roles revokeall @CriticalFlaw
```

</p>
</details>

<details><summary>setrole</summary>
<p>

* **Description**: Assign a role to server user
* **Aliases**: addrole, sr
* **Parameters**: Server user to get role assigned. Server role to assign to the user

```
.roles setrole @CriticalFlaw admin
```

</p>
</details>

<details><summary>show</summary>
<p>

* **Description**: Toggle whether this role is seen or not
* **Aliases**: display, hide
* **Parameters**: Server role to toggle

```
.roles show admin
```

</p>
</details>