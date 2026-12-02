# HAMOS: A Fine-Grained Hotel Aspect-Based Multimodal Opinion and Sentiment Dataset

HAMOS is a multilingual, multimodal hotel-review dataset for Aspect-Based
Sentiment Analysis (ABSA). Every source review is broken into text
**segments**, and each segment is annotated with one or more **quads**:
`(aspect_term, aspect_category, opinion_term, sentiment)`, optionally
grounded to an image associated with the same review.

Images serve as auxiliary visual context for the text-oriented ABSA task.
The public release does **not** redistribute the original third-party image
files. Instead, image identifiers and source URLs are provided in the metadata
so that users can retrieve the images from their original hosting sources,
where available.

## Version Note

Version 3 is the final corrected annotation release used for the analyses
reported in the revised manuscript. It includes the annotation corrections
and explicit/implicit re-adjudication described in the paper.

Version 4 retains the **same corrected annotations, metadata, and
hotel-disjoint train/dev/test partition as v3**. The change from v3 to v4
concerns only image distribution: the raw third-party image files are no
longer included in the public package.

Image identifiers, source URLs (`photo_url`), review-image associations, and
multimodal annotations remain available through `metadata/images.jsonl`.
Users can therefore retrieve the corresponding images from their original
hosting sources, subject to availability and the applicable terms of the
respective platforms.

## Overall

| | |
|---|---|
| hotels | 3,399 |
| source reviews | 8,796 |
| segments | 12,601 |
| referenced images | 9,219 |
| quads | 23,995 |
| languages (segments) | en 10,264 · vi 1,971 · other 366 |
| sentiment (quads) | positive 19,049 · negative 3,698 · neutral 1,248 |
| aspect categories (quads) | FACILITY 13,231 · AMENITY 4,915 · SERVICE 2,577 · EXPERIENCE 1,993 · LOYALTY 756 · BRANDING 523 |
| splits | hotel-disjoint, 70:15:15 train:dev:test |

## Repository layout

```text
data
├── annotations/
│   └── quads.jsonl               one row per (aspect, opinion, sentiment) annotation
├── metadata/
│   ├── reviews.jsonl             one row per source review
│   ├── segments.jsonl            one row per annotated text unit within a review
│   └── images.jsonl              one row per referenced image, including image ID and source URL
├── splits/
│   ├── multi_image/{train,dev,test}.jsonl   one row per segment; all candidate image IDs + selected subset
│   └── single_image/{train,dev,test}.jsonl  one row per segment; a single representative image ID
└── taxonomy/
    └── hotel_absa_taxonomy.xlsx  aspect category / subcategory taxonomy
```

`metadata/`, `annotations/`, and `taxonomy/` are the master files.
Everything under `splits/` is a derived, denormalized view generated from
them — grouped by segment, with a compact per-quad projection — purely for
convenience when loading a single split for training. No annotation content
is introduced when `splits/` is regenerated.

## Image Availability and Retrieval

HAMOS does **not** redistribute the original third-party photographs.

For each image associated with a source review, `metadata/images.jsonl`
provides an image identifier and the corresponding source URL in the
`photo_url` field. These image identifiers are used throughout the dataset
to connect reviews, segments, quadruples, and multimodal annotations.

Users who wish to use the visual modality should retrieve the images directly
from their original hosting sources using the provided `photo_url` values.

A typical workflow is:

1. Read `metadata/images.jsonl`.
2. For each image record, obtain `image_id` and `photo_url`.
3. Download the image from `photo_url` if the source is still available.
4. Save the downloaded file locally using a consistent filename based on
   `image_id`.
5. Use the image IDs in the split and annotation files to reconstruct the
   review-image and quad-image associations.

For example, a local image directory may be reconstructed as:

```text
images/
├── IMG00000001.jpg
├── IMG00000002.jpg
├── ...
```

The actual availability of each image depends on the original hosting source,
and some URLs may become unavailable over time. Users are responsible for
accessing and using the images in accordance with the applicable terms and
conditions of the respective hosting platforms.

Copyright and other rights in the original photographs remain with their
respective rights holders. The HAMOS dataset license applies only to the
annotations and other materials created by the HAMOS authors and does not
grant rights over the original third-party photographs.

## How records map to each other

Every record is reachable from `hotel_id` down through a chain of foreign
keys:

```text
hotel_id
└─ source_review_id   H<hotel_id>_R<review_index>
   ├─ image_id         IMG<8-digit sequence>            (metadata/images.jsonl, one row per referenced image)
   └─ segment_id       <source_review_id>_S<3-digit order>   (metadata/segments.jsonl)
      └─ quad_id        <source_review_id>_Q<3-digit sequence>  (annotations/quads.jsonl)
         └─ primary_image_id / supporting_image_ids  →  image_id
```

| id | pattern | example |
|---|---|---|
| `hotel_id` | numeric string | `3977209` |
| `source_review_id` | `H<hotel_id>_R<review_index>` | `H3977209_R00003` |
| `segment_id` | `<source_review_id>_S<3-digit order>` | `H3977209_R00003_S001` |
| `image_id` | `IMG<8-digit sequence>` | `IMG00000001` |
| `quad_id` | `<source_review_id>_Q<3-digit sequence>`, sequential per review | `H3977209_R00003_Q001` |
| `instance_id` (split files) | `MI_<segment_id>` or `SI_<segment_id>` | `MI_H3977209_R00003_S001` |

A quad's `taxonomy_code` (e.g. `FAC_ROOM`) always maps back to its
`aspect_category` by prefix:

| prefix | `aspect_category` |
|---|---|
| `FAC_` | FACILITY |
| `AM_` | AMENITY |
| `SER_` | SERVICE |
| `EXP_` | EXPERIENCE |
| `LOY_` | LOYALTY |
| `BRA_` | BRANDING |

A quad's `primary_image_id`/`supporting_image_ids` are always drawn from the
same review's own `image_id`s (never another review's).

`splits/multi_image/*.jsonl` and `splits/single_image/*.jsonl` are the same
underlying segments/quads regrouped by `instance_id`, differing only in
whether a segment's row carries every review image ID (`multi_image`,
`candidate_image_ids` + `primary_image_ids`) or a single representative
image ID (`single_image`, `primary_image_ids`) — no
review/segment/quad content differs between the two views.

## Annotation

**Unit of annotation**: a *segment* — a clause or short sentence group within
a review. A segment can carry one or more quads when it expresses distinct
targets, opinions, or sentiments.

**Quad schema**: `(aspect_term, aspect_category, opinion_term, sentiment)`,
plus:

- `taxonomy_code` — the fine-grained subcategory under `aspect_category`.
- `aspect_implicit` / `opinion_implicit` — true when the aspect/opinion is
  not literally worded in the segment text; the corresponding `*_term` is
  `null` and its `*_span` is empty.
- `aspect_span` / `opinion_span` — zero-based, half-open `[start, end)`
  token indices into `segment_text`.
- `sentiment` — one of `positive` / `negative` / `neutral`.

### Visual grounding

Every quad also carries `primary_image_id` and `supporting_image_ids`,
assigned by comparing the review's own candidate images against the
aspect/opinion, in priority order:

1. The image most clearly shows the specific aspect/object mentioned.
2. The image gives the clearest visual evidence for the opinion.
3. Among otherwise-suitable images, prefer one showing the whole/relevant
   object over an incomplete or oddly cropped close-up.
4. Avoid an image ambiguous with a different aspect mentioned elsewhere in
   the same review, when a more specific image exists.
5. Avoid images too blurry, dark, or small to judge reliably.

Every quad gets a non-null `primary_image_id`. The image IDs used for visual
grounding refer to records in `metadata/images.jsonl`; the corresponding raw
image files are not redistributed with the public dataset.

## Splits

Splits are **hotel-disjoint** and **source-review-atomic**: every
`hotel_id` — and therefore every review, segment, image record, and quad
belonging to it — is assigned to exactly one of `train`/`dev`/`test`, and a
review's segments/image records/quads never cross a split boundary.

The assignment targets a 70:15:15 ratio, using a demand-driven greedy allocator
that balances review/segment/quad/image counts, aspect category, sentiment,
explicit/implicit aspect and opinion, language, emoji presence, visual
relevance, single- vs. multi-image reviews, and review length.
