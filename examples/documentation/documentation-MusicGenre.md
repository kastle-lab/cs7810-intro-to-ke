# Music Genres Knowledge Graph

**Authors:** Adrien Abbey, Rachael Ballentine, William Rillo

## Use Case Scenario

### Narrative

Music by its very nature is an artistic expression that is difficult to categorize into disjoint classifications. Some of the more popular genres such as Country or Rock have distinctive features that allow them to be sorted more easily, such as the usage of specific instruments or time signatures. However, many other modern genres are much more dependent on the opinion of the listener and the artist using that label. Further, as artists experiment with new sounds and influences, new genres continually evolve and emerge. Artists known for creating music in one genre may switch to an entirely different one as their career continues, such as Post Malone switching from Hip Hop to Country and Taylor Swift switching from Country to Pop.

Traditional music databases do not typically represent the true complexity of music genres and classification. Typically, a single label is assigned to artists, albums, or tracks. This makes it difficult to understand the relationships between genres, how those relationships have evolved, and whether a genre can actually be defined by something quantitative such as a track’s musical characteristics.

A knowledge graph can address these limitations by representing the relationships between artists, tracks, releases, and genres, including how genres are related to each other and track characteristics. The goal of this project is to develop a Music Genre Knowledge Graph which captures the relationships between artists, releases, music genres, and musical characteristics. We integrate data for hierarchical genre relationships, release information, and track-level characteristics from the Free Music Archive dataset with the hope of exploring how music genres transform over time.

### Competency Questions

- CQ1 Have any **artists** have made a complete shift from parent **genre** A to parent **genre** B over some time period?
- CQ2 Which **artists** are associated with X **genres**?
- CQ3 What are the top Y **artists** in X **genre** by **characteristic**?
- CQ5 Which **genres** have produced the highest number of child **genres** between time X and time Y?
- CQ6 What **artists** have released music in X or more child **genres** with the same parent **genre**?
- CQ7 Which **tracks** have similar **characteristics** despite having different **genre** labels?
- CQ8 How is a **genre** distinct from its parent **genre**? (What characteristics vary in a child genre compared to the parent genre?)
- CQ9 Which **characteristics** changed most within **genre** X between **time** A and **time** B?
- CQ10 What **artists** have more than X **tracks** with a **characteristic** above X?
- CQ11 Are there any **releases** associated with X or more **genres**?
- CQ12 What **genre** has the most number of child **genres**?

### Integrated Datasets

- Free Music Archive (https://github.com/mdeff/fma) is an open dataset with data from 106,574 tracks, 16,341 artists, 14,854 albums and a hierarchical taxonomy of 161 genres. It includes four csv files (tracks.csv, genres.csv, features.csv, and echonest.csv) and tracks data such as song ID, title, and play count, as well as audio features such as valence, energy, and danceability from Echonest (now Spotify). This dataset included all necessary features for this knowledge graph.

### References

- M. Defferrard, K. Benzi, P. Vandergheynst, and X. Bresson, “FMA: a dataset for music Analysis,” arXiv.org, Dec. 06, 2016. https://arxiv.org/abs/1612.01840

## Modules

<!-- There should be one module section per module (essentially per key-notion) -->

### **Track**

**Source Pattern:** derived from MODL Record
**Source Data:** FMA

#### Description

The fundamental unit of music listening. Can be a part of album or as a standalone/individual release ("single").

![Track Schema](../schema-diagrams/track.png)

#### Axioms

- `ObjectProperty: hasTrackType Domain: Track`
  - $\exists\,\mathsf{hasTrackType}.\top\sqsubseteq\mathsf{Track}$
  - Anything that has a track type is a track.

- `ObjectProperty: hasTrackType Range: TrackType`
  - $\top\sqsubseteq\forall\,\mathsf{hasTrackType}.\mathsf{TrackType}$
  - Any value of `hasTrackType` must be a `TrackType`

- `ObjectProperty: appearsOnRelease Domain: Track`
  - $\exists\,\mathsf{appearsOnRelease}.\top\sqsubseteq\mathsf{Track}$
  - Anything appearing on a release through this relationship is a Track.

- `ObjectProperty: appearsOnRelease Range: Release`
  - $\top\sqsubseteq\forall\,\mathsf{appearsOnRelease}.\mathsf{Release}$
  - Any value of `appearsOnRelease` must be a `Release`.

- `ObjectProperty: hasCharacteristic Domain: Track`
  - $\exists\,\mathsf{hasCharacteristic}.\top\sqsubseteq\mathsf{Track}$
  - Anything that has a characteristic through this relationship is a Track.

- `Class: Track SubClassOf: hasSource some Source`
  - $\mathsf{Track}\sqsubseteq\exists\,\mathsf{hasSource}.\mathsf{Source}$
  - Every track must have at least one Source.

### **Release**

**Source Pattern:** derived from MODL Record
**Source Data:** FMA

#### Description

A release identifies a collection of tracks. This can be a short form (EP), a long form (LP) album, or a single released by an artist(s). We will most likely be tracking artist genres by their albums or "singles" (tracks).

![Release Schema](../schema-diagrams/release.png)

#### Axioms

- `ObjectProperty: hasType Range: ReleaseType`
  - $\top\sqsubseteq\forall$ hasType.ReleaseType
  - If anything has a type through hasType, that type is a ReleaseType
- `Release SubClassOf hasType exactly 1 ReleaseType`
  - ReleaseType $\sqsubseteq$ =1 hasType.ReleaseType
  - A ReleaseType value has exactly one realease type which is a ReleaseType
- `DataProperty: hasReleaseDate Range: xsd:date`
  - $\top\sqsubseteq\forall$ hasReleaseDate.xsd:date
  - Any value of hasReleaseDate must be a date
- `Release SubClassOf: hasGenre MIN 1 Genre`
  - Release $\sqsubseteq \space \geq 1$ hasGenre.Genre
  - A release must have at minimum 1 Genre
- `Release SubClassOf: hasTrack MIN 1 Track`
  - Release $\sqsubseteq \space \geq 1$ hasTrack.Track
  - A release must have at minimum 1 Track
- `Release SubClassOf: hasSource MAX 1 Source`
  - Release $\sqsubseteq \space =$ 1 hasSource.Source
  - hasSource can only have 1 R-filler, which is a Source

### **Artist**

**Source Pattern:** MODL Identifier
**Source Data:** FMA

#### Description

Since we'll be looking at how genres shift over time, the Artists themselves make for an obvious key notion here. This will let us see how an artist's genre might shift over time.

![Artist Schema](../schema-diagrams/artist.png)

#### Axioms

- `Artist SubClassOf hasIdentifier some Identifier`
  - Artist $\sqsubseteq\exists$ hasIdentifier.Identifier
  - If anything is an Artist, it must have at least one Identifier that is an Identifier.
- `ObjectProperty: hasIdentifierType Domain: Identifier`
  - $\exists$ hasIdentifierType.T $\sqsubseteq$ Identifier
  - Anything that has an IdentifierType is an Identifier
- `ObjectProperty: hasIdentifierType Range: IDType`
  - $\top\sqsubseteq\forall$ hasIdentifierType.IDType
  - If anything has a identifier type, that identifier type is an IDType
- `DataProperty: IdentifierAsText Range: xsd:string`
  - $\top\sqsubseteq\forall$ IdentifierAsText.xsd:string
  - If anything has an identifier as text, that identifier is an xsd:string
- `ObjectProperty: hasArtist Range: Artist`
  - $\top\sqsubseteq\forall$ hasArtist.Artist
  - If anything has an artist, that artist is an Artist

### **Genre**

**Source Pattern:** derived from MODL Tree
**Source Data:** FMA

#### Description

A music genre is a category that groups music based on instrumentation, rhythm, lyricism, and context, among other things. We must define what a genre is in order to track shifts between genres. Subgenres/microgenres will be defined as "children" of a parent Genre.

![Genre Schema](../schema-diagrams/genre.png)

#### Axioms

- `RootGenre SubClassOf Genre`
  - RootGenre $\sqsubseteq$ Genre
  - A RootGenre is a subclass/type of Genre
- `ObjectProperty: hasChild EquivalentTo: inverse hasParent`
  - hasChild $\boldsymbol\equiv hasParent\boldsymbol{^-}$
  - hasChild is the same as the inverse of hasParent
- `ObjectProperty: hasDescendant EquivalentTo: inverse hasAnscestor`
  - hasDescendant $\boldsymbol\equiv hasAnscestor\boldsymbol{^-}$
  - hasDescendant is the same as the inverse of hasAnscestor
- `ObjectProperty: hasChild EquivalentTo: inverse hasDescendant`
  - hasChild $\sqsubseteq$ hasDescendant
  - hasChild is the same as hasDescendnant
- `Genre SubClassOf hasChild only Genre`
  - Genre $\sqsubseteq\forall$ hasChild.Genre
  - If a genre has a child, that child is a genre
- `Genre SubClassOf hasDescendant only Genre`
  - Genre $\sqsubseteq\forall$ hasDescendant.Genre
  - If a genre has a descendant, that descendant is a genre
- `Genre SubClassOf hasAncestor only Genre`
  - Genre $\sqsubseteq\forall$ hasAncestor.Genre
  - If a genre has a Ancestor, that Ancestor is a genre
- `Genre SubClassOf hasParent only Genre`
  - Genre $\sqsubseteq\forall$ hasParent.Genre
  - If a genre has a Parent, that Parent is a genre
- `Genre SubClassOf hasSibling only Genre`
  - Genre $\sqsubseteq\forall$ hasSibling.Genre
  - If a genre has a Sibling, that Sibling is a genre
- `Genre and not RootGenre EquivalentTo Genre and hasParent Min 1 owl:Thing`
  - $Genre \cap\neg RootGenre \equiv Genre \space \cap >=1 \space hasParent.\top $
  - A genre is not a RootGenre if and only if it has at least one parent
- `RootGenre EquivalentTo Genre and not hasParent some owl:Thing`
  - $RootGenre \equiv Genre \cap\neg\exists hasParent.\top$
  - A RootGenre is equivalent to a Genre which does not have a parent
- `ObjectProperty: hasGenre Range: Genre`
  - $\top\sqsubseteq\forall$ hasGenre.Genre
  - If anything has a genre, that genre is a Genre
- `TransitiveObjectProperty: hasDescendant`
  - hasDescendant $\circ$ hasDescendant $\sqsubseteq$ hasDescendant
  - if I am descended from my father, and my father is descended from my grandfather, then I am
    descended from my grandfather

### **Characteristic**

**Source Pattern:** Derived from MODL Quantity
**Source Data:** FMA

#### Description

Values for descriptors of tracks, including things like BPM, key, length, and Spotify (Echonest) sonic footprint attributes such as valence, danceability, speechiness, etc.

![Characteristic Schema](../schema-diagrams/characteristic.png)

#### Axioms

- `Characteristic SubClassOf hasCharacteristicValue only CharacteristicValue`
  - Characteristic $\sqsubseteq\forall$ hasCharacteristicValue.CharacteristicValue
  - if a Characteristic has a characteristic value, that characteristic value is a
    CharacteristicValue
- `ObjectProperty: hasUnit Range: Unit`
  - T $\sqsubseteq\forall$ hasUnit.Unit
  - If anything has a unit, that unit is a Unit
- `CharacteristicValue SubClassOf hasNumericValue only xsd:double`
  - CharacteristicValue $\sqsubseteq\forall$ hasNumericValue.xsd:double
  - If a characteristic value has a numeric value, that value must be a xsd:double
- `hasCharacteristicValue some CharacteristicValue SubClassOf Characteristic`
  - $\exists$ hasCharacteristicValue.CharacteristicValue $\sqsubseteq$ Characteristic
  - Anything that has a characteristic value that is a CharacteristicValue is a Characteristic
- `CharacteristicValue SubClassOf hasUnit exactly 1 Unit`
  - CharacteristicValue $\sqsubseteq$ =1 hasUnit.Unit
  - A characteristic value has exactly one unit which is a Unit
- `CharacteristicValue SubClassOf hasNumericValue exactly 1 xsd:double`
  - CharacteristicValue $\sqsubseteq$ =1 hasNumericValue.xsd:double
  - A characteristic value has exactly one numeric value which is a xsd:double
- `Characteristic SubClassOf hasCharacteristicValue some CharacteristicValue`
  - Characteristic $\sqsubseteq\exists\$ hasCharacteristicValue.CharacteristicValue
  - If something is a Characteristic, it must have at least one CharacteristicValue
- `ObjectProperty: hasCharacteristic Range: Characteristic`
  - $\top\sqsubseteq\forall$ hasCharacteristic.Characteristic
  - If something has a characteristic, that characteristic is a Characteristic

### **Concept**

**Source Pattern:** derived from MODL Taxonomy Alignment
**Source Data:** FMA

#### Description

Some Characteristics (especially those from Spotify footprint) may be difficult to understand. We add Concept with definitions and descriptions for each Characteristic for ease of reference

![Concept Schema](../schema-diagrams/concept.png)

#### Axioms

- `DataProperty: hasDefinition Range: xsd:string`
  - $\top\sqsubseteq\forall\,\mathsf{hasDefinition}.\mathsf{xsd{:}string}$
  - Any value of `hasDefinition` must be a string.

- `DataProperty: hasDescription Range: xsd:string`
  - $\top\sqsubseteq\forall\,\mathsf{hasDescription}.\mathsf{xsd{:}string}$
  - Any value of `hasDescription` must be a string.

- `Class: Concept SubClassOf: hasSource some Source`
  - $\mathsf{Concept}\sqsubseteq\exists\,\mathsf{hasSource}.\mathsf{Source}$
  - Every Concept must have at least one Source.

- `ObjectProperty: hasConcept Range: Concept`
  - $\top\sqsubseteq\forall\,\mathsf{hasConcept}.\mathsf{Concept}$
  - Any value of `hasConcept` must be a Concept.

### **Source**

**Source Pattern:** derived from MODL Provenance
**Source Data:** FMA

#### Description

Sources are important to track where data is coming from. In the case when an artist, track, or album is discovered to be classified as multiple genres by different datasets, the information source becomes relevant. Alternatively, a concept definition may come from a different source than the corresponding characteristic values.

![Source Schema](../schema-diagrams/source.png)

#### Axioms

- `generatedBy some SourcingActivity SubClassOf Source`
  - $\exists$ generatedBy.SourcingActivity $\sqsubseteq$ Source
  - Anything that was generated by sourcing activity is a Source
- `Source SubClassOf generatedBy only SourcingActivity`
  - Source $\sqsubseteq\forall$ generatedBy.SourcingActivity
  - If a source was generated, it was generated by a SourcingActivity
- `usedBy.Source subclassOf SourcingActivity`
  - $\exists$ usedBy.Source $\sqsubseteq$ SourcingActivity
  - Anything that uses a source is a Sourcing Activity
- `SourcingActivity SubClassOf used only Source`
  - SourcingActivity $\sqsubseteq\forall$ used.Source
  - If a sourcing activity used anything, it used a Source
- `Source SubClassOf hasURI only xsd:anyURI`
  - Source $\sqsubseteq\forall$ hasURI.xsd:anyURI
  - If a source has a URI, that URI is a xsd:anyURI
- `Source SubClassOf hasPlatformName only xsd:string`
  - Source $\sqsubseteq\forall$ hasPlatformName.xsd:string
  - If a source has a platform name, that platform name is a xsd:string
- `Source SubClassOf hasDatasetName only xsd:string`
  - Source $\sqsubseteq\forall$ hasDatasetName.xsd:string
  - If a source has a dataset name, that dataset name is a xsd:string
- `Source SubClassOf hasURI exactly 1 xsd:anyURI`
  - Source $\sqsubseteq$ =1 hasURI.xsd:anyURI
  - Any source has exactly 1 URI that is an xsd:anyURI
- `Source SubClassOf hasPlatformName exactly 1 xsd:string`
  - Source $\sqsubseteq$ =1 hasPlatformName.xsd:string
  - Any source has exactly 1 platform name that is a xsd:string
- `Source SubClassOf hasDatasetName max 1 xsd:string`
  - Source $\sqsubseteq$ <=1 hasDatasetName.xsd:string
  - Any source has up to 1 dataset name which is an xsd:string
- `ObjectProperty: hasSource Range: Source`
  - T $\sqsubseteq\forall$ hasSource.Source
  - If anything has a source, that source is a Source

## The Overall Knowledge Graph

### Namespaces

- PREFIX music: <http://www.semanticweb.org/rball/ontologies/2026/music-genre-knowledge-graph#>
- PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

### Schema Diagram

![Integrated Schema](../schema-diagrams/integrated.png)

### Usage

#### **CQ1:** Have any artist made a complete shift from parent genre A to parent genre B over some time period?

**Query:** `Have any artists who were releasing Rock albums around 2000 end up releasing Experimental albums by 2015?`  
**Datasets:** FMA  
**SPARL Query:**

```
PREFIX fma: <http://www.semanticweb.org/rball/ontologies/2026/music-genre-knowledge-graph/resource/fma/ReleaseType/>
PREFIX music: <http://www.semanticweb.org/rball/ontologies/2026/music-genre-knowledge-graph#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT DISTINCT ?artistName ?rockReleaseTitle ?rockDate ?expReleaseTitle ?expDate
WHERE {
    ?rockRelease music:hasGenre ?rockGenre;
                music:hasReleaseDate ?rockDate;
                music:hasTrack ?rockTrack;
                music:hasType fma:Album;
                rdfs:label ?rockReleaseTitle .

    ?rockTrack  music:hasArtist ?artist;
                music:hasGenre ?rockGenre .

    ?expRelease music:hasGenre ?expGenre;
                music:hasReleaseDate ?expDate;
                music:hasTrack ?expTrack;
                music:hasType fma:Album;
                rdfs:label ?expReleaseTitle .

    ?expTrack   music:hasArtist ?artist;
                music:hasGenre ?expGenre .

    ?rockGenre rdfs:label "Rock" .
    ?expGenre rdfs:label "Experimental" .
    ?artist rdfs:label ?artistName .

    FILTER (
        ?rockDate >= "2000-01-01"^^xsd:date &&
        ?expDate > ?rockDate &&
        ?expDate <= "2015-12-31"^^xsd:date
    )
}
ORDER BY ?artistName
```

**Results:**  
No results returned due to limitations of the dataset.

#### **CQ2:** Which artists are associated with X genres?

**Query:** `Which artists are associated with more than 5 genres?`  
**Datasets:** FMA

**SPARQL Query:**

```
PREFIX music: <http://www.semanticweb.org/rball/ontologies/2026/music-genre-knowledge-graph#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?artist (COUNT (DISTINCT ?genre) AS ?genreCount)
WHERE {
	?track 	music:hasArtist ?artist .
	?track 	music:hasGenre 	?genre .

	?artist rdfs:label 		?artistName .
}
GROUP BY ?artist ?artistName
HAVING (COUNT (DISTINCT ?genre) >5)
ORDER BY DESC(?genreCount) ?artistName
```

**Results:** (top 5 results shown)  
| ArtistName | genreCount |  
| :----: | :----: |
| KostaT | 38 |
| Ergo PhizMiz | 36 |
| Lobo Loco | 34 |
| Vir Nocturna | 33 |
| Lee Rosevere | 31 |

#### **CQ3:** What are the top Y artists in X genre by characteristic?

**Query:** `What are the top 3 artists in Rock by number of track listens?`  
**Datasets:** FMA

**SPARQL Query:**

```
PREFIX music: <http://www.semanticweb.org/rball/ontologies/2026/music-genre-knowledge-graph#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX fma: <http://www.semanticweb.org/rball/ontologies/2026/music-genre-knowledge-graph/resource/fma/Concept/>

SELECT ?artistName (SUM(?numListens) as ?totalListens)
WHERE {
    ?track     music:hasArtist              ?artist;
               music:hasGenre               ?genre;
               music:hasCharacteristic      ?char .

    ?genre      rdfs:label                  "Rock" .

    ?char      music:hasCharacteristicValue ?charVal;
               music:hasConcept             fma:track_listens .

    ?charVal music:hasNumericValue          ?numListens .

    ?artist  rdfs:label                     ?artistName .
}
GROUP BY ?artistName
ORDER BY DESC(?totalListens) ?artistName
LIMIT 3
```

**Results:**
artistName | numListens
:----: | :----: |  
Gillicuddy | 690479
Jahzzar | 546153
Silence Is Sexy | 500583

#### **CQ4:** Which **genres** have produced the highest number of child **genres** between time X and time Y?

**Query:** `Which genres have produced the highest number of child genres between 2000 and 2010?`
**Datasets:** FMA

**SPARQL Query:**

```
PREFIX music: <http://www.semanticweb.org/rball/ontologies/2026/music-genre-knowledge-graph#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT ?parentGenreName (COUNT (DISTINCT ?childGenre) AS ?numChildren)
WHERE {
    ?release     music:hasReleaseDate   ?releaseDate;
                 music:hasTrack         ?track .

    ?track       music:hasGenre         ?childGenre .

    ?parentGenre music:hasChild         ?childGenre;
                 rdfs:label             ?parentGenreName .

    FILTER(
        ?releaseDate >= "2000-01-01T00:00:00"^^xsd:dateTime &&
        ?releaseDate <= "2006-01-01T00:00:00"^^xsd:dateTime
    )
}
GROUP BY ?parentGenre ?parentGenreName
ORDER BY DESC(?numChildren)
```

**Results:** (top 5 results shown)  
parentGenreName | numChildren
:----: | :----: |  
Electronic | 12
International | 10
Folk | 5
Spoken | 5
Hip-Hop | 5

#### **CQ5:** What artists have released music in X or more child genres with the same parent genre?

**Query:** `What artists have released music in 3 or more child genres of the same parent genre? What is the parent genre?`  
**Datasets:** FMA

**SPARQL Query:**

```
PREFIX music: <http://www.semanticweb.org/rball/ontologies/2026/music-genre-knowledge-graph#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?artistName ?parentGenre (COUNT(DISTINCT ?childGenre) AS ?numChildren)
WHERE {
    ?track      music:hasArtist    ?artist;
                music:hasGenre     ?childGenre .

    ?childGenre music:hasParent    ?parent .

    ?parent     rdfs:label         ?parentGenre .

    ?artist     rdfs:label         ?artistName .
}
GROUP BY ?artist ?parentGenre ?artistName
HAVING (COUNT(DISTINCT ?childGenre) >=3)
ORDER BY DESC(?numChildren) ?artistName
```

**Results:** (top 5 results shown)
artistName | parentGenre | numChildren
:----: |:----: |:----:
KostaT | Experimental | 13 |
Ergo Phizmiz | Experimental | 11
Vir Nocturna | Electronic | 11
Lezet | Experimental | 9
Psychadelik Pedestrian | Electronic | 9

#### **CQ9:** What artists have more than X tracks with a characteristic above X?

**Query:** `What artists have more than 5 tracks with energy above 0.5?`  
**Datasets:** FMA

**SPARQL Query:**

```
PREFIX music: <http://www.semanticweb.org/rball/ontologies/2026/music-genre-knowledge-graph#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX fma: <http://www.semanticweb.org/rball/ontologies/2026/music-genre-knowledge-graph/resource/fma/Concept/>

SELECT ?artistName (COUNT(DISTINCT ?track) AS ?numTracks)
WHERE {
    ?track          music:hasArtist              ?artist;
                    music:hasCharacteristic      ?characteristic .

    ?characteristic music:hasConcept             fma:echonest_energy;
                    music:hasCharacteristicValue ?charVal .

    ?charVal        music:hasNumericValue        ?energyVal .

    ?artist         rdfs:label                   ?artistName .

    FILTER (?energyVal > 0.8)
}
GROUP BY ?artist ?artistName
HAVING (COUNT(DISTINCT ?track)>5)
ORDER BY DESC(?numTracks) ?artistName
```

**Results:** (top 5 results shown)  
artistName | numTracks
:----: | :----:
Farmer's Boulevard | 28
505 | 27
Happy Elf | 27
So Cow | 26
Shearer | 26

#### **CQ10:** Are there any releases associated with X or more genres?

**Query:** `Are there any releases associated with 3 or more genres?`  
**Datasets:** FMA

**SPARQL Query:**

```
PREFIX music: <http://www.semanticweb.org/rball/ontologies/2026/music-genre-knowledge-graph#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX fma: <http://www.semanticweb.org/rball/ontologies/2026/music-genre-knowledge-graph/resource/fma/ReleaseType/>

SELECT ?releaseTitle (COUNT(DISTINCT ?genre) AS ?numGenres)
WHERE {
    ?track      music:hasGenre ?genre .

    ?release    music:hasTrack ?track ;
                music:hasType  fma:Album;
                rdfs:label     ?releaseTitle .
}
GROUP BY ?release ?releaseTitle
HAVING (COUNT(DISTINCT ?genre)>=3)
ORDER BY DESC(?numGenres) ?releaseTitle
```

**Results:** (top 5 results shown)  
releaseTitle | numGenres
:----: | :----:
Planetarium Records FMA Intrastellar Sampler | 30
V | 26
AS220's Spring Sampler 2013 | 23
The Cecelia Way | 22
Hogan Grip - Stance Gives You Balance | 21
NL | 21

#### **CQ11:** What genre has the most number of child genres?

**Query:** `What genre has the most number of child genres?`  
**Datasets:** FMA

**SPARQL Query:**

```
PREFIX music: <http://www.semanticweb.org/rball/ontologies/2026/music-genre-knowledge-graph#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?genreName (COUNT(DISTINCT ?childGenre) AS ?numChildren)
WHERE {
	?genre 		 music:hasChild  ?childGenre ;
				 rdfs:label	     ?genreName .
}
GROUP BY ?genre ?genreName
ORDER BY DESC(?numChildren) ?genreName
```

**Results:** (top 5 results shown)  
Genre | NumChildren
:----: | :----:
International | 15
Rock | 15
Electronic | 14
Experimental | 14
Spoken | 8
