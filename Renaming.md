Episode numbers change frequently in the real world:
* wrong number when creating the episode
* podcaster changed the episode order
* number not known while shownoting

### `Document.name`
* auto-generated 
* e.g. `wrint-20130511a`
* primary-key, not changeable

### `Episode.number`
* changeable
* e.g. `232`

### Resulting URLs
* `/doc/wrint-20130511a`, directly to the document
* `/wrint/232`, **internal** redirect to the document
