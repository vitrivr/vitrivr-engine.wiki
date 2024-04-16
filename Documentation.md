# Introduction

## Structure

# Setup

## Ingest

## Query

# Pipeline

## Segmenters

### PassThroughSegmenter

The `PassThroughSegmenter

```json
"pass": {
   "type": "SEGMENTER",
   "factory": "PassThroughSegmenter"
}
```


### FixedDurationSegmenter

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

