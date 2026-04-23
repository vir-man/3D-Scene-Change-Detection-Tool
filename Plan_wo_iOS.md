# 3D Scene Change Detection Tool — Implementation Plan

**Version:** 0.1 (draft, living document)
**Owner:** Solo developer
**Scope:** v0 — single-room inspection / scene verification

---

## 1. Executive Summary

A desktop tool that scans a scene in two sessions and produces a report identifying which objects were **removed**, **moved**, **rotated**, **added**, or **unchanged** between the two scans. Hybrid tagging: an open-vocabulary detector proposes objects, the user confirms and names them in a simple UI.

This document is the living spec. Treat phased deliverables as commitments; treat numbers (thresholds, timelines) as starting points to refine against real data.

---

## 2. Scope Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Primary use case | Inspection / scene verification | Drives need for auditable per-object reporting; accuracy matters more than speed |
| Hardware (v0) | Intel RealSense D455 on a tripod | Solo-dev friendly, all-Python stack, tripod gives near-free registration |
| Hardware (v1+) | Add iPhone/iPad LiDAR ingestion | Mobility when the core pipeline is proven |
| Tagging | Hybrid — auto-detect, user corrects/names | No training data needed; user teaches vocabulary per scene |
| Scale | Single room | Multi-room registration adds cost ≈ everything else combined |
| Deployment | Single-user desktop tool | No auth, no cloud, no multi-tenancy for v0 |

---

## 3. v0 Scope: Keep vs. Cut

**Keep:**
- RealSense RGBD capture via `pyrealsense2`
- Open3D-based registration (ICP with fiducial marker fallback)
- Off-the-shelf detection (Grounding DINO + SAM2, zero training)
- 2D-mask-to-3D-OBB lifting
- Hybrid tagging UI (Streamlit)
- Cross-session object matching via visual embeddings
- Change classification: unchanged / moved / rotated / removed / added
- Voxel-occupancy-aware removal classification (critical for trust)
- Single HTML report with Three.js side-by-side viewer

**Cut (explicitly deferred):**
- Native mobile capture app
- Multi-user, authentication, cloud backend
- PDF export
- Fine-tuned ML models
- Polished React/Three.js UI (Streamlit is fine for v0)
- Multi-room support
- Real-time capture feedback beyond what RealSense SDK provides

---

## 4. Architecture

Six stages, all in Python, all composable via CLI:

1. **Capture** — RGBD + camera intrinsics + per-frame extrinsics saved to a session folder.
2. **Registration** — Align session 2 into session 1's coordinate frame. ICP first, fiducial fallback.
3. **Auto-detect + tag** — Detector runs on keyframes; 2D masks lifted to 3D OBBs; clustered across keyframes into persistent object instances; user confirms/renames in UI. Session 1's confirmed output becomes the canonical **object library** for the scene.
4. **Cross-session matching** — Detect in session 2, match to the library via visual embedding similarity + position sanity.
5. **Change classification** — Per matched pair, compute translation + symmetry-aware rotation delta, compare to per-object thresholds. Voxel-occupancy check for removals.
6. **Report** — HTML with embedded Three.js side-by-side viewer, color-coded change list, before/after thumbnails.

---

## 5. Tech Stack

| Layer | Choice |
|---|---|
| Language | Python 3.11+ |
| Capture | `pyrealsense2` |
| 3D processing | `open3d` |
| Detection | `transformers` (Grounding DINO, SAM2), `ultralytics` as alt |
| Embeddings | DINOv2 via `transformers` |
| Computer vision | `opencv-python` (ArUco detection) |
| Tagging UI | `streamlit` |
| Storage (v0) | Local filesystem + SQLite |
| Report viewer | Static HTML + Three.js (CDN) |

---

## 6. Phased Plan (7 weeks full-time; 2× for evenings-and-weekends)

### Week 1 — Hardware + baseline
- Hardware arrives and works
- Capture script produces a consistent session bundle
- **Noise floor measured** (5 identical scans of static scene, measure drift of known objects). This single number calibrates every threshold downstream.

### Week 2 — Registration
- ICP pipeline with validation gates (`fitness`, `inlier_rmse`)
- ArUco fiducial fallback wired in
- Tested on featureless scenes and symmetric scenes — known failure modes confirmed or mitigated

### Week 3 — Auto-detection + 3D lifting
- Grounding DINO + SAM2 integrated
- 2D mask → 3D OBB lifting via PCA
- Keyframe-level detection clustered into persistent object instances
- Depth-validity check for transparent/reflective object detection

### Week 4 — Tagging UI
- Streamlit app: list detections, confirm/rename/delete, add missed objects, mark orientation-agnostic
- Session 1 output becomes canonical object library
- Prompt list stored per scene

### Week 5 — Cross-session matching + change classification
- Visual embedding (DINOv2) + position-based matching
- Translation + symmetry-aware rotation deltas
- Per-object threshold calibration workflow
- Voxel-occupancy removal classification

### Week 6 — Report generation
- HTML report with Three.js side-by-side viewer
- Color-coded change list with per-object before/after crops
- Threshold overrides surfaced per object

### Week 7 — Buffer
- For the thing you underestimated. Statistically: registration on a scene that passed initial testing.

---

## 7. Week 1 Concrete Checklist

1. Order Intel RealSense D455 (~$420) and a mid-sized tripod (~$60).
2. Set up Python env:
   ```
   pyrealsense2 open3d ultralytics transformers streamlit
   opencv-python scikit-learn numpy scipy
   ```
3. Clone Intel's RealSense examples repo for reference.
4. Write `capture.py --session <name>` that saves:
   - RGBD frames (30-60 seconds of slow tripod-head arc sweep)
   - Camera intrinsics
   - Per-frame extrinsics (from RealSense's T265 if available, else identity; tripod makes this OK)
5. Print and laminate 4× ArUco 5×5 markers (~15cm); mount 2 on walls, 2 on permanent surfaces.
6. Scan the same desk 5 times without moving anything. Compute the noise floor on a known object's centroid position and OBB orientation. **This number gates the rest of the project.**

---

## 8. Technical Deep Dive

### 8.1 Registration

**Principle:** coarse-then-fine, with validation gates, with a fiducial fallback for when geometry alone isn't enough.

```python
import open3d as o3d
import numpy as np

def register(source, target, voxel_size=0.02):
    src_down = source.voxel_down_sample(voxel_size)
    tgt_down = target.voxel_down_sample(voxel_size)
    for cloud in (src_down, tgt_down):
        cloud.estimate_normals(
            o3d.geometry.KDTreeSearchParamHybrid(radius=voxel_size*2, max_nn=30))

    # Try direct ICP first (tripod case: small delta from identity)
    result = o3d.pipelines.registration.registration_icp(
        src_down, tgt_down, voxel_size*1.5, np.eye(4),
        o3d.pipelines.registration.TransformationEstimationPointToPlane())

    if result.fitness > 0.6 and result.inlier_rmse < voxel_size*2:
        return result.transformation, "icp_direct", result.fitness

    # Fall back to global registration
    src_fpfh = o3d.pipelines.registration.compute_fpfh_feature(
        src_down, o3d.geometry.KDTreeSearchParamHybrid(radius=voxel_size*5, max_nn=100))
    tgt_fpfh = o3d.pipelines.registration.compute_fpfh_feature(
        tgt_down, o3d.geometry.KDTreeSearchParamHybrid(radius=voxel_size*5, max_nn=100))

    global_result = o3d.pipelines.registration.registration_ransac_based_on_feature_matching(
        src_down, tgt_down, src_fpfh, tgt_fpfh, True, voxel_size*1.5,
        o3d.pipelines.registration.TransformationEstimationPointToPoint(False), 4,
        [o3d.pipelines.registration.CorrespondenceCheckerBasedOnEdgeLength(0.9),
         o3d.pipelines.registration.CorrespondenceCheckerBasedOnDistance(voxel_size*1.5)],
        o3d.pipelines.registration.RANSACConvergenceCriteria(100000, 0.999))

    refined = o3d.pipelines.registration.registration_icp(
        src_down, tgt_down, voxel_size*1.5, global_result.transformation,
        o3d.pipelines.registration.TransformationEstimationPointToPlane())

    if refined.fitness > 0.5:
        return refined.transformation, "icp_global", refined.fitness
    return None, "failed", refined.fitness
```

**Validation gates:**
- `fitness` = fraction of source points with correspondences. Below 0.5 = diverged.
- `inlier_rmse` = average correspondence distance. For 2cm voxels, healthy is 0.005–0.015m. >0.04m = garbage.

**Fiducial fallback (ArUco):** When ICP fails the gates, detect ≥3 non-collinear markers in both sessions' RGB keyframes, look up 3D points via aligned depth, solve with Kabsch/Umeyama. Closed-form, no divergence. Four markers is safe; three risks underdetermined solutions.

**Failure modes to watch:**
- **Silent divergence on symmetric scenes** — square rooms can lock into a 90°-rotated false optimum. Fiducials are the only reliable fix.
- **High fitness, wrong transform** — one dominant wall aligns perfectly, rest ignored. Mitigation: visualize inlier distribution during dev.
- **Non-rigid elements** — curtains, cables, wheeled chairs pull ICP astray. Optional mitigation: coarse semantic mask of known-mobile classes excluded from the target cloud.

### 8.2 Detection + 3D Lifting

**Model stack:** Grounding DINO (boxes from text prompts) → SAM2 (refine to masks) → PCA on depth-lifted masked points (OBB).

**Prompt vocabulary matters.** DINO accuracy drops with "object" (too generic) or >30 classes (attention dilutes). Sweet spot: 10-25 scene-specific terms, built iteratively via the tagging UI, stored with the scene.

```python
import numpy as np
from sklearn.decomposition import PCA

def mask_to_obb(mask, depth, intrinsics, pose):
    """
    mask: HxW bool
    depth: HxW float (meters)
    intrinsics: (fx, fy, cx, cy)
    pose: 4x4 camera-to-world transform
    returns: dict with centroid, R (3x3), extents (3,), n_points  — or None
    """
    ys, xs = np.where(mask)
    zs = depth[ys, xs]
    valid = (zs > 0.1) & (zs < 5.0)  # D455 reliable range
    xs, ys, zs = xs[valid], ys[valid], zs[valid]
    if len(zs) < 50:
        return None

    # Outlier rejection on depth (MAD-based)
    med = np.median(zs)
    mad = np.median(np.abs(zs - med))
    keep = np.abs(zs - med) < 3 * 1.4826 * mad
    xs, ys, zs = xs[keep], ys[keep], zs[keep]

    fx, fy, cx, cy = intrinsics
    X = (xs - cx) * zs / fx
    Y = (ys - cy) * zs / fy
    pts_cam = np.stack([X, Y, zs], axis=1)
    pts_world = (pose @ np.vstack([pts_cam.T, np.ones(len(pts_cam))]))[:3].T

    centroid = pts_world.mean(axis=0)
    pca = PCA(n_components=3).fit(pts_world - centroid)
    R = pca.components_
    projected = (pts_world - centroid) @ R.T
    extents = projected.max(axis=0) - projected.min(axis=0)
    return {
        "centroid": centroid,
        "R": R,
        "extents": extents,
        "n_points": int(len(pts_world)),
    }
```

**Cross-keyframe clustering:** each keyframe yields one OBB per detected object. Merge detections across keyframes when (a) centroid distance <15cm and (b) DINOv2 embedding cosine similarity >0.85. Each cluster = one persistent object instance with averaged centroid/orientation and a representative embedding.

**Edge cases:**
- **Transparent objects** (glass, screens): depth is missing or reads through. Check ratio of valid-depth pixels inside mask; if <40%, flag as depth-unreliable.
- **Reflective surfaces**: same problem, worse (depth reads random). Same mitigation.
- **Thin objects** (cables, pens): degenerate OBB, unstable principal axis. Exclude objects with any OBB extent <2cm from rotation diff.
- **Multi-part objects** (monitor + stand): tagging UI must allow merging into single tracked entity.

### 8.3 Threshold Calibration + Change Classification

**The procedure (non-skippable):**

1. Scan a realistic target scene N=5 times without touching anything between scans.
2. Run the full pipeline on all 10 pairs (5 choose 2).
3. For each matched object in each pair, record translation delta (m) and rotation delta (°).
4. Per object, compute median, 95th percentile, max.
5. The **95th percentile is the noise floor.**

**Thresholds:**

| Band | Criterion |
|---|---|
| Unchanged | delta < noise_floor × 1.5 |
| Possibly changed (shown but flagged) | noise_floor × 1.5 ≤ delta < noise_floor × 3 |
| Definitely changed | delta ≥ noise_floor × 3 |

**Typical noise floors (RealSense D455, small room):**

| Class | Translation | Rotation |
|---|---|---|
| Large rigid (monitor, PC) | 3-5 mm | 1-2° |
| Medium (laptop, mug, book) | 5-10 mm | 2-4° |
| Small (pen, phone) | 10-20 mm | 5-10° |
| Thin / non-rigid | n/a | n/a — exclude |

Store thresholds **per object**, not scene-wide. Tagging UI surfaces overrides for critical items ("this valve matters — flag any movement >2mm").

**Rotation delta, done right:**

```python
def rotation_delta_deg(R1, R2):
    R_delta = R2 @ R1.T
    cos_angle = (np.trace(R_delta) - 1) / 2
    return float(np.degrees(np.arccos(np.clip(cos_angle, -1, 1))))
```

**Symmetry-aware rotation (PCA axes can permute/flip between scans):**

```python
from itertools import permutations, product

def symmetric_rotation_delta(R1, R2):
    best = 180.0
    for perm in permutations(range(3)):
        for signs in product([1, -1], repeat=3):
            R2_sym = R2[list(perm)] * np.array(signs)[:, None]
            if np.linalg.det(R2_sym) < 0:
                continue  # must remain a proper rotation
            best = min(best, rotation_delta_deg(R1, R2_sym))
    return best
```

Mark spherical/cylindrical objects as "orientation-agnostic" during tagging; skip rotation diff for those.

**Removal classification — voxel-occupancy gate:**

Naive logic ("no match → removed") produces phantom removals every time the inspector misses coverage. Correct approach:

Build a 5cm voxel grid per session. Label each voxel as:

- **Observed-occupied** — points landed here
- **Observed-free** — a camera ray passed through to reach a farther surface
- **Unobserved** — neither

For each session-1 object without a session-2 match, inspect voxels within its OBB in session 2:

| Voxel state pattern | Classification |
|---|---|
| All observed-free | Confirmed removed |
| Mix of free + occupied | Replaced by something else |
| Any unobserved | Unknown — exclude from report |

This one fix kills the biggest single source of false positives.

---

## 9. Risk Register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Registration silently diverges on symmetric scene | Med | High | Validation gates + ArUco fallback |
| Noise floor skipped → false-positive flood | High if skipped | Critical | Make Week 1 calibration a gate, not optional |
| Transparent/reflective objects break 3D lifting | Med | Med | Depth-validity check, flag as low-confidence |
| PCA axis permutation → phantom 90° rotations | High | Med | Symmetry-aware rotation delta |
| Incomplete session-2 coverage → phantom removals | High | High | Voxel-occupancy gate |
| Grounding DINO slow on CPU | High | Low | Cache per-session; or use any consumer GPU |
| Scope creep to multi-room | Med | Very High | Written scope decision; push back hard |
| "Let me just switch to React" temptation | Very High | High | Ship ugly. Streamlit v0 is the product. |

---

## 10. Open Questions / Deferred

- **iOS ingestion path** — Polycam/Scaniverse export format adapter (~1 week effort once core pipeline works).
- **Multi-room** — requires loop closure + possibly SLAM-grade trajectory estimation; defer until there's real demand.
- **Fine-tuned detector** — only worth it once the tool is in real use and labeled data exists as a byproduct.
- **Cloud + multi-user** — defer until >1 inspector uses the tool.
- **PDF export** — trivial once HTML report is stable (weasyprint).

---

## 11. Success Criteria for v0

1. Two scans of an unchanged scene report **zero** definite changes (noise-floor calibration works).
2. Moving a known object by 5cm or rotating it by 20° is correctly detected and classified.
3. Removing an object from a fully-scanned region is correctly classified as "removed," not "unknown."
4. Partial session-2 coverage does NOT produce phantom removals in unobserved regions.
5. End-to-end processing time for a single-room pair: <10 minutes on a laptop (excluding capture).
6. Tagging UI lets a user correct a 50-object scene in <15 minutes.

---

## 12. Changelog

- **v0.1** — Initial plan drafted from scoping conversation. Covers architecture, 7-week schedule, technical deep dive on registration, detection+lifting, and threshold calibration.
