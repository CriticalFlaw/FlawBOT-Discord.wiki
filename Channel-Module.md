## Group: Channel
<details><summary>category</summary>
<p>

* **Description**: Create a new channel category
* **Aliases**: createcategory, newcategory, ct
* **Parameters**: New category name

```
.channel category Welcome
```

</p>
</details>

<details><summary>clean</summary>
<p>

* **Description**: Remove channel messages
* **Aliases**: clear
* **Parameters**: Number of message to remove from the current channel

```
.channel clean 10
```

</p>
</details>

<details><summary>delete</summary>
<p>

* **Description**: Delete a channel. If a channel isn't specified, the current one will be deleted
* **Aliases**: remove
* **Parameters**: Channel to delete

```
.channel delete #text
```

</p>
</details>

<details><summary>info</summary>
<p>

* **Description**: Print channel information. If a channel isn't specified, the current one will be used
* **Aliases**: i
* **Parameters**: Channel to retrieve information from

```
.channel info #text
```

</p>
</details>

<details><summary>purge</summary>
<p>

* **Description**: Remove server user's channel messages
* **Aliases**: None
* **Parameters**: Server user whose messages will be purged. Number of messages to purge.

```
.channel purge @CriticalFlaw 10
```

</p>
</details>

<details><summary>rename</summary>
<p>

* **Description**: Rename a channel. If a channel isn't specified, the current one will be used
* **Aliases**: setname
* **Parameters**: Channel to rename. New channel name.

```
.channel rename #text newtext
```

</p>
</details>

<details><summary>text</summary>
<p>

* **Description**: Create a new text channel
* **Aliases**: createtext, newtext, ctc
* **Parameters**: New text channel name

```
.channel text texts
```

</p>
</details>

<details><summary>topic</summary>
<p>

* **Description**: Set current channel's topic
* **Aliases**: settopic, st
* **Parameters**: New channel topic

```
.channel topic Watermelon picking
```

</p>
</details>

<details><summary>voice</summary>
<p>

* **Description**: Create a new voice channel
* **Aliases**: createvoice, newvoice, cvc
* **Parameters**: New voice channel name

```
.channel voice voices
```

</p>
</details>