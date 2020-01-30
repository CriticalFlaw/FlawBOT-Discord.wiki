## Group: Emoji

<details><summary>add</summary>
<p>

* **Description**: Add a new server emoji through URL or as an attachment
* **Aliases**: addnew, create
* **Parameters**: Name for the emoji, Image URL

```
.emoji add homer [Image URL]
```

</p>
</details>

<details><summary>delete</summary>
<p>

* **Description**: Remove an existing server emoji. Note: Bots can only delete emojis they created.
* **Aliases**: remove, rm, del
* **Parameters**: Server emoji to delete

```
.emoji delete :homer:
```

</p>
</details>

<details><summary>modify</summary>
<p>

* **Description**: Edit the name of an existing server emoji.
* **Aliases**: e, edit, rename
* **Parameters**: Emoji to rename, New name

```
.emoji rename :homer: homey
```

</p>
</details>

<details><summary>info</summary>
<p>

* **Description**: Retrieve server emoji information
* **Aliases**: i
* **Parameters**: Server emoji information to retrieve

```
.emoji info :homer:
```

</p>
</details>

<details><summary>list</summary>
<p>

* **Description**: Retrieve list of server emojis
* **Aliases**: print, l, ls, all
* **Parameters**: None

```
.emoji list
```

</p>
</details>