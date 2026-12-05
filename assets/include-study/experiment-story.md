# What changed a sign prediction?

We started with saved Apple Vision measurements and three trained classifiers of isolated Indian Sign Language signs. The question was whether the models used the path of the hands, the layout of fingers around each wrist, or both. Every experiment here runs on the existing Mac data.

## First we counted what the models could see

The corrected dataset contains 4,257 clips, 273,515 recorded pose frames and 262 signs grouped into 15 categories. The counts are 3,384 training, 486 validation and 387 held-out test clips. The stored poses are 40 milliseconds apart. The median clip lasts 2.44 seconds in training and validation, and 2.40 seconds in test, measured from first to last pose. Validation included 85.3% of potential body points, 92.2% of left-hand points and 88.7% of right-hand points with positive tracking confidence. Those percentages describe detected slots across all frames. They are distinct from prediction confidence.

All labels occur in every split. Training support ranges from two to 18 clips per sign. On test, 137 signs appear once and the other 125 appear twice. The manifest supplies no signer identity, and the pose records have no recorded extractor revision. A new-signer evaluation and a versioned extractor are important before broader claims. The neck-or-nose fallback used by the models had at least one available anchor in every recorded frame.

## Then we changed one part of the movement

We replayed the original frozen checkpoints on all 486 validation recordings. All 1,458 original predictions matched the earlier recorded replay exactly. In one intervention we pinned both tracked hand wrists at their first observed location relative to the body anchor, allowing the fingers to keep changing relative to the wrist. In another we kept the wrist paths intact and held each hand landmark’s shape relative to its wrist at its first observed offset. This also removes changes in orientation. Frames, reported confidence and missing measurements were preserved. The separate body wrist landmarks were left alone in those two tests.

| Correct answers out of 486 validation clips | BiLSTM | Offline Transformer | Streaming Transformer at clip end |
|---|---:|---:|---:|
| Unchanged recording | 412 | 446 | 438 |
| Both detected hand wrists fixed at their initial positions | 8 | 10 | 19 |
| Both hand layouts around the wrists fixed | 95 | 105 | 110 |
| Both hands held at average wrist positions, hand-to-body-wrist offsets preserved | 22 | 40 | 64 |
| Only redundant body wrists moved to average locations | 384 | 420 | 412 |
| Observed wrist paths played in reverse order, hand layouts stay in chronological order and matching body wrists move with each hand | 113 | 139 | 169 |

The reverse-order control preserves every observed wrist position, but presents it at another point in the movement. The sharp loss suggests that timing of location relative to hand layout and the rest of the body matters to these checkpoints. Artificially fixing or reversing a hand can look anatomically strange, and the average/reversal controls use clip-end information. The results describe model dependence on these recordings. A qualified signer can assess the linguistic interpretation. The result for the offline Transformer when fixing just the named right wrist was 29 correct, versus 241 when fixing just the left wrist. The detector’s left and right labels alone do not establish a signer’s dominant hand.

For 32 validation labels the offline Transformer recognized one recording but missed another. Within those matched signs, the missed recording was a median 0.38 seconds shorter and its right-hand tracking coverage was a median 0.10 percentage points higher. Across this small cohort, blanket hand-tracking failure did not account for the errors. Signer, capture conditions and timing could all contribute. These paired recordings would be a useful place to collect more examples with known signers.

## Would mild augmentation help?

We wrote the comparison and acceptance criteria before fitting. Two private, sequential fine-tunes began with identical offline Transformer weights. Each used the same 3,384 training clips, seed, optimizer, batches and four extra epochs. One arm used the standard inputs. The other scaled the spatial coordinates by a random factor between 0.90 and 1.10 and applied a mild monotone time warp. The warp preserves ordering and endpoints and changes the original sampled position by at most about 2.3 steps out of 60. Neither operation mirrors a hand or swaps a label. Simulated changes are an engineering hypothesis and need confirmation on real signed examples.

| Final results on 486 original validation clips | Correct | Cross-entropy loss |
|---|---:|---:|
| Existing checkpoint | 446 | 0.295 |
| Four more epochs with original inputs | 453 | 0.241 |
| Four more epochs with mild scale and time augmentation | 451 | 0.242 |

The augmentation arm gained five answers over the starting checkpoint. Relative to the matched fine-tune, it recovered one and lost three. Under the four simulated scale or timing stresses, its average was 451.0 correct versus 449.75 for the matched control. The clean-validation promotion rule required five additional correct answers over both comparison arms, equal or lower loss, and a stress average at least as high. The augmentation failed the clean comparison. We kept the deployed weights and tested no candidate on the held-out test clips. A single seed and a validation set already used for model selection make these exploratory results.

## What we do with this result

Preserve both wrist paths and within-hand motion in the next representation. Compare a model with explicit wrist trajectory and hand-relative coordinates against the existing features, using matched seeds, compute and selection criteria on training and validation. Measure ordinary fine-tuning separately. Collect authorized new-signer examples at different speeds, signing styles, camera distances and hand visibility. Evaluate natural variations, recording failures as well as improvements. These experiments are independent of physical iPad testing.

The [original INCLUDE dataset description](https://github.com/AI4Bharat/sign-language.ai4bharat.org/blob/master/docs/INCLUDE.md), [word-level video recognition comparison](https://openaccess.thecvf.com/content_WACV_2020/papers/Li_Word-level_Deep_Sign_Language_Recognition_from_Video_A_New_Large-scale_WACV_2020_paper.pdf) and [signer-independent challenge](https://openaccess.thecvf.com/content/CVPR2021W/ChaLearn/papers/Sincan_ChaLearn_LAP_Large_Scale_Signer_Independent_Isolated_Sign_Language_Recognition_CVPRW_2021_paper.pdf) informed the evaluation questions. The counts and intervention results above are measured on our pinned release.
