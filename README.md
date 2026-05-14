# UTKFace Child Check POC sample

Sample of **1,500 images** from the public [UTKFace dataset](https://susanqq.github.io/UTKFace/) (ages 4–13), used as ground-truth reference to validate Legitimuz's Child Check rule against AWS Rekognition `DetectFaces` age estimation.

## File naming

Original UTKFace convention: `{age}_{gender}_{race}_{timestamp}.jpg.chip.jpg`

Example: `8_0_2_20170116181006057.jpg.chip.jpg` → age 8, gender 0 (male), race 2.

## Age distribution

| Age | Count |
|---:|---:|
| 4 | 260 |
| 5 | 181 |
| 6 | 123 |
| 7 | 126 |
| 8 | 249 |
| 9 | 160 |
| 10 | 143 |
| 11 | 60 |
| 12 | 121 |
| 13 | 77 |
| **Total** | **1,500** |

## License

UTKFace is released by AICIP, University of Tennessee, under a non-commercial research license. This repo redistributes a subset strictly for internal POC purposes.

## Source

- Original dataset: https://susanqq.github.io/UTKFace/
- Mirror used: https://huggingface.co/datasets/py97/UTKFace-Cropped
