> [!NOTE]
> Subject to change - below taken from `@Crowdtrain` Website Team-Lead's Discord messages.

## Dataset

A user can create a dataset record which includes information such as
- Details about what kinds of images are to be collected, copyrights, synthetic or not, style…
- Instructions on labeling format such as standard areas of detail to describe, tagging method, recommended length
- Whether or not NSFW content is prohibited
- Which VLM(s) are recommend if any
- How many total images need to be collected and labeled to meet the base goal
- Individual upload limit if applicable
- Whether or not untrusted individuals can upload or label images
- Whether users can choose the images they want to label or that they are assigned just-in-time by the platform

Users can upload images to help reach the collection goal, attesting to meeting applicable quality, content maturity, and copyright standards for the specific dataset. Users can also begin rating and labeling uploaded images from the site, filling in various details such as content maturity, quality and filling out image descriptions with VLMs if applicable. These actions are known as Image Labeling Actions (ILAs) and are stored in reference to its image and dataset, with an ‘unlimited’ amount of ILAs able to exist for each image.

## Image

Images uploaded to datasets may be accompanied by metadata such as

- Origin location (e.g. URL, site name)
- Copyright/license information
- Is NSFW for individual or batch uploads that are all known to be NSFW, or May contain NSFW for batch uploads that contain both non NSFW and NSFW images indiscriminately.
- Is synthetic, and May contain synthetic, with same definitions as above

Images retain identification of their uploader internally.

## Image labeling action (ILA)

An image labeling action record is created when a user submits their image descriptions and other metadata from a labeling editor or VLM automation program. Its schema is designed to contain lots of useful information to dataset engineers that can enrich their training approaches. It contains

- Multidimensional image descriptions with support for more than one VLM description as well as manual human entry
- Arbitrary metadata that can contain useful information not defined explicitly by the schema
- Quality rating
- Maturity rating
- Human review information if applicable

## Image embedding

When a user inferences a VLM typically to generate a description for an ILA, they can also extract the vector embeddings generated in the process to be submit as well, with reference to their source image. These embeddings can be indexed by a vector database to allow for powerful operations such as image similarity, anomaly detection, faster re-labeling with a multimodal language model and more.
