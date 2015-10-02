The Rserve backend will serve data from files (or other sources) organized as a `ResourceSet`.
This describes the design of this class

##ResourceSet

A container for a list of resources, along with metadata indicating
how resource set was created.

##Resource

- datasource name/id
- filetype (if missing, inferred from file extension)
- measurements to expose (if missing, inferred from file type)
- data type (if missing, inferred from filetype)
- url for data source (file for starters), or named list of data sources for complex data structures

##Instantiating a resource set

###YAML file passed as argument to Rserve backend

E.g.

```bash
Rscript -e 'epivizFileServer::start()' --args resources.yml
```

```yaml
colon blocks:
  filetype: bed
  datatype: blocks
  url: "file:///path/to/a/file.bed"
colon coverage:
  measurements:
    - normal 1
    - normal 2
    - normal 3
    - normal 4
    - tumor 1
    - tumor 2
    - tumor 3
  url: "file:///path/to/a/file.wig"
dnase hypersensitivity:
  url: "ah://some/annotationhub/path"
breast coverage:
  datatype: bp
  url: "file:///path/to/a/file.bam"
breast reads:
  datatype: alignment
  url: "file:///path/to/a/file.bam"
liver expression:
  datatype: summarized_experiment
  measurements:
    - normal A
    - tumor B
  url:
    rowRanges: "file:///path/to/a/file.bam"
    colData: "file:///path/to/a/file.csv"
    assay: "file:///path/to/a/file.csv"
hg19:
  filetype: gff3
  datatype: genome_annotation
  url: "file:///path/to/a/file.gtf"
mm13:
  datatype: genome_annotation
  url: "file:///path/to/a/file.rda"
```

###From path passed as argument to Rserve backend

E.g.

```bash
Rscript -e "epivizFileServer::start()" --args /path/to/directory
```

[Default] current directory, so if backend started with no
arguments resource set is defined by valid files in current directory.

All recognized file types will be used with defaults as described above.

###From metadata url passed as argument

E.g.

```bash
Rscript -e "epivizFileServer::start()" --args http://metadatadb.host.com/metadata.yml
```

Based on a REST API that generates yaml in the
format described above

##Definition

- filetype: [bed | wig | bam | vcf | gff3 | gtf | rda | tbx]
- datatype: [block | bp | feature | alignment | variants | genome_annotation ]
- url: [ah:// | file:// ]

###Measurements

- bed file
  - blocks: from record start  end [default]
  - bp: measurements from column names (multiple per file), default all columns are available
- wig file
  - bp: from `score` column (single ms. per file)
- bam file
  - bp: coverage (single ms. per file) [default]
  - alignment: single ms. per file
- vcf file
  - variants: measurements from column names (multiple per file) _this is tentative_
- gtf/gff3 file
  - genome_annotation: single ms per file
- rda file
  - determined by object type
- tabix file
  - depends on content
