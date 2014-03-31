### Outgoing Queues

#### `DOCUMENT_NEW`
A document which is linked to an episode has been created. This is not issued for internal documents which have no connection to an episode.

##### Data
```javascript
{
  "document.name": "",
  "episode.id": 0
}
```

#### `DOCUMENT_CHATMESSAGE` (partly private)
A new chatmessage on a document which is **readable** by the public.

##### Data
A `ChatMessage` from [data-model](data-model).

#### `PUBLICATION_NEW`
#### `PUBLICATION_REQUESTED`
#### `EPISODE_NUMBER_CHANGED`
#### `EPISODE_ADDED`
#### `PODCAST_ADDED`
#### `USER_NEW` (private)
#### `USER_UPDATED` (private)

### Incomming Queues

#### `DOCUMENT_CHATMESSAGE`
