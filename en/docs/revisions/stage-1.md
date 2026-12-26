# Revision 1 · Single-class detection and video candidates

[Project overview](../../README.md) · [한국어](../../../docs/versions/stage-1.md) · [Revision index](../../README.md#public-revisions-and-comparisons)

| Reading level | Detailed evidence |
| --- | --- |
| [1 Beginner](#user-content-reading-level-1) · [2 Explorer](#user-content-reading-level-2) · [3 Practitioner](#user-content-reading-level-3) · [4 Advanced](#user-content-reading-level-4) · [5 Expert](#user-content-reading-level-5) | [Korean source](../../../docs/versions/stage-1.md) |

<div id="reading-level-1"></div>

## LEVEL 1 · Beginner

The first notebook combines waste labels into one class. It uses video tracking to find candidate scenes for review.

[Same level in Korean](../../../docs/versions/stage-1.md#user-content-reading-level-1) · [Next: Revision 2](stage-2.md#user-content-reading-level-1)

<div id="reading-level-2"></div>

## LEVEL 2 · Explorer

The configured detector starts from YOLOv8m with 150 training epochs. Person detection is a separate part of the video flow.

[Same level in Korean](../../../docs/versions/stage-1.md#user-content-reading-level-2) · [Next: Revision 2](stage-2.md#user-content-reading-level-2)

<div id="reading-level-3"></div>

## LEVEL 3 · Practitioner

Review the saved data split, model-setting cell and tracking cells together. The notebook is the reproducible record when the required materials are available.

[Same level in Korean](../../../docs/versions/stage-1.md#user-content-reading-level-3) · [Next: Revision 2](stage-2.md#user-content-reading-level-3)

<div id="reading-level-4"></div>

## LEVEL 4 · Advanced

Person overlap, newly observed objects and previously stationary objects are used to organize candidate detections.

[Same level in Korean](../../../docs/versions/stage-1.md#user-content-reading-level-4) · [Next: Revision 2](stage-2.md#user-content-reading-level-4)

<div id="reading-level-5"></div>

## LEVEL 5 · Expert

The annotated detection benchmark and an unlabeled video have different evidence. A tracked stationary object in a video is a candidate, with no ground-truth event label. The notes distinguish the 90% project target from measured detection or event performance.

[Same level in Korean](../../../docs/versions/stage-1.md#user-content-reading-level-5) · [Next: Revision 2](stage-2.md#user-content-reading-level-5)
