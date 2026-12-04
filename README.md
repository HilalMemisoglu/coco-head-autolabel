<div align="center">

<img src="header.svg" width="100%"/>

<p>
  <img src="https://img.shields.io/badge/YOLO11s-Ultralytics-1FC8FF?style=for-the-badge&labelColor=050607"/>
  <img src="https://img.shields.io/badge/Dataset-COCO%202017-B65CFF?style=for-the-badge&labelColor=050607"/>
  <img src="https://img.shields.io/badge/GPU-Tesla%20T4-1FC8FF?style=for-the-badge&logo=nvidia&logoColor=white&labelColor=050607"/>
  <a href="https://colab.research.google.com/github/HilalMemisoglu/coco-head-autolabel/blob/main/coco_head_autolabel.ipynb">
    <img src="https://img.shields.io/badge/Open%20in-Colab-B65CFF?style=for-the-badge&logo=googlecolab&logoColor=white&labelColor=050607"/>
  </a>
</p>

<b>COCO has person boxes but no head boxes. This project adds them automatically.</b><br/>
My own head detector labels every COCO image with people, rules filter the mistakes, and two manual checks measure how good the labels are.

</div>

<br/>

<p align="center">
  <img src="results/samples.png" width="100%"/>
</p>
<p align="center"><sub>Green = accepted, yellow = needs review</sub></p>

## Highlights

<table align="center">
  <tr>
    <td align="center" width="33%"><h1>66,808</h1><sub>COCO images processed, 0 failed</sub></td>
    <td align="center" width="33%"><h1>244,590</h1><sub>head labels on 51,645 images</sub></td>
    <td align="center" width="33%"><h1>~91%</h1><sub>of labels correct, checked by hand</sub></td>
  </tr>
</table>

## How it works

```mermaid
flowchart LR
    A[COCO 2017<br/>images with people]:::data --> B[Head detector<br/>YOLO11s]:::model
    B --> C{Inside a COCO<br/>person box?}:::check
    C -->|no| R[reject]
    C -->|yes| D{conf ≥ 0.5 or<br/>face keypoint inside?}:::check
    D -->|yes| ACC[accept]:::model
    D -->|no| REV[review]
    ACC --> L[YOLO label files]:::data
    REV --> L

    classDef data fill:#1FC8FF,stroke:#1FC8FF,color:#050607
    classDef check fill:#B65CFF,stroke:#B65CFF,color:#ffffff
    classDef model fill:#050607,stroke:#1FC8FF,color:#1FC8FF
```

1. **Detect:** the head detector from my [head-detection-yolo11](https://github.com/HilalMemisoglu/head-detection-yolo11) project (100-epoch model) runs on every COCO image that contains a person, with a low confidence threshold (0.25).
2. **Filter with COCO's own annotations:**
   - A box whose centre is not inside any (slightly enlarged) COCO person box is **rejected**: a head cannot float in the air.
   - A box with confidence ≥ 0.5, or with a COCO face keypoint (nose, eye or ear) inside it, is **accepted**.
   - Everything else is marked **review**.
3. **Write labels:** accepted and review boxes are saved as YOLO `.txt` files, one per image.
4. **Measure quality:** recall against COCO face keypoints, and precision by checking random boxes by hand.

## Results

<p align="center">
  <img src="results/stats.png" width="95%"/>
</p>

| Status | Boxes | Precision (100 random boxes checked by hand) |
|:--|--:|:--:|
| ✅ accept | 194,910 | **95%** |
| 🟡 review | 49,680 | 77% |
| ❌ reject | 28,668 | not used |
| **Labels written** | **244,590** | **~91% overall** |

**Recall check:** COCO marks the nose, eyes and ears of many people. Of the **132,858** people with at least one visible face keypoint, **111,104 (83.6%)** got a head box.

> [!TIP]
> **Which labels to use:** for clean training data, keep only the **accept** boxes (95% correct). Adding the **review** boxes gives 49,680 more labels, but lowers overall precision to about 91%. Review boxes are best checked by hand before training.

<details>
<summary><b>🔍 The two manual checks</b></summary>
<br/>

100 random boxes from each group, cropped with some context around them. I counted the crops where the box is not a head.

**Accept (5 of 100 wrong):**
<img src="results/accept_check.png" width="100%"/>

**Review (23 of 100 wrong):** typical mistakes are round objects (balls, balloons), patterns and dark or very blurry regions.
<img src="results/review_check.png" width="100%"/>

</details>

## Run it

1. Click **Open in Colab** above and select a T4 GPU.
2. Put your own head detection weights in Google Drive and set `MODEL` in the first cell.
3. Run the cells in order. Images are downloaded and deleted in chunks of 1,000, so the whole run fits in Colab's disk, and an interrupted run continues where it stopped. The full run takes about 45–50 minutes.

Outputs: `all_boxes.csv` (every box with its status), YOLO label files, `summary.json` and the charts above.

## Limitations

- **Precision is estimated from 100 boxes per group**, so each number is approximate (roughly ±5 to ±8 points).
- **The recall check only covers people whose face keypoints are annotated.** People seen from behind, or heads hidden by objects, are not measured.
- **The model weights and the label files are not shared here.** The detector was trained during my internship. The code works with any YOLO head detection model.

## Credits

Images and person annotations: [COCO 2017](https://cocodataset.org) (CC BY 4.0 annotations; images from Flickr under their own licenses). Images are downloaded at run time and are not stored in this repo.

<br/>

<div align="center">

**Hilal Memişoğlu** · Software Engineering @ Istanbul Aydın University

<a href="https://github.com/HilalMemisoglu"><img src="https://img.shields.io/badge/GitHub-HilalMemisoglu-1FC8FF?style=flat-square&logo=github&labelColor=050607"/></a>
<a href="https://www.linkedin.com/in/hilal-memisoglu-72142b305"><img src="https://img.shields.io/badge/LinkedIn-Hilal%20Memisoglu-B65CFF?style=flat-square&logo=linkedin&labelColor=050607"/></a>

</div>
