# Introduction

## Structure


# Setup

## Content Factories
### CachedContentFactory

```json
  "context": {
    ...
    "contentFactory": "CachedContentFactory",
    "local": {
      ...
      "content": {
        "path": "D:/ptt/cache"
      },
      ...
   },
```

## Ingest

## Query

# Pipeline Components

## Control Flow

### Broadcast

$$
\begin{align}
p: & \ Predecessor\\
s_i: & \ Successor\\
r: & \ Retrievable
\end{align}
$$
```mermaid
%%{
  init: {
    'theme': 'base',
    'themeVariables': {
      'primaryColor': '#2D373C',
      'primaryTextColor': '#D2EBE9',
      'primaryBorderColor': '#A5D7D2',
      'lineColor': '#D20537',
      'secondaryColor': '#2D373C',
      'edgeLabelBackground': '#000'
    }
  }
}%%
flowchart LR

direction LR
 p[p] -->|r| o[Broadcaster] -->|r| s1[$s_1$]
 o -->|r| s2[...]
 o -->|r| s3[$s_i$]

```


### Case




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



