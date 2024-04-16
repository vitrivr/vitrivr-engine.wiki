# Introduction

## Structure

# Setup

## Ingest

## Query

# Pipeline

## Segmenters

### PassThroughSegmenter

The `PassThroughSegmenter`

```json
"pass": {
   "type": "SEGMENTER",
   "factory": "PassThroughSegmenter"
}
```


### FixedDurationSegmenter

The `FixedDurationSegmenter`

```mermaid
flowchart LR
 p  --> FixedDurationSegmenter --> s
```

```json
"seg": {
   "type": "SEGMENTER",
   "factory": "FixedDurationSegmenter",
   "parameters": {
      "duration": "10",
      "lookAheadTime": "1"
   }
}
```

## Aggregator

```mermaid
flowchart LR
 p --Retrievable--> Aggregator --Retrievable--> s
```

The 'AllContentAggregator'


```json
"allContent": {
   "type": "AGGREGATOR",
   "factory": "AllContentAggregator"
}
```

