<a name="Client"></a>
Updated as of sankaku-client version 2.0.0.

## Client
Sankaku-api client

**Kind**: global class

* [Client](#Client)
    * [new Client([extra_headers])](#new_Client_new)
    * [.login(account)](#Client+login) ⇒ <code>Promise.&lt;void&gt;</code>
    * [.logout()](#Client+logout) ⇒ <code>Promise.&lt;void&gt;</code>
    * [.isLoggedIn()](#Client+isLoggedIn) ⇒ <code>boolean</code>
    * [.getUserInfo([config])](#Client+getUserInfo) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.setUserInfo(change)](#Client+setUserInfo) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getNotificationSettings()](#Client+getNotificationSettings) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.setNotificationSettings(change)](#Client+setNotificationSettings) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.searchSubmissions(config)](#Client+searchSubmissions) ⇒ <code>Promise.&lt;Array.&lt;{meta: object, data: Array.&lt;object&gt;}&gt;&gt;</code>
    * [.searchBooks(config)](#Client+searchBooks) ⇒ <code>Promise.&lt;Array.&lt;{meta: object, data: Array.&lt;object&gt;}&gt;&gt;</code>
    * [.getSubmission(id)](#Client+getSubmission) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getBook(id)](#Client+getBook) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getComments(config)](#Client+getComments) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.getDMs([config])](#Client+getDMs) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.sendDM(config)](#Client+sendDM) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.scoreComment(config)](#Client+scoreComment) ⇒ <code>Promise.&lt;object&gt;</code>
    * [.like(config)](#Client+like) ⇒ <code>Promise.&lt;{success: boolean, post\_id: number, favorited\_users: string, score: number}&gt;</code>
    * [.vote(config)](#Client+vote) ⇒ <code>Promise.&lt;{success: boolean, post\_id: number, vote\_count: number, score: number}&gt;</code>

<a name="new_Client_new"></a>

### new Client([extra_headers])

| Param | Type | Description |
| --- | --- | --- |
| [extra_headers] | <code>object</code> | Headers added to every request. |

**Example**
```js
const client = new Client({header1: 'header1_info', header2: 'header2_info'});
```
<a name="Client+login"></a>

### client.login(account) ⇒ <code>Promise.&lt;void&gt;</code>
⚠ If the credentials are changed, some functions may stop working and you will have to logout().>

**Kind**: instance method of [<code>Client</code>](#Client)
**Throws**:

- <code>Error</code> Will throw an error if the login/password combination is invalid or for generic network issues.


| Param | Type | Description |
| --- | --- | --- |
| account | <code>object</code> | Account you want to login |
| account.login | <code>string</code> | Email or username |
| account.password | <code>string</code> | Plain password |

**Example**
```js
 .catch(e => console.log(e)); // Invalid login and password combination
```
<a name="Client+logout"></a>

### client.logout() ⇒ <code>Promise.&lt;void&gt;</code>
It calls the api logout endpoint and deletes the saved account data.

**Kind**: instance method of [<code>Client</code>](#Client)
**Throws**:

- <code>Error</code> WIll throw an error for generic network issues or if the logout api call fails (the latter can be usually ignored safely).

<a name="Client+isLoggedIn"></a>

### client.isLoggedIn() ⇒ <code>boolean</code>
Returns whether the Client is logged in or not.

**Kind**: instance method of [<code>Client</code>](#Client)
**Returns**: <code>boolean</code> - Log-in status
<a name="Client+getUserInfo"></a>

### client.getUserInfo([config]) ⇒ <code>Promise.&lt;object&gt;</code>
Get user info fetching latest data from api, either by id or name.

**Kind**: instance method of [<code>Client</code>](#Client)
**Returns**: <code>Promise.&lt;object&gt;</code> - Object with user info
**Throws**:

- <code>Error</code> Will throw error if not logged in AND no id/name is specified, or for generic network issues.


| Param | Type | Description |
| --- | --- | --- |
| [config] | <code>object</code> | The request config. |
| [config.id] | <code>number</code> | The id of the user you want to get info about. |
| [config.name] | <code>string</code> | The name of the user you want to get info about. |

**Example**
```js
 .then(r => console.log(r));account
```
**Example**
```js
 .then(r => console.log(r));mith'})ith'
```
<a name="Client+setUserInfo"></a>

### client.setUserInfo(change) ⇒ <code>Promise.&lt;object&gt;</code>
Edit user info/general settings.

**Kind**: instance method of [<code>Client</code>](#Client)
**Returns**: <code>Promise.&lt;object&gt;</code> - Object with success property set to true or false.
**Throws**:

- <code>Error</code> Will throw error if not logged in or for generic network issues.


| Param | Type | Description |
| --- | --- | --- |
| change | <code>object</code> | The object with the change you want to want. |

**Example**
```js
client.setUserInfo({receive_dmails: false})
```
<a name="Client+getNotificationSettings"></a>

### client.getNotificationSettings() ⇒ <code>Promise.&lt;object&gt;</code>
Get user settings fetching latest data from api

**Kind**: instance method of [<code>Client</code>](#Client)
**Returns**: <code>Promise.&lt;object&gt;</code> - Object with user info
**Throws**:

- <code>Error</code> Will throw error if not logged in or for generic network issues.

**Example**
```js
 .then(r => console.log(r));
```
<a name="Client+setNotificationSettings"></a>

### client.setNotificationSettings(change) ⇒ <code>Promise.&lt;object&gt;</code>
Edit notifications settings.

**Kind**: instance method of [<code>Client</code>](#Client)
**Returns**: <code>Promise.&lt;object&gt;</code> - Object with success property set to true or false.
**Throws**:

- <code>Error</code> Will throw error if not logged in or for generic network issues.


| Param | Type | Description |
| --- | --- | --- |
| change | <code>object</code> | The object with the change you want to make. |

**Example**
```js
client.setNotificationSettings({category_id: 1, is_email: true, is_push: true})push
```
<a name="Client+searchSubmissions"></a>

### client.searchSubmissions(config) ⇒ <code>Promise.&lt;Array.&lt;{meta: object, data: Array.&lt;object&gt;}&gt;&gt;</code>
It can fail with an error 408 if the search time is exceeded.logged in.<br> you are logged in.<br>

**Kind**: instance method of [<code>Client</code>](#Client)
**Returns**: <code>Promise.&lt;Array.&lt;{meta: object, data: Array.&lt;object&gt;}&gt;&gt;</code> - Array containing the meta and data part, the latter with submissions as objects.
**Throws**:

- <code>Error</code> Will throw an error not logged in, the search time is exceeded or for generic network issues.

**Todo**

- [ ] Add personalized recommended parameter


| Param | Type | Description |
| --- | --- | --- |
| config | <code>object</code> | The request config |
| [config.order_by] | <code>&#x27;popularity&#x27;</code> \| <code>&#x27;date&#x27;</code> \| <code>&#x27;quality&#x27;</code> \| <code>&#x27;random&#x27;</code> \| <code>&#x27;recently\_favorited&#x27;</code> \| <code>&#x27;recently\_voted&#x27;</code> | Sort order. |
| [config.limit] | <code>number</code> | Number of submissions wanted at once. Maximum is 100. |
| [config.next] | <code>string</code> | The metadata used to scroll through the submission. If set, it will return the next 'page' of a request. |
| [config.prev] | <code>string</code> | The metadata used to scroll through the submission. If set, it will return the previous 'page' of a request. |
| [config.rating] | <code>object</code> | Nudity rating filters. |
| [config.rating.g] | <code>boolean</code> | Everyone. |
| [config.rating.r15] | <code>boolean</code> | Younger teenagers. |
| [config.rating.r18] | <code>boolean</code> | Adults. |
| [config.date] | <code>Date</code> \| <code>Array.&lt;Date&gt;</code> | Specify the search day or the search interval in an array. |
| [config.hide_posts_in_books] | <code>&#x27;never&#x27;</code> \| <code>&#x27;always&#x27;</code> \| <code>&#x27;in-larger-tags&#x27;</code> | Hide book pages grouped into books |
| [config.threshold] | <code>number</code> | Filters away everything under the threshold. Ranges from one to five. |
| [config.size] | <code>&#x27;any&#x27;</code> \| <code>&#x27;large&#x27;</code> \| <code>&#x27;huge&#x27;</code> \| <code>&#x27;long&#x27;</code> \| <code>&#x27;wallpaper&#x27;</code> \| <code>&#x27;16:9&#x27;</code> \| <code>&#x27;4:3&#x27;</code> \| <code>&#x27;3:2&#x27;</code> \| <code>&#x27;1:1&#x27;</code> | Size of the media. |
| [config.file_type] | <code>&#x27;any&#x27;</code> \| <code>&#x27;video&#x27;</code> \| <code>&#x27;gif&#x27;</code> | Type of the media. |
| [config.recommended_for] | <code>string</code> | Show media recommended for username. |
| [config.favorited_by] | <code>string</code> | Show media favorited by username. |
| [config.voted_by] | <code>string</code> | Show media voted by username. |
| [config.uploaded_by] | <code>string</code> | Show media uploaded by username. |
| [config.tags] | <code>Array.&lt;string&gt;</code> | Tags following the format <code>'yuri','-yaoi'</code> |

**Example**
```js
client.searchSubmissions({limit: 1, order_by: 'random'})
```
**Example**
```js
client.searchSubmissions({order_by: 'random', rating: {g: false, r15: false, r18: true}, tags: ['yuri', '-yaoi']})
```
**Example**
```js
client.searchSubmissions({tags: ['-video']})
```
**Example**
```js
console.log(r1 === r3); // trueubmissions({ prev: r2.meta.prev, tags: ['yuri'] }); // Page 2 -> Page 1
```
**Example**
```js
// Would probably return code 408 without premium 1), new Date(2020, 1, 30)] });
```
<a name="Client+searchBooks"></a>

### client.searchBooks(config) ⇒ <code>Promise.&lt;Array.&lt;{meta: object, data: Array.&lt;object&gt;}&gt;&gt;</code>
⚠ The "Search by article title" filter is not implemented because as of 31/03/2021 it is broken (tested with a free account only).<br>

**Kind**: instance method of [<code>Client</code>](#Client)
**Returns**: <code>Promise.&lt;Array.&lt;{meta: object, data: Array.&lt;object&gt;}&gt;&gt;</code> - Array containing the meta and data part, the latter with books as objects.
**Throws**:

- <code>Error</code> Will throw an error not logged in or for generic network issues.


| Param | Type | Description |
| --- | --- | --- |
| config | <code>object</code> | The request config |
| [config.order_by] | <code>&#x27;popularity&#x27;</code> \| <code>&#x27;date&#x27;</code> \| <code>&#x27;quality&#x27;</code> \| <code>&#x27;random&#x27;</code> \| <code>&#x27;recently\_favorited&#x27;</code> \| <code>&#x27;recently\_voted&#x27;</code> | Sort order |
| [config.limit] | <code>number</code> | Number of submissions wanted. |
| [config.next] | <code>string</code> | The metadata used to scroll through the submission. If set, it will return the next 'page' of a request. |
| [config.prev] | <code>string</code> | The metadata used to scroll through the submission. If set, it will return the previous 'page' of a request. |
| [config.rating] | <code>object</code> | Nudity rating filters. |
| [config.rating.g] | <code>boolean</code> | Everyone. |
| [config.rating.r15] | <code>boolean</code> | Younger teenagers. |
| [config.rating.r18] | <code>boolean</code> | Adults. |
| [config.favorited_by] | <code>string</code> | Show media favorited by username. |
| [config.voted_by] | <code>string</code> | Show media voted by username. |
| [config.show_empty] | <code>boolean</code> | Show books with no posts. |
| [config.tags] | <code>Array.&lt;string&gt;</code> | Tags following the format <code>'yuri','-yaoi'</code> |

**Example**
```js
 .then(r => console.log(r.data))andom'})
```
<a name="Client+getSubmission"></a>

### client.getSubmission(id) ⇒ <code>Promise.&lt;object&gt;</code>
If logged it, it will also return the user_vote, and is_favorited.

**Kind**: instance method of [<code>Client</code>](#Client)
**Returns**: <code>Promise.&lt;object&gt;</code> - Submission object

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | id of the submission |

**Example**
```js
 .then(r => console.log(r));8)
```
<a name="Client+getBook"></a>

### client.getBook(id) ⇒ <code>Promise.&lt;object&gt;</code>
If logged it, it will also return the user_vote, and is_favorited.

**Kind**: instance method of [<code>Client</code>](#Client)
**Returns**: <code>Promise.&lt;object&gt;</code> - Book object
**Throws**:

- <code>Error</code> Throws error for generic network issues, or if a book with the id doesn't exist.


| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | id of the book |

**Example**
```js
 .then(r => console.log(r));
```
<a name="Client+getComments"></a>

### client.getComments(config) ⇒ <code>Promise.&lt;object&gt;</code>
Get comments of a post/submission

**Kind**: instance method of [<code>Client</code>](#Client)
**Returns**: <code>Promise.&lt;object&gt;</code> - Object with all the returned data.
**Throws**:

- <code>Error</code> Throws error for generic network issues, or if the submission is premium and client isn't logged in with a premium account


| Param | Type | Description |
| --- | --- | --- |
| config | <code>object</code> | The request config |
| [config.type] | <code>&#x27;books&#x27;</code> \| <code>&#x27;posts&#x27;</code> | Whether you want to get comments for a book or a submission |
| [config.limit] | <code>number</code> | Number of comments wanted. |
| [config.page] | <code>number</code> | Page number |
| config.id | <code>number</code> | id of the book/submission |

<a name="Client+getDMs"></a>

### client.getDMs([config]) ⇒ <code>Promise.&lt;object&gt;</code>
Get private messages

**Kind**: instance method of [<code>Client</code>](#Client)
**Returns**: <code>Promise.&lt;object&gt;</code> - Object with all the returned data.
**Throws**:

- <code>Error</code> Throws error if not logged in and for generic network issues.


| Param | Type | Description |
| --- | --- | --- |
| [config] | <code>object</code> | The request config |
| [config.limit] | <code>number</code> | Number of private messages wanted. |
| [config.page] | <code>number</code> | Page number |

<a name="Client+sendDM"></a>

### client.sendDM(config) ⇒ <code>Promise.&lt;object&gt;</code>
Send DM to user with id.

**Kind**: instance method of [<code>Client</code>](#Client)
**Returns**: <code>Promise.&lt;object&gt;</code> - Object with returned data  
**Throws**:

- <code>Error</code> Throws error if not logged in, for generic network issues, in case of invalid request data or if you try to send a message to yourself.


| Param | Type | Description |
| --- | --- | --- |
| config | <code>object</code> | The request config |
| config.id | <code>number</code> | id of the user |
| config.title | <code>string</code> | The title of the DM |
| config.body | <code>string</code> | The body of the DM |

**Example**
```js
await client.sendDM({ id: user.id, title: 'test', body: 'test' });
```
<a name="Client+scoreComment"></a>

### client.scoreComment(config) ⇒ <code>Promise.&lt;object&gt;</code>
Upvote or downvote comment

**Kind**: instance method of [<code>Client</code>](#Client)
**Returns**: <code>Promise.&lt;object&gt;</code> - Object with all the returned data.

| Param | Type | Description |
| --- | --- | --- |
| config | <code>object</code> | The request config |
| config.id | <code>number</code> | id of the comment |
| config.score | <code>&#x27;minus&#x27;</code> \| <code>&#x27;plus&#x27;</code> | Whether you want to upvote (plus) or downvote (minus) |

**Example**
```js
client.scoreComment({ id: 111319, score: 'plus' });
```
<a name="Client+like"></a>

### client.like(config) ⇒ <code>Promise.&lt;{success: boolean, post\_id: number, favorited\_users: string, score: number}&gt;</code>
Add like to a book or post.

**Kind**: instance method of [<code>Client</code>](#Client)
**Returns**: <code>Promise.&lt;{success: boolean, post\_id: number, favorited\_users: string, score: number}&gt;</code> - - Object with all the returned data.
**Throws**:

- <code>Error</code> Will throw an error not logged in or for generic network issues.


| Param | Type | Description |
| --- | --- | --- |
| config | <code>object</code> | The request config |
| [config.type] | <code>&#x27;books&#x27;</code> \| <code>&#x27;posts&#x27;</code> | Whether you want to like a book or a submission |
| config.id | <code>number</code> | id of the post/submission |
| [config.remove] | <code>boolean</code> | If you want to remove the like instead of adding it, set this to true. |

**Example**
```js
 //  { success: true, post_id: 24838772, favorited_users: '', score: 40 }
```
<a name="Client+vote"></a>

### client.vote(config) ⇒ <code>Promise.&lt;{success: boolean, post\_id: number, vote\_count: number, score: number}&gt;</code>
Add, edit or remove vote to a book or post.

**Kind**: instance method of [<code>Client</code>](#Client)
**Returns**: <code>Promise.&lt;{success: boolean, post\_id: number, vote\_count: number, score: number}&gt;</code> - Object with all the returned data.
**Throws**:

- <code>Error</code> Will throw an error not logged in or for generic network issues.


| Param | Type | Description |
| --- | --- | --- |
| config | <code>object</code> | The request config |
| [config.type] | <code>&#x27;books&#x27;</code> \| <code>&#x27;posts&#x27;</code> | Whether you want to like a book or a submission |
| config.id | <code>number</code> | id of the post/submission |
| config.score | <code>number</code> | Score to give. Goes from one to five. Give zero to remove the vote. |

**Example**
```js
 // { "success":true, "post_id":24835970, "vote_count":2, "score":10 }
```