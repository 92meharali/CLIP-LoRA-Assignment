# CLIP LoRA Fine-Tuning Assignment

This repository contains the completed LoRA-only CLIP fine-tuning submission for Assignment 4.

## Scope

The notebook follows the odd-roll-number LoRA option. It evaluates frozen pretrained CLIP, applies LoRA to the `q_proj` and `v_proj` attention projections in both the vision and text encoders, and evaluates retrieval on a held-out Flickr8k split. Full-model fine-tuning was intentionally not run and no full fine-tuning values are invented.

## Contents

- `Assignment_4_LoRA_bcs23087.ipynb` — executed experiment, explanations, results, and optional plot-export cell.

## Reproduction notes

The notebook expects Flickr8k images and captions under the configured Google Drive path. It uses CLIP ViT-B/32, one reproducibly selected caption per image, image-disjoint splits, a 1,000-image training subset, and three LoRA epochs. The LoRA adapter checkpoint is intentionally not committed because it is a generated binary artifact; it can be saved to Google Drive using the notebook's checkpoint cell.

## Recorded result

LoRA improved all four held-out retrieval metrics over frozen CLIP. The notebook contains the numerical comparison table and cells for exporting loss, retrieval, and resource plots.
