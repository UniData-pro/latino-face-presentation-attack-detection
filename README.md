# Latino Face Presentation Attack Detection Dataset: 3,402 Videos of 3 People
A face liveness detection dataset of **3,402 videos** of **3 Latino people** (2 women, 1 man, ages 32–34). Each person is recorded **without attacks (genuine sessions)** and in **14–16 presentation attack scenarios**: 2D printed masks, silicone masks, and replay of the person's video on a phone, tablet, monitor or laptop. Built for training and testing **face anti-spoofing (PAD)** models against **iBeta Level 2** requirements (ISO/IEC 30107-3).

**[Get the full dataset](https://unidata.pro/datasets/latino-face-presentation-attack-detection/?utm_source=github&utm_medium=referral&utm_campaign=latino-face-presentation-attack-detection)**

## Example

![latino-pad-example-237S](https://cdn-uploads.huggingface.co/production/uploads/66b9a1accb3c168701cb4c5a/DVTKv5Z9uvDh6XK9Jslw9.jpeg)

One person from the preview: a video without attacks and 15 attack scenarios.

## Dataset at a Glance

| Characteristic | Data |
|---|---|
| Videos | 3,402 (MP4, MOV) |
| People | 3 |
| Videos per person | 1,018–1,216 (mean 1,134) |
| Scenarios per person | 15–17 (no attack + 14–16 attacks) |
| Gender | 2 women, 1 man |
| Age | 32–34 (median 33) |
| Ethnicity | Latino |
| Capture devices | 3 smartphones: Samsung Galaxy A53, iPhone 14, OPPO A18 |
| Replay devices | 10 phones, tablets, laptops and monitors |
| Recording conditions | 8 backgrounds, 6 camera positions, 2 shooting distances; wigs, glasses, beards, scarves, hoods, hats |
| Collection | Recorded by the Unidata team in a rented studio |

## Attack Scenarios

| Group | Scenarios | Share of videos |
|---|---|---|
| No attack | 1 | 18.5% |
| 2D masks | 10: on a table, wrapped around a cylinder, on a stand, worn by a person with or without eye cutouts, with printed attributes, with voluminous face parts; some recorded on a second device | 41.6% |
| Replay attacks | 4: phone, tablet, monitor, laptop | 28.2% |
| Silicone masks | 2: main and second device (recorded with 2 of the 3 people) | 11.6% |

## Statistics

![latino-pad-statistics](https://cdn-uploads.huggingface.co/production/uploads/66b9a1accb3c168701cb4c5a/99fsCO6HntbrKTuen4Tft.png)

## Metadata

| Field | Description |
|---|---|
| id_person | Person ID. Person-level fields (gender, age, ethnos) are the same in all videos of one person |
| gender | Gender: female, male |
| age | Age in years |
| ethnos | Ethnicity: Latinos |
| attack_number | Scenario code: 1 = no attack, 2.2–12.1 = attack scenarios |
| attack_name | Scenario description |
| video | Video number; matches the last part of the file name |
| background | Background behind the person or mask (8 values: fabrics, photo backgrounds, brick wall, wallpaper); N/A for replay on a monitor or laptop |
| camera_position | Straight, At eye level, Above, From below, On the left, On the right |
| view | Shooting distance: Close, Very close |
| paper | Paper of the printed mask: Matte, Glossy; N/A for other scenarios |
| attributes | Wig, Glasses, Beard, Scarf, Hood, Hat with the item number, joined with "+"; "Without attributes" if none |
| light | Lighting color in selected 2D mask scenarios: Cold, Warm; N/A otherwise |
| capture_device | Smartphone that recorded the video |
| demo_device | Screen that showed the replayed video; N/A for non-replay scenarios |

## Preview Structure

The preview contains 17 videos of 1 person: all 17 scenarios for person 237S, including silicone masks.

- `237S/` — videos of one person
- File name: `{scenario}__{person}_{video}`, e.g. `8_2__237S_1055.mov` — scenario 8.2 (silicone mask), person 237S, video 1055
- `latino_pad_sample_metadata.csv` — metadata, one row per video

## Use Cases

- Liveness detection and face anti-spoofing for eKYC and remote onboarding
- Pre-certification testing of PAD algorithms for iBeta Level 2 / ISO/IEC 30107-3 (APCER, BPCER). The dataset alone does not establish certification
- Detection of 2D mask, silicone mask and replay attacks
- Robustness checks across smartphones, backgrounds, camera angles and wearable attributes

## 💵 Buy the Dataset

This is a limited preview of the data. To access the full dataset, [contact us](https://unidata.pro/datasets/latino-face-presentation-attack-detection/?utm_source=github&utm_medium=referral&utm_campaign=latino-face-presentation-attack-detection) to discuss your requirements and pricing.

## Similar Datasets

- [iBeta Level 1 Dataset](https://unidata.pro/datasets/ibeta-level-1-video-attacks/?utm_source=github&utm_medium=referral&utm_campaign=latino-face-presentation-attack-detection)
- [iBeta Level 2 Dataset](https://unidata.pro/datasets/ibeta-level-2-video-attacks/?utm_source=github&utm_medium=referral&utm_campaign=latino-face-presentation-attack-detection)
- [Anti-Spoofing Real Videos Dataset](https://unidata.pro/datasets/face-anti-spoofing/?utm_source=github&utm_medium=referral&utm_campaign=latino-face-presentation-attack-detection)
- [Synthetic Passports Dataset](https://unidata.pro/datasets/synthetic-passports/?utm_source=github&utm_medium=referral&utm_campaign=latino-face-presentation-attack-detection)
- [Asian Face Presentation Attack Detection Dataset](https://unidata.pro/datasets/asian-face-presentation-attack-detection/?utm_source=github&utm_medium=referral&utm_campaign=latino-face-presentation-attack-detection)
- [African Face Presentation Attack Detection Dataset](https://unidata.pro/datasets/african-face-presentation-attack-detection/?utm_source=github&utm_medium=referral&utm_campaign=latino-face-presentation-attack-detection)

## 🌐 [UniData](https://unidata.pro/datasets/latino-face-presentation-attack-detection/?utm_source=github&utm_medium=referral&utm_campaign=latino-face-presentation-attack-detection) provides high-quality datasets, content moderation, data collection and annotation for your AI/ML projects
