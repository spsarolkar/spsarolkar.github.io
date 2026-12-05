---
layout: page
title: Indian Sign Language Translation
description: Compare BiLSTM, offline Transformer and streaming Transformer predictions on Indian Sign Language clips from the corrected INCLUDE split.
img: assets/projects/ISL/ISL-Thumbnail.png
importance: 3
category: work
tech_stack:
  - Swift / MLX
  - Apple Vision
  - Transformer
  - Python
  - TensorFlow
  - OpenPose
  - LSTM
giscus_comments: true
---

SignLanguageTranslate explores recognition of Indian Sign Language (ISL), from an IISc capstone using OpenPose and an LSTM to an iPad application that extracts Apple Vision keypoints and trains Transformer classifiers on device with MLX Swift.

<section id="corrected-models" aria-labelledby="corrected-title">
  <h2 id="corrected-title">Three models on 387 held-out sign clips</h2>
  <p>Which model recognizes a sign best once a clip ends, and how soon can it make a trustworthy prediction? I trained three fresh classifiers on the same corrected INCLUDE split. The offline Transformer led on complete clips; the streaming model often committed too early.</p>
  <p><a class="btn btn-primary" href="{{ '/include-three-models/index.html' | relative_url }}">Compare the three models</a></p>
  <p>Play one of three held-out clips to see the reference sign, each model’s saved predictions and the streaming decision timeline. The reference labels are Pen, School and you. All three clips were selected before evaluation.</p>
  <div class="table-responsive">
    <table class="table table-sm">
      <caption>Isolated Indian Sign Language recognition on the corrected clip-level test set</caption>
      <thead><tr><th scope="col">Model</th><th scope="col">Top-1</th><th scope="col">Top-5</th><th scope="col">Macro-F1</th></tr></thead>
      <tbody>
        <tr><th scope="row">BiLSTM</th><td>330/387 (85.27%)</td><td>96.64%</td><td>0.840</td></tr>
        <tr><th scope="row">Offline Transformer</th><td>356/387 (91.99%)</td><td>98.45%</td><td>0.910</td></tr>
        <tr><th scope="row">Streaming Transformer</th><td>346/387 (89.41%)</td><td>98.71%</td><td>0.884</td></tr>
      </tbody>
    </table>
  </div>
  <p>The streaming model checked every 250 ms and committed after three consecutive matching predictions. Its <strong>first commitment was correct on 203 clips and wrong on 179</strong>. It made no commitment on five. The median first decision came 1.25 seconds into the recording. These measurements come from saved keypoints; live iPad latency remains unmeasured.</p>
  <figure>
    <picture>
      <source media="(max-width: 575px)" srcset="{{ '/assets/projects/ISL/three-models/demo-phone.png' | relative_url }}">
      <img class="img-fluid rounded" src="{{ '/assets/projects/ISL/three-models/demo-desktop.png' | relative_url }}" alt="Saved-clip comparison with video playback, predictions from three models and a streaming decision timeline" loading="lazy">
    </picture>
    <figcaption>Model outputs from the tested comparison. The <a href="{{ '/include-three-models/index.html' | relative_url }}#credits">demo credits</a> identify the source clips and their terms.</figcaption>
  </figure>
  <p>The split contains 3,384 training, 486 validation and 387 test clips across 262 signs. Each model trained once on the Mac and used the checkpoint with the lowest validation loss. Each sign has one or two test clips. Signer independence is unverified.</p>
  <figure>
    <img class="img-fluid rounded" src="{{ '/assets/projects/ISL/three-models/learning-curves.png' | relative_url }}" alt="Measured training and validation curves for the BiLSTM, offline Transformer and streaming Transformer" loading="lazy">
    <figcaption>Learning curves for the three runs. Validation selected epochs 117, 60 and 62 respectively.</figcaption>
  </figure>
</section>

<section id="demo" aria-labelledby="current-demo-title">
  <h2 id="current-demo-title">Earlier Hugging Face demo</h2>
  <p>The earlier Space compares rolling and causal Transformer checkpoints on a historical validation panel of 720 clips. Its videos, scores and checkpoints predate the corrected benchmark above.</p>
  {% include sign_language_demo.liquid collapsible=true %}
</section>

<section id="model-and-data" aria-labelledby="model-data-title">
  {% assign aligned_release = site.data.sign_language_dataset.datasets | first %}
  <h2 id="model-data-title">The earlier Space and its data</h2>
  <p>The Space is configured for the latest uploaded inference artifacts in my <strong>isl-transformer-mlx</strong> repository: the rolling Transformer at epoch 31 and the causal Transformer at epoch 102. Both use the same saved Apple Vision validation inputs. The Space reports final accuracy and wrong early confirmations separately.</p>
  <ol class="sign-model-flow" aria-label="Earlier Transformer demo pipeline">
    <li><strong>INCLUDE videos</strong>Public sample clips provide the source playback.</li>
    <li><strong>Apple Vision poses</strong>Saved body and hand keypoints provide the model input.</li>
    <li><strong>Two Transformers</strong>The Hugging Face server runs the uploaded rolling and causal checkpoints.</li>
    <li><strong>Inspect predictions</strong>Compare the expected sign, final guess and early confirmations.</li>
  </ol>
  <div class="sign-data-links">
    <a href="https://huggingface.co/datasets/{{ aligned_release.repository | escape }}/tree/{{ aligned_release.revision | escape }}">Browse aligned v2 video dataset</a>
    <a href="#dataset-analysis">Explore v2 clip counts</a>
    <a href="https://huggingface.co/datasets/ai4bharat/INCLUDE">Original INCLUDE dataset and attribution</a>
    <a href="https://huggingface.co/spaces/spsarolkar/SignLanguageTranslate/tree/main">Demo source and evaluation contract</a>
  </div>
  <p>The <a href="https://huggingface.co/spsarolkar/isl-transformer-mlx">model repository (private)</a> and <a href="https://huggingface.co/datasets/spsarolkar/AI4Bharat-INCLUDE-keypoints">keypoint dataset (private)</a> require owner access. The public demo loads them on the Hugging Face server; visitors can use it without a token or access to the private repositories.</p>
  <p>This demo uses saved poses for isolated-sign recognition. It does not process a visitor’s camera or uploaded video. The validation panel was also used for checkpoint selection, so its scores describe that panel rather than an independent test set; signer independence is unverified. The source-video repository’s splits and the saved iPad validation split are labeled separately inside the demo.</p>
</section>

{% include sign_language_dataset.liquid %}

<details class="sign-legacy-analysis" markdown="1">
<summary>Original IISc capstone and archived dataset charts</summary>

## Original IISc capstone

The original system used OpenPose to extract body and hand keypoints from video frames, then passed the sequence to a TensorFlow LSTM classifier. The diagrams, dataset notes and model definition below document that earlier implementation.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/projects/ISL/openpose_keypoints.png" title="OpenPose Keypoints" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

We preprocessed each frame’s keypoints into a flat vector and stacked them across time to form the network input. The LSTM learned to classify the motion sequence into a sign label.

<div class="caption">
  Historical capstone pipeline: video frames → OpenPose keypoints → LSTM → sign label.
</div>
<div class="row justify-content-sm-center">
  <div class="col-sm-8 mt-3 mt-md-0">
    {% include figure.liquid path="assets/projects/ISL/ISL_Data_Flow_Diagram.jpg" title="Model Architecture: OpenPose → LSTM → Text" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  The original OpenPose and LSTM data flow, retained for the capstone’s implementation history.
</div>

## Historical dataset analysis

These figures are retained from the original capstone notes. The summary and category table report different historical video totals. See [INCLUDE v2 dataset counts](#dataset-analysis) for the current split and coverage.

| Characteristic       |  Details  |
| :------------------- | :-------: |
| Categories           |    15     |
| Words                |    263    |
| Videos               |   4292    |
| Avg Videos per Class |   16.3    |
| Avg Video Length     |   2.57s   |
| Min Video Length     |   1.28s   |
| Max Video Length     |   6.16s   |
| Frame Rate           |  25 fps   |
| Resolution           | 1920x1080 |

### Size of each category

| Category           | Number of Classes | Number of Videos  |
| :----------------- | :---------------: | :---------------: |
| Adjectives         |        59         |        791        |
| Animals            |         8         |        166        |
| Clothes            |        10         |        198        |
| Colours            |        11         |        222        |
| Days and Time      |        22         |        306        |
| Greetings          |         9         |        185        |
| Means of Transport |         9         |        186        |
| Objects at Home    |        27         |        379        |
| Occupations        |        16         |        225        |
| People             |        26         |        513        |
| Places             |        19         |        399        |
| Pronouns           |         8         |        168        |
| Seasons            |         6         |        85         |
| Society            |        23         |        324        |
|                    |  Categories# 263  | Total Videos-4287 |

### Original LSTM model structure

```python
    translation_model = Sequential()
    translation_model.add(Input(shape=((20, 156))))
    translation_model.add(keras.layers.Masking(mask_value=0.))
    translation_model.add(BatchNormalization())
    translation_model.add(Bidirectional(LSTM(32, recurrent_dropout=0.2, return_sequences=True)))

    translation_model.add(Dropout(0.2))
    translation_model.add(Bidirectional(LSTM(32, recurrent_dropout=0.2)))

    translation_model.add(keras.layers.Activation('elu'))
    translation_model.add(Dense(32, use_bias=False, kernel_initializer='he_normal'))

    translation_model.add(BatchNormalization())
    translation_model.add(Dropout(0.2))
    translation_model.add(keras.layers.Activation('elu'))
    translation_model.add(Dense(32, kernel_initializer='he_normal',use_bias=False))

    translation_model.add(BatchNormalization())
    translation_model.add(keras.layers.Activation('elu'))
    translation_model.add(Dropout(0.2))
    translation_model.add(Dense(len(list(expression_mapping.keys())), activation='softmax'))
    isl_translator=ISLSignPosTranslator(bodypose_25_model(),handpose_model(), translation_model)
```

Total params: 82,679 (322.96 KB)
Trainable params: 82,239 (321.25 KB)
Non-trainable params: 440 (1.72 KB)

### Videos processed per category

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/projects/ISL/isl_videos_processed_per_category.png" title="Videos processed per category" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

### Videos count per label

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/projects/ISL/isl_video_count_per_label.jpg" title="Count of videos per Label" class="img-fluid rounded z-depth-1" %}
  </div>
</div>

### Historical training logs

[Original TensorBoard location](https://huggingface.co/cdsteameight/ISL-SignLanguageTranslation/tensorboard) — retained as a historical reference; it is not the current Transformer demo.

</details>

### What changed since the capstone

- The current application uses Apple Vision keypoints and on-device MLX Swift training.
- The public Space compares uploaded rolling and causal Transformer checkpoints on the same saved validation clips.
- Visitors can inspect available source videos, prediction timelines and validation exports, or run inference on a selected clip.

### Next steps

Continuous signing, broader data coverage and independently qualified evaluation remain areas for further work. The isolated-sign demo does not establish sentence translation or general-purpose real-world recognition.
