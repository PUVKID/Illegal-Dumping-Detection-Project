# Revision 7 · Larger data pipeline and evaluation plan

[Project overview](../../README.md) · [한국어](../../../docs/versions/round-7.md) · [Revision index](../../README.md#public-revisions-and-comparisons)

| Reading level | Detailed evidence |
| --- | --- |
| [1 Beginner](#user-content-reading-level-1) · [2 Explorer](#user-content-reading-level-2) · [3 Practitioner](#user-content-reading-level-3) · [4 Advanced](#user-content-reading-level-4) · [5 Expert](#user-content-reading-level-5) | [Korean source](../../../docs/versions/round-7.md) |

## Data sources and split rules

[한국어 · 자료 출처와 권리](../../../7%EC%B0%A8/docs/%EC%B6%9C%EC%B2%98%EC%99%80%EC%8B%A4%ED%97%98%EA%B3%84%EC%95%BD.md#%EC%B1%84%ED%83%9D-%EC%9E%90%EB%A3%8C%EC%99%80-%EA%B6%8C%EB%A6%AC)

| Source | Source record and published size | Role in Revision 7 |
| --- | --- | --- |
| pLitterStreet | [Zenodo 8288500](https://zenodo.org/records/8288500), CC BY 4.0. The source audit lists 13,064 images and 79,101 annotations. | Training only. The published counts describe the source before the project applies its eligibility rules. |
| PlastOPol | [Zenodo 5829156](https://zenodo.org/records/5829156), CC BY 4.0. The [institutional record](https://research.wur.nl/en/datasets/plastopol-a-dataset-for-litter-detection/) describes 2,418 images and 5,300 litter instances. | Start with the source test set and fold 1 validation split. For near-duplicate groups that cross split boundaries, prioritize test over validation, then validation over training. |
| UAVVaste | [Zenodo 8214061](https://zenodo.org/records/8214061), CC BY 4.0. The [source repository](https://github.com/PUTvision/UAVVaste/blob/main/README.md) reports 772 images and 3,718 annotations. | Reserve the source for external testing before eligibility checks. It supplies no training or validation images. |
| Preserved TACO subset | Revision 5 recorded 1,196 training images and 150 images each for validation and test. | Keep those historical assignments. The public project links to source records and does not redistribute the image originals. |

Near-duplicate groups that connect training and evaluation are assigned with evaluation taking priority. New evaluation candidates linked to previously used images are excluded. The source counts above therefore do not give the final eligible sample size or an achieved precision or recall.

[한국어 자료 출처와 고정 평가 계약](../../../7%EC%B0%A8/docs/%EC%B6%9C%EC%B2%98%EC%99%80%EC%8B%A4%ED%97%98%EA%B3%84%EC%95%BD.md)

<div id="reading-level-1"></div>

## LEVEL 1 · Beginner

This revision adds a larger training-data workflow and matching preparation and evaluation code.

[Same level in Korean](../../../docs/versions/round-7.md#user-content-reading-level-1) · [Previous: Revision 6](round-6.md#user-content-reading-level-1) · [Next: Revision 8](round-8.md#user-content-reading-level-1)

<div id="reading-level-2"></div>

## LEVEL 2 · Explorer

Its plan distinguishes historical tests from new external evaluation. Precision and recall each have a 90% goal.

[Same level in Korean](../../../docs/versions/round-7.md#user-content-reading-level-2) · [Previous: Revision 6](round-6.md#user-content-reading-level-2) · [Next: Revision 8](round-8.md#user-content-reading-level-2)

<div id="reading-level-3"></div>

## LEVEL 3 · Practitioner

Check source, dataset split, dependencies and declared evaluation conditions together before interpreting a run.

[Same level in Korean](../../../docs/versions/round-7.md#user-content-reading-level-3) · [Previous: Revision 6](round-6.md#user-content-reading-level-3) · [Next: Revision 8](round-8.md#user-content-reading-level-3)

<div id="reading-level-4"></div>

## LEVEL 4 · Advanced

A comparison applies to the designated baseline commit and its evaluation contract. Preserve a separate external test if the sources differ.

[Same level in Korean](../../../docs/versions/round-7.md#user-content-reading-level-4) · [Previous: Revision 6](round-6.md#user-content-reading-level-4) · [Next: Revision 8](round-8.md#user-content-reading-level-4)

<div id="reading-level-5"></div>

## LEVEL 5 · Expert

The stated goals are thresholds for evaluation. This revision guide does not record a verified 90% result.

[Same level in Korean](../../../docs/versions/round-7.md#user-content-reading-level-5) · [Previous: Revision 6](round-6.md#user-content-reading-level-5) · [Next: Revision 8](round-8.md#user-content-reading-level-5)
