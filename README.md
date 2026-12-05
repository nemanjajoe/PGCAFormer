# PGCAFormer

**PGCAFormer: A Point Group Cross Attention Transformer Network for LiDAR Semantic Segmentation**

Ruixin Yang  
National Graduate College for Elite Engineers, Central South University

## Overview

PGCAFormer is a LiDAR-camera fusion network for point cloud semantic segmentation.
It combines a Point Transformer v3 (PTv3) point encoder, a DINOv2 visual encoder,
and a four-stage cascaded PGCA Transformer decoder to progressively integrate
visual information into multi-scale point features.

The method includes:

- **Point-conditioned visual gating (PC-VG):** jointly uses point features and
  aligned visual features to generate channel-wise gates for visual features.
- **Point group cross-attention (PGCA):** performs cross-attention within local
  point groups. Queries come from point features, keys from concatenated point
  and visual features, and values from visual features.
- **Cascaded multi-scale fusion:** integrates visual features at four decoder
  stages and combines stage-wise predictions at the finest point resolution.

The manuscript evaluates PGCAFormer on nuScenes and SemanticKITTI.

## Publication and Release Status

The paper has not yet been published. This repository currently serves as the
project's public information page.

**Source code and model weights will remain private until the paper is published.**
Training and evaluation configurations, scripts, installation instructions, and
checkpoint download links are not included in this initial repository.

Release details and the applicable software and model licenses will be announced
here after publication. No release date has been set.

## Paper and Citation

The paper link and citation information will be added when publicly available.

## License

All rights are reserved for the original materials in this initial repository.
No open-source software or model license is granted at this stage. See
[LICENSE](LICENSE) for the current rights notice.

Third-party materials retain their respective licenses. Any future code or model
release will state its applicable licensing terms separately.

## Contact

Please use this repository's GitHub Issues for project questions and release
inquiries.
