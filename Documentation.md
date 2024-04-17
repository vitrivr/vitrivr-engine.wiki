# Introduction

## Structure

# Setup

## Ingest

## Query

# Pipeline Components

## Enumerator

## Decoder

## Segmenter

```mermaid
flowchart LR
 p[ ] --Retrievable--> Segmenter --Retrievable--> s[ ]
 style p fill:#0000,stroke:#0000,stroke-width:0px
 style s fill:#0000,stroke:#0000,stroke-width:0px
```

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
 p[ ]  --> n["`**FixedDurationSegmenter**
       _duration_
       _lookAheadTime_
`"] --> s[ ]
 style p fill:#0000,stroke:#0000,stroke-width:0px
 style s fill:#0000,stroke:#0000,stroke-width:0px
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
 p[ ] --Retrievable--> Aggregator --Retrievable--> s[ ]
 style p fill:#0000,stroke:#0000,stroke-width:0px
 style s fill:#0000,stroke:#0000,stroke-width:0px
```

The 'AllContentAggregator'


```json
"allContent": {
   "type": "AGGREGATOR",
   "factory": "AllContentAggregator"
}
```

## Extractor

## Exporter



