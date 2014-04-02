For each episode from source

```javascript
foreach(episode e) {
  if(db.episodes.hasSourceId(e.id, "sourceName")) {
    var ee = db.episodes.bySourceId(e.id, "sourceName");

    if(ee.deleted) continue;
    else update(ee, e);
  } else {
    add(e);
  }
}

function update (oldEpisode, newEpisode) {
  foreach(attribute a in newEpisode) {
    if(oldEpisode.changedFields.contains(a))
      continue;
    oldEpisode[a] = newEpisode[a];
  }
}

function add (e) {
  var ee = new Episode();
  // add attributes like date, type,...
  ee.source = "sourceName";
  ee.sourceID = e.id;
}
```
