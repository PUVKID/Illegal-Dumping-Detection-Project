<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Illegal-Dumping-Detection-Project&view=level&level=3)

**Reading levels** · [1 Beginner](level1.md) · [2 Explorer](level2.md) · **3 Practitioner** · [4 Advanced](level4.md) · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Illegal Dumping Detection · Level 3 — Practitioner

**Replay the frames before and after a flag.**

Check the object track, the person's departure and the elapsed time.

[Full project guide](../../README.md) · [Korean level 3](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)

## Trace a result back to its test

Read the Final / Final report with its companion CSV. The fixed 150-image test reports precision 61.36%, recall 65.83% and F1 63.52%. The confidence threshold was selected on validation data before the fixed test. The test used confidence 0.17 and IoU 0.50. For a video alert, check the frames before and after the alert and record whether the same object remains in view.

## Public revisions at this level

| Revision | Topic |
| --- | --- |
| [Revision 1](../revisions/stage-1.md#user-content-reading-level-3) | Single-class detection and video candidates |
| [Revision 2](../revisions/stage-2.md#user-content-reading-level-3) | Bag and loose-waste labels with persistent change |
| [Earlier Docker experiment](../revisions/docker-experiment.md#user-content-reading-level-3) | Archived app, container settings and comparison scope |
| [Final archive](../revisions/final-container.md#user-content-reading-level-3) | How the revision 3 and 4 materials and final report fit together |
| [Final / Revision 3](../revisions/stage-3.md#user-content-reading-level-3) | Fixed test, model selection and CleanView |
| [Final / Revision 4](../revisions/stage-4.md#user-content-reading-level-3) | Single-frame example and document rendering |
| [Final / Final report](../revisions/stage-5.md#user-content-reading-level-3) | Fixed 150-image performance report |
| [Revision 5](../revisions/round-5.md#user-content-reading-level-3) | Dashboard, standalone build and experiment code |
| [Revision 6](../revisions/round-6.md#user-content-reading-level-3) | Five-file backup of revision 5 |
| [Revision 7](../revisions/round-7.md#user-content-reading-level-3) | Larger data pipeline and evaluation plan |
| [Revision 8](../revisions/round-8.md#user-content-reading-level-3) | Restored dashboard and observed job state |
| [Revision 9](../revisions/round-9.md#user-content-reading-level-3) | Resuming interrupted data reception |
| [Revision 10](../revisions/round-10.md#user-content-reading-level-3) | Three.js experiment dashboard |
| [Revision 11](../revisions/round-11.md#user-content-reading-level-3) | Controlled recovery for the fixed experiment |
| [Revision 12](../revisions/round-12.md#user-content-reading-level-3) | Post-run report generator |
| [Revision 13](../revisions/round-13.md#user-content-reading-level-3) | Recovering original image identifiers |
| [Revision 14](../revisions/round-14.md#user-content-reading-level-3) | Local document-integrity validation |
