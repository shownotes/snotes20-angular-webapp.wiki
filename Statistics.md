# Building statistics for shownot.es

## Ideas based on d3.js as visualization library 

### REST-API (@drake81)
Found under https://github.com/shownotes/snotes20-restapi/wiki/Statistics (depends on JSON data)

### Interactive TimeLine-Barplot for episodes and podcasts (@felipedsp)

* Should be implemented in
  1. https://shownot.es/archive/
  1. https://shownot.es/lk/

* Possible charts
  1. https://square.github.io/crossfilter/
  1. http://bl.ocks.org/mbostock/4062085
  1. http://bl.ocks.org/mbostock/3943967

* Problems
  1. We don't have a date for non live episodes. only for live podcasts discovered over hoersuppe API

### Required JSON for graph
```json
{
"foo":"bar"
}
```

### Possible problems

* All episodes have a created_date but not a date
  * Assume that date is date where the episode was live
  * maybe we should use episodes numbers not dates as X on the graph


### Similarity of podcasts and episodes (@bratwurscht)

* Should be implemented in
  1. https://shownot.es/statistics/
  1. https://shownot.es/statistics/podcasts/episodes

* Possible charts
  1. http://bl.ocks.org/mbostock/4062045
  
### Required JSON for graph
```json
{
"foo":"bar"
}
```

### Wordclouds beside search (@bratwurscht)

* Should be implemented in
  1. https://shownot.es/archive/search/?q=foo 

* Possible charts
 * **(before search)**
    1. https://www.jasondavies.com/wordcloud/#%2F%2Fwww.jasondavies.com%2Fwordcloud%2Fabout%2F
  * **(after search)**
    1. http://bl.ocks.org/mbostock/4060954 
    1. http://bl.ocks.org/WillTurman/4631136


  
### Required JSON for graph
```json
{
"foo":"bar"
}
```