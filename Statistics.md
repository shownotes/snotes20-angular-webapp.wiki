# Building statistics for shownot.es

## Ideas based on d3.js as visualization library 

### REST-API (@drake81)
Found under https://github.com/shownotes/snotes20-restapi/wiki/Statistics (depends on JSON data)

### Interactive TimeLine-Plot for episodes and podcasts (@felipedsp)

* Should be implemented in
  1. https://shownot.es/archive/
  1. https://shownot.es/lk/

* Possible graphs
  1. https://square.github.io/crossfilter/
  1. http://bl.ocks.org/mbostock/4062085
  1. http://bl.ocks.org/mbostock/3943967

#### Required JSON for graph
```json
{
"foo":"bar"
}
```

#### Possible problems

* All episodes have a created_date but not a date
  * Date is the date where the episode was live (discovered by hoersuppe API)
  * Maybe we should use episodes numbers not dates as X on the graph

### Similarity of Podcasts and Episodes (@bratwurscht)

* Should be implemented in
  1. https://shownot.es/statistics/
  1. https://shownot.es/statistics/podcasts/episodes

* Possible graphs
  1. http://bl.ocks.org/mbostock/4062045
  
#### Required JSON for graph
```json
{
"foo":"bar"
}
```

### Wordclouds beside search (@bratwurscht)

* Should be implemented in
  1. https://shownot.es/archive/search/?q=foo 

* Possible graphs
 * **(before search)**
    1. https://www.jasondavies.com/wordcloud/#%2F%2Fwww.jasondavies.com%2Fwordcloud%2Fabout%2F
  * **(after search)**
    1. http://bl.ocks.org/mbostock/4060954 
    1. http://bl.ocks.org/WillTurman/4631136
  
#### Required JSON for graph
```json
{
"foo":"bar"
}
```