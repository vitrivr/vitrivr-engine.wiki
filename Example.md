This is a full-scale example on how to use vitrivr-engine to index a collection of images and videos and serves as a starting point for advanced users of vitrivr-engine.
Previous knowledge about multimedia retrieval and vitrivr-engine are beneficial, however the aim of this example is such that even novices can use vitrivr-engine only with this tutorial.

# Goals

This is a tutorial / example on how to use vitrivr-engine for _users_, e.g. people with a multimedia collection aiming on indexing it.
There are three goals of this tutorial:

1. A quick reference for vitrivr-engine ingestion and retrieval
2. Thoughts and design choices for schema, ingestion and retrieval
3. Real-world example, in contrast to other documentation in this wiki, which is more abstract

# Why vitrivr-engine

Having a multimedia collection, (videos and images for the sake of this tutorial) is great, however the means to explore / search within (large) collections are still rather limited. With vitrivr-engine, a general purpose content-based multimedia retrieval engine, ingestion (i.e. analysing the _content_ and storing this information for efficient use) and retrieval (i.e. using the previously gathered information to find items of the collection) may improve the understanding / usability of the collection.

# Prerequisites

Not a requirement, however reading and following the [Getting Started guide](Getting-Started) is beneficial.
Additionally, reading the introduction of the [Documentation](Documentation) wiki page is also helpful.

Technical requirements are as follows:

* JDK 21 or higher, e.g. [OpenJDK](https://openjdk.org/)
* [CottontailDB](https://github.com/vitrivr/cottontaildb) at least [v0.16.5](https://github.com/vitrivr/cottontaildb/releases/tag/0.16.5)
* The [example collection](https://download.dbis.unibas.ch/vitrivr/example-collection.tar.gz) consisting of CC-0 videos and images. This is arguably a small collection and a real-world multimedia collection would be significantly larger.

## Setup

In case no [release](https://github.com/vitrivr/vitrivr-engine/releases) exists, then _building_ vitrivr-engine is required.

1. Start [CottontailDB](https://github.com/vitrivr/cottontaildb?tab=readme-ov-file#building-and-starting-cottontail-db) on the default port `1865`
2. Build vitrivr-engine (from the root of the [repository](https://github.com/vitrivr/vitrivr-engine)):
Unix:
```sh
./gradlew distZip
```
Windows:
```ps
.\gradlew.bat distZip
```
3. Unzip the distribution, e.g. `unzip -d ../instance/ vitrivr-engine-module-server/build/distribution/vitrivr-engine-server-0.0.1-SNAPSHOT.zip`
4. Prepare the media data into a folder called `example/media`

By now, you should have the following folder structure:
```
+ vitrivr-engine/
|
+ instance/
  |
  + vitrivr-engine-server-0.0.1-SNAPSHOT/
    |
    + bin/
    |
    + lib/
+ example/
  |
  + media/
    |
    + images/
    |
    + videos/
    |
    - README.md
|
+ cottontaildb/
```

The `cottontaildb` folder is optional and might contain either the DBMS or the repository. We will not delve deeper into the cottontail setup.
In the

# The Schema

Since we have images and videos with a rather diverse set of styles, we aim on extracting as much content-based information as possible.
Therefore, we set the schema accordingly:

```json

```

The schema _fields_ in detail:

| Field | Type | Description | Module |
|-------|------|-------------|------|
| `averagecolor`| Vector, length: 3 | The most basic feature for completeness sake | [core](https://github.com/vitrivr/vitrivr-engine/tree/dev/vitrivr-engine-core) |
| `clip`| Vector, length: 512 | CLIP based dense embedding, enables textual, concept search | [fes](https://github.com/vitrivr/vitrivr-engine/tree/dev/vitrivr-engine-module-fes) |
| `file`| Structural | Metadata for the file | [core](https://github.com/vitrivr/vitrivr-engine/tree/dev/vitrivr-engine-core) |
| `whisper`| Textual | ASR: OpenAI whisper deep learning based subtitle analysis | [fes](https://github.com/vitrivr/vitrivr-engine/tree/dev/vitrivr-engine-module-fes) |
| `ocr`| Textual | OCR: Text recogntion both for images and videos, however for videos only on key frames | [fes](https://github.com/vitrivr/vitrivr-engine/tree/dev/vitrivr-engine-module-fes) |
| `dino`| Vector length 384 | DINO based dense embedding, predominantly for query-by-example | [fes](https://github.com/vitrivr/vitrivr-engine/tree/dev/vitrivr-engine-module-fes) |
| `time`| Structural| Temporal metadata for time-based media (e.g. video, audio) | [core](https://github.com/vitrivr/vitrivr-engine/tree/dev/vitrivr-engine-core) |
| `video`| Structural | Metadata for videos, e.g. resolution, FPS, ... | [core](https://github.com/vitrivr/vitrivr-engine/tree/dev/vitrivr-engine-core) |

The [fes](https://github.com/vitrivr/vitrivr-engine/tree/dev/vitrivr-engine-module-fes) module depends on the [feature extraction server](https://github.com/vitrivr/feature-extraction-server), a micro service for extraction and queries using pre-trained deep learning models.
There is a [list](https://github.com/vitrivr/feature-extraction-server?tab=readme-ov-file#tasks) of available tasks and the [README](https://github.com/vitrivr/feature-extraction-server/blob/main/README.md) explains the setup.

For the sake of this tutorial, we assume that there is a FES instance running on the same machine, available under the host `http://127.0.0.1:8888` (which should be the default port, following the instructions of FES).

## Schema Configuration

This is the schema we use:

```json
{
  "schemas": [
    {
      "name": "example",
      "connection": {
        "database": "CottontailConnectionProvider",
        "parameters": {
          "Host": "127.0.0.1",
          "port": "1865"
        }
      },
      "fields": [
        {
          "name": "averagecolor",
          "factory": "AverageColor"
        },
        {
          "name": "file",
          "factory": "FileSourceMetadata"
        },
        {
          "name": "clip",
          "factory": "DenseEmbedding",
          "parameters": {
            "host": "http://127.0.0.1:8888",
            "model": "open-clip-vit-b32",
            "length":"512"
          }
        },
        {
          "name": "dino",
          "factory": "DenseEmbedding",
          "parameters": {
            "host": "http://127.0.0.1:8888/",
            "model": "dino-v2-vits14",
            "length":"384"
          }
        },
        {
          "name": "whisper",
          "factory": "ASR",
          "parameters": {
            "host": "http://127.0.0.1:8888/",
            "model": "whisper"
          }
        },
        {
          "name": "ocr",
          "factory": "OCR",
          "parameters": {
            "host": "http://127.0.0.1:8888/",
            "model": "tesseract"
          }
        },
        {
          "name": "time",
          "factory": "TemporalMetadata"
        },
        {
          "name": "video",
          "factory": "VideoSourceMetadata"
        },
      ],
      "resolvers": {
        "disk": {
          "factory": "DiskResolver",
          "parameters": {
            "location": "./example/thumbs"
          }
        }
      },
      "exporters": [
        {
          "name": "thumbnail",
          "factory": "ThumbnailExporter",
          "resolverName": "disk",
          "parameters": {
            "maxSideResolution": "300",
            "mimeType": "JPG"
          }
        }
      ],
      "extractionPipelines": []
    }
  ]
}

```

# The Ingestion

To simplify the pipelines, it is beneficial to separate them based on media type.
In this tutorial's collection, we do have images and videos, therefore we have two separate ones.
Even with a shared schema, not all media types can be analysed for all the fields we have defined.
For instance, there is no audio attached to images and therefore, we won't extract ASR from them.

## Image Pipeline
The basic idea behind the image pipeline is the assumption, that the microservice, FES (feature-extraction-server), for CLIP, OCR, and DINO can handle multiple requests, which may take some time. In the meantime, vitrivr-engine can extract metadata information.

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
 s[ ] --> e[enumerator] --> d[decoder]
 d --> a[averagecolor]
 d --> c[clip]
 d --> i[dino]
 d --> o[ocr]
 d --> t[thumbails]
 t --> f[filter]
 a --> f[filter]
 f -->|combine| m[file]
 m --> p[persistance]
 c --> p
 i --> p
 o --> p
 p -->|combine| q[ ]

 style q fill:#0000,stroke:#0000,stroke-width:0px
 style s fill:#0000,stroke:#0000,stroke-width:0px

```

## Video Pipeline

# Retrieval