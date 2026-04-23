# 3D Scene Change Detection Tool — iOS/iPad LiDAR Plan

**Version:** 0.1 (standalone plan for iPhone/iPad LiDAR capture path)
**Owner:** Solo developer
**Scope:** v0 — single-room inspection / scene verification, iOS capture only

This plan is independent — it does not require reading the RealSense plan. The processing pipeline is common to both paths, but everything here is written to stand alone.

---

## 1. Executive Summary

A tool that uses an iPhone Pro or iPad Pro with LiDAR to scan a scene across two sessions and produces a report identifying which objects were **removed**, **moved**, **rotated**, **added**, or **unchanged**. Hybrid tagging: an open-vocabulary detector proposes objects, the user confirms and names them in a simple UI.

**The iOS-specific bet:** we don't build a native Swift capture app for v0. We ingest from an existing high-quality iOS scanning app (3D Scanner App by Laan Labs, Advanced Mode) and do all processing in Python on a laptop. This skips the Swift/ARKit learning curve and gets scanning working on day one. Native Swift capture becomes a v1 upgrade, not v0 work.

---

## 2. Scope Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Primary use case | Inspection / scene verification | Drives auditable per-object reporting |
| Capture device | iPhone 12/13/14/15/16 Pro, or iPad Pro 2020+ | LiDAR is the differentiator |
| Capture app (v0) | 3D Scanner App (Laan Labs), Advanced Mode | Only free app with raw depth + RGB + pose export |
| Native Swift app | Deferred to v1 | Weeks of Swift learning vs. 1 week writing an ingester |
| Tagging | Hybrid — auto-detect, user corrects/names | No training data; user teaches vocabulary per scene |
| Scale | Single room | Multi-room adds ≈ all other complexity combined |
| Registration strategy | Mandatory fiducial markers + ICP refinement | Handheld capture makes pure-geometry registration unreliable |
| Deployment | Single-user desktop tool | No auth, no cloud, no multi-tenancy |

---

## 3. Device Requirements

**Supported devices (must have LiDAR):**
- iPhone 12 Pro / Pro Max
- iPhone 13 Pro / Pro Max
- iPhone 14 Pro / Pro Max
- iPhone 15 Pro / Pro Max
- iPhone 16 Pro / Pro Max
- iPad Pro (2020) and newer

**Not supported** (no LiDAR): standard iPhones, iPhone "Plus" non-Pro, iPad Air, iPad mini, iPad (base).

iPad Pro is the recommended device — larger screen for in-field review, same LiDAR sensor as the Pro iPhones, and easier to mount on a small tripod for controlled scans.

**Optional but strongly recommended:** a small phone/tablet tripod with a clamp (~$20). Handheld capture is convenient but noisier than tripod-mounted; for critical inspections, mount it.

---

## 4. v0 Scope: Keep vs. Cut

**Keep:**
- iOS capture via 3D Scanner App Advanced Mode (raw depth + RGB keyframes + ARKit poses)
- Python ingest adapter producing a standard session bundle
- Open3D-based registration (global FPFH + RANSAC + ICP refinement) with mandatory ArUco markers
- Off-the-shelf detection (Grounding DINO + SAM2, zero training required)
- 2D-mask-to-3D-OBB lifting
- Hybrid tagging UI in Streamlit
- Cross-session object matching via DINOv2 embeddings + position
- Change classification: unchanged / moved / rotated / removed / added
- Voxel-occupancy-aware removal (kills phantom removals from incomplete scan coverage)
- HTML report with embedded Three.js side-by-side viewer

**Cut (explicitly deferred to v1+):**
- Native Swift capture app with ARWorldMap re-localization
- RoomPlan integration (too high-level for object-level change detection)
- Multi-user / cloud / authentication
- PDF export
- Fine-tuned detector
- Polished React UI
- Multi-room support
- On-device processing (all processing happens on the laptop)

---

## 5. Architecture

Six stages, all Python on a laptop, orchestrated via CLI:

1. **iOS capture** — User scans with 3D Scanner App Advanced Mode on iPhone/iPad Pro. App saves raw data bundle. User transfers bundle to laptop via AirDrop / iCloud Drive / USB.
2. **Ingest** — Python adapter reads the bundle, normalizes into a standard session folder: point cloud, per-keyframe RGB + depth + camera pose, intrinsics, metadata.
3. **Registration** — Detect ArUco markers in both sessions' keyframes, solve cross-session transform via Kabsch on 3D marker corners, refine with point-to-plane ICP. Validation gates abort on low fitness.
4. **Auto-detect + tag** — Grounding DINO on keyframes → SAM2 masks → 3D OBBs via PCA on lifted depth points → cluster across keyframes into persistent object instances → user confirms/renames in Streamlit. Session 1's confirmed output = canonical **object library**.
5. **Cross-session matching + change classification** — Detect in session 2, match to library via DINOv2 cosine similarity + position sanity. Per matched pair, compute translation + symmetry-aware rotation delta. Voxel-occupancy check distinguishes "truly removed" from "not scanned in session 2."
6. **Report** — HTML with embedded Three.js side-by-side viewer, color-coded change list, before/after thumbnails.

---

## 6. Tech Stack

| Layer | Choice |
|---|---|
| Language | Python 3.11+ on laptop |
| iOS capture | 3D Scanner App by Laan Labs (free, App Store), Advanced Mode |
| File transfer | AirDrop, iCloud Drive, or USB — all produce the same bundle |
| Ingest | Custom Python adapter (read JSON metadata + binary depth/RGB) |
| 3D processing | `open3d` |
| Fiducial detection | `opencv-python` (ArUco) |
| Detection | `transformers` (Grounding DINO, SAM2) |
| Embeddings | DINOv2 via `transformers` |
| Tagging UI | `streamlit` |
| Storage (v0) | Local filesystem + SQLite |
| Report viewer | Static HTML + Three.js (CDN) |

---

## 7. Phased Plan (8 weeks full-time; 2× for evenings-and-weekends)

One week longer than the RealSense path because handheld registration needs more testing and the ingest adapter is net-new work.

### Week 1 — Hardware + scan protocol + baseline
- Supported device confirmed, 3D Scanner App installed
- ArUco markers printed, laminated, mounted
- Scan protocol written and practiced (see §10)
- **Noise floor measured on iOS hardware** — 5 identical scans of a static scene, drift of known objects' centroids and OBB orientations recorded. iOS numbers are worse than RealSense (~10-30 mm, ~3-5°); calibrate against your own device, don't trust literature.

### Week 2 — Ingest adapter + session storage
- 3D Scanner App Advanced Mode export format reverse-engineered
- Python adapter produces standard session bundle: `pointcloud.ply`, `keyframes/{i}_rgb.png`, `keyframes/{i}_depth.png`, `keyframes/{i}_pose.json`, `intrinsics.json`, `metadata.json`
- SQLite index of sessions + a minimal CLI (`list`, `show`, `delete`)

### Week 3 — Registration (the hard week)
- ArUco marker detection in keyframes, 3D corner lookup via depth
- Kabsch / Umeyama rigid transform from ≥3 matched markers
- Point-to-plane ICP refinement after marker-based initial alignment
- Validation gates on fitness + RMSE
- **Tested on deliberately awkward scans** — user walked in from a different angle, one wall looked different, etc. This is where the tool earns its trust.

### Week 4 — Auto-detection + 3D lifting
- Grounding DINO + SAM2 integrated via HuggingFace
- 2D mask → 3D OBB via PCA on depth-lifted points (see §11.3)
- MAD-based depth outlier rejection
- Depth-validity check flags transparent / reflective objects as low-confidence
- Keyframe-level detections clustered into persistent object instances

### Week 5 — Tagging UI + canonical library
- Streamlit app: list auto-detected objects, per-object RGB crop + 3D viewer, buttons to confirm / rename / delete / add-missed
- Orientation-agnostic flag for cylindrical/spherical objects
- Per-scene prompt vocabulary stored (10-25 class terms)
- Session 1 output promoted to canonical object library for that scene

### Week 6 — Cross-session matching + change classification
- DINOv2 embedding on masked RGB crops
- Match session 2 detections to library by cosine similarity (>0.85) + position sanity (<1m)
- Translation delta + symmetry-aware rotation delta
- Per-object thresholds: unchanged / possibly-changed / definitely-changed
- Voxel-occupancy gate for removal classification

### Week 7 — Report generation
- Static HTML report with embedded Three.js viewer (two scenes side-by-side, synchronized camera)
- Color-coded change list: green unchanged, yellow possibly-changed, orange moved/rotated, red removed, blue added
- Per-object before/after RGB thumbnails
- Manual threshold overrides surfaced per object

### Week 8 — Buffer
- For the thing you underestimated. On iOS specifically, the most common culprits are: drift accumulation over long scans, thermal throttling during long sessions, and ingest edge cases when the app's export format shifts across versions.

---

## 8. Week 1 Concrete Checklist

1. Confirm you have a supported device (see §3). If not, stop here and get one — this plan doesn't work on a non-Pro iPhone.
2. Install **3D Scanner App** (Laan Labs) from the App Store. Free.
3. In the app, go to settings → enable **Advanced Mode** (sometimes called LiDAR Advanced). This is the mode that exports raw data; the default modes only export processed meshes.
4. Set up laptop Python env:
   ```
   pip install open3d opencv-python transformers torch
   pip install streamlit scikit-learn numpy scipy pillow
   ```
5. Print 4× ArUco 5×5 markers at ~15 cm physical size (use `cv2.aruco.drawMarker` or any online generator). Laminate them. Mount two on walls, two on floor-level permanent fixtures. **These are mandatory, not optional, on the iOS path** — handheld capture without fiducials will not give reliable registration.
6. Do 5 identical scans of a small test scene (your desk). Follow the scan protocol in §10. Move nothing between scans.
7. Write a throwaway script that ingests two of those scans, runs registration, and computes position + OBB rotation drift for one known object. The 95th-percentile of those numbers is your iOS noise floor. **Write it down; every threshold in the tool depends on it.**

---

## 9. Scan Protocol (iOS-specific)

Handheld LiDAR scanning is noisier than tripod RealSense. The protocol matters more. Use it every time, even for quick scans.

**Before scanning:**
- Phone/iPad battery >50% (thermal throttling kicks in under load and degrades depth)
- Room lighting reasonably uniform (shadows and direct sunlight confuse ARKit tracking)
- All 4 ArUco markers visible from the start position
- Phone mounted on tripod clamp for critical scans; handheld OK for informal

**During scanning:**
- Walk, don't stride. ~1 step per 2 seconds.
- Keep the device roughly horizontal, not tilted more than 30°.
- Cover each object of interest from **3+ viewpoints** — front, side, top if possible.
- Re-visit the origin area at least once (loop closure helps ARKit's tracking).
- Total scan duration: 45-90 seconds for a typical room. Longer scans drift more.

**After scanning:**
- Review in-app: look for obvious tracking glitches or missing regions.
- Re-scan if any ArUco marker wasn't captured with good depth.
- Export via Advanced Mode → "All Data" (includes depth frames + RGB + poses + point cloud).
- Transfer to laptop. File should be ~100-500 MB depending on duration.

**Scan QA checks (automated, run at ingest time):**
- At least 3 ArUco markers detected with valid depth in both sessions
- At least 15 keyframes covering the scene
- Mean pose delta between consecutive keyframes <0.3 m (catches "user teleported" glitches)
- Point cloud has >100k points after voxel downsampling at 2cm

If any QA check fails, the tool refuses to ingest and tells the user what to re-scan.

---

## 10. Technical Deep Dive

### 10.1 Ingesting 3D Scanner App Advanced Mode exports

The Advanced Mode export is a folder containing:
- `frames/` — per-keyframe JPEG (RGB) + PNG or TIFF (depth, 16-bit, millimeters)
- `frames.json` — array of per-keyframe metadata: timestamp, pose (4×4 matrix, ARKit world coordinates), intrinsics
- `mesh.obj` or `pointcloud.ply` — fused geometry
- `info.json` — session metadata (device model, OS version, scan duration)

The ingest adapter:

```python
import json
import numpy as np
import open3d as o3d
from pathlib import Path
from PIL import Image

def ingest_scanner_app(source_dir: Path, session_dir: Path):
    """Convert 3D Scanner App Advanced Mode export to our standard session bundle."""
    session_dir.mkdir(parents=True, exist_ok=True)
    (session_dir / "keyframes").mkdir(exist_ok=True)

    with open(source_dir / "frames.json") as f:
        frames_meta = json.load(f)

    for i, meta in enumerate(frames_meta):
        rgb = Image.open(source_dir / "frames" / meta["rgb_file"])
        depth_raw = np.array(Image.open(source_dir / "frames" / meta["depth_file"]))
        depth_m = depth_raw.astype(np.float32) / 1000.0  # mm -> m

        rgb.save(session_dir / "keyframes" / f"{i:04d}_rgb.png")
        np.save(session_dir / "keyframes" / f"{i:04d}_depth.npy", depth_m)

        pose = np.array(meta["camera_pose"]).reshape(4, 4)
        with open(session_dir / "keyframes" / f"{i:04d}_pose.json", "w") as f:
            json.dump({"pose": pose.tolist(), "intrinsics": meta["intrinsics"]}, f)

    # Copy fused point cloud
    pcd = o3d.io.read_point_cloud(str(source_dir / "pointcloud.ply"))
    o3d.io.write_point_cloud(str(session_dir / "pointcloud.ply"), pcd)

    with open(source_dir / "info.json") as f:
        info = json.load(f)
    with open(session_dir / "metadata.json", "w") as f:
        json.dump({"source": "scanner_app", "device": info.get("device"), "n_keyframes": len(frames_meta)}, f)
```

**Warnings:**
- The app's export format shifts occasionally between major versions. Pin the app version per scene, and version-stamp your ingester.
- ARKit poses use a right-handed coordinate system with Y up. Open3D defaults differ. Convert once at ingest, not everywhere downstream.
- Depth values of 0 mean "invalid / too far / too close." Treat 0 as a mask, not a real distance.

### 10.2 Registration (marker-mandatory, iOS-specific)

On iOS with handheld capture, direct ICP from identity **will** fail. The session-2 camera starts somewhere completely different from session 1. Pure-geometry global registration (FPFH + RANSAC) works sometimes but is fragile on symmetric/featureless scenes, which describes most real rooms. Fiducial markers are the correct first-line approach, not a fallback.

```python
import cv2
import numpy as np
import open3d as o3d

aruco_dict = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_5X5_50)
detector = cv2.aruco.ArucoDetector(aruco_dict)

def detect_markers_3d(rgb, depth, intrinsics, pose):
    """Returns dict: marker_id -> (4, 3) array of 3D corner positions in world frame."""
    corners_2d, ids, _ = detector.detectMarkers(rgb)
    if ids is None:
        return {}
    fx, fy, cx, cy = intrinsics
    markers_3d = {}
    for marker_corners, marker_id in zip(corners_2d, ids.flatten()):
        pts_3d = []
        for u, v in marker_corners[0]:
            u, v = int(round(u)), int(round(v))
            if v < 0 or v >= depth.shape[0] or u < 0 or u >= depth.shape[1]:
                break
            z = depth[v, u]
            if z < 0.1 or z > 5.0:
                break
            x = (u - cx) * z / fx
            y = (v - cy) * z / fy
            pt_world = (pose @ np.array([x, y, z, 1.0]))[:3]
            pts_3d.append(pt_world)
        if len(pts_3d) == 4:
            markers_3d[int(marker_id)] = np.array(pts_3d)
    return markers_3d

def register_via_markers(session1_markers, session2_markers):
    """Umeyama / Kabsch: solve R, t such that s1_corners ≈ R @ s2_corners + t."""
    common = set(session1_markers.keys()) & set(session2_markers.keys())
    if len(common) < 3:
        return None, f"insufficient_markers: {len(common)}"
    pts1 = np.concatenate([session1_markers[mid] for mid in common])
    pts2 = np.concatenate([session2_markers[mid] for mid in common])
    c1, c2 = pts1.mean(axis=0), pts2.mean(axis=0)
    H = (pts2 - c2).T @ (pts1 - c1)
    U, _, Vt = np.linalg.svd(H)
    d = np.sign(np.linalg.det(Vt.T @ U.T))
    R = Vt.T @ np.diag([1, 1, d]) @ U.T
    t = c1 - R @ c2
    T = np.eye(4); T[:3, :3] = R; T[:3, 3] = t
    return T, "ok"

def refine_with_icp(source_pcd, target_pcd, initial_T, voxel_size=0.03):
    """ICP refinement after marker-based init. Larger voxel for iOS (noisier depth)."""
    src = source_pcd.voxel_down_sample(voxel_size)
    tgt = target_pcd.voxel_down_sample(voxel_size)
    for c in (src, tgt):
        c.estimate_normals(o3d.geometry.KDTreeSearchParamHybrid(radius=voxel_size*2, max_nn=30))
    result = o3d.pipelines.registration.registration_icp(
        src, tgt, voxel_size*2, initial_T,
        o3d.pipelines.registration.TransformationEstimationPointToPlane())
    if result.fitness > 0.5 and result.inlier_rmse < voxel_size*2:
        return result.transformation, result.fitness
    return initial_T, result.fitness  # fall back to marker-only if ICP diverged
```

**Validation:**
- Require ≥3 markers matched across sessions, and the three must not be collinear (check via cross-product of two edge vectors).
- Marker-based transform's residual error: after applying T to session-2 marker corners, they should match session-1 corners within ~2cm. If residual is >5cm, one of the markers is misdetected or moved between sessions — abort with a clear error.
- ICP refinement should improve fitness. If it drops, reject the refinement and use marker-only transform.

**Failure modes unique to iOS:**
- **ARKit tracking drift over long scans** — poses become inconsistent late in the scan. Mitigation: scan in <90s chunks; prefer keyframes from earlier in each scan.
- **Device thermal throttling** — sustained scanning throttles the Neural Engine, degrading depth quality. Warm device before critical scans is counterintuitive but real.
- **Marker not visible in any keyframe** — user scanned past the marker too quickly. Scan QA at ingest should fail loudly.

### 10.3 Detection + 3D Lifting

Same as the general pipeline: Grounding DINO → SAM2 → PCA on depth-lifted points. The iOS specifics:

- iPhone LiDAR depth is 256×192 native, upscaled to match RGB resolution in the app's export. That means spatial resolution of the depth is lower than RGB — a mask that covers 100×100 RGB pixels may only have ~10×10 independent depth samples. Need at least **100 valid depth samples** in the mask to accept the detection (up from 50 on RealSense).
- Depth noise is higher. MAD-based outlier rejection with a tighter factor (2× rather than 3×) is safer.
- PCA OBB principal axes are noisier → symmetry-aware rotation delta (§10.5) matters even more.

```python
import numpy as np
from sklearn.decomposition import PCA

def mask_to_obb_ios(mask, depth, intrinsics, pose, min_points=100):
    ys, xs = np.where(mask)
    zs = depth[ys, xs]
    valid = (zs > 0.1) & (zs < 5.0)
    xs, ys, zs = xs[valid], ys[valid], zs[valid]
    if len(zs) < min_points:
        return None

    med = np.median(zs)
    mad = np.median(np.abs(zs - med))
    keep = np.abs(zs - med) < 2 * 1.4826 * mad  # tighter than RealSense
    xs, ys, zs = xs[keep], ys[keep], zs[keep]
    if len(zs) < min_points:
        return None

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
    # Reject degenerate OBBs (common on noisy iOS depth)
    if extents.min() < 0.02:  # 2cm
        return None
    return {"centroid": centroid, "R": R, "extents": extents, "n_points": int(len(pts_world))}
```

**Transparency / reflectivity:** same rule — if <40% of mask pixels have valid depth, flag the object as depth-unreliable and exclude from rotation diff (but still track for presence/removal).

### 10.4 Threshold Calibration (iOS-specific numbers)

Same procedure as the general pipeline — scan the same static scene 5 times, compute per-object deltas across all 10 pairs, 95th-percentile = noise floor, thresholds at 1.5× and 3× the floor. But the baseline numbers are different on iOS.

**Typical iOS iPhone/iPad Pro LiDAR noise floors (after ArUco-based registration):**

| Class | Translation | Rotation |
|---|---|---|
| Large rigid (monitor, equipment rack) | 10-15 mm | 2-3° |
| Medium (laptop, mug, book) | 15-25 mm | 3-5° |
| Small (pen, phone, cable end) | 25-50 mm | 8-15° |
| Thin / non-rigid | n/a | n/a — exclude |

Numbers are roughly 3× worse than RealSense. This is the real cost of the iOS path, and it cannot be engineered away — it is a sensor characteristic. If your inspection use case needs <10mm detection on medium objects, the iOS path will not meet that bar and you should use RealSense instead.

**Symmetry-aware rotation delta** (same code as general pipeline):

```python
from itertools import permutations, product

def rotation_delta_deg(R1, R2):
    R_delta = R2 @ R1.T
    cos_angle = (np.trace(R_delta) - 1) / 2
    return float(np.degrees(np.arccos(np.clip(cos_angle, -1, 1))))

def symmetric_rotation_delta(R1, R2):
    best = 180.0
    for perm in permutations(range(3)):
        for signs in product([1, -1], repeat=3):
            R2_sym = R2[list(perm)] * np.array(signs)[:, None]
            if np.linalg.det(R2_sym) < 0:
                continue
            best = min(best, rotation_delta_deg(R1, R2_sym))
    return best
```

### 10.5 Voxel-Occupancy Removal Classification

Critical on the iOS path — handheld scans have much more variable coverage than tripod scans, so "no match in session 2" is a weak signal for "removed." Without this gate, users will see phantom-removal reports constantly and lose trust in week one.

Build a 5cm voxel grid per session. For each voxel:
- **Observed-occupied**: points landed here
- **Observed-free**: a camera ray from some keyframe passed through this voxel to reach a farther surface
- **Unobserved**: neither

For each session-1 object without a session-2 match, inspect voxels inside its OBB in session 2:

| Pattern | Classification |
|---|---|
| All observed-free | Confirmed removed |
| Mix of observed-free + observed-occupied | Replaced by something else |
| Any unobserved | Unknown — exclude from report |

Open3D has a `VoxelGrid` primitive and ray-casting helpers that get you 80% there; the remaining 20% is wiring the logic to your keyframe poses.

---

## 11. Risk Register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| User doesn't have a Pro-series device | Setup blocker | Critical | Confirm device compatibility as step 1, day 1 |
| Scan protocol ignored → noisy scans | High | High | Protocol + automated QA checks at ingest |
| ARKit tracking drift over long scans | High | Med | Limit scan duration; prefer early keyframes |
| Markers not in keyframes | Med | Critical | Scan QA aborts ingest with clear message |
| 3D Scanner App export format shifts | Med | High | Version-pin app per scene; version-stamp ingester |
| Thermal throttling mid-scan | Med | Med | Warn user if scan >90s; let device cool between scans |
| Noise floor skipped → phantom positives | Very High if skipped | Critical | Week 1 calibration is a gate, not optional |
| Transparent/reflective surfaces break lifting | High | Med | Depth-validity threshold, flag low-confidence |
| Handheld registration fails on featureless scene | High | Critical | Markers are mandatory; don't design around this |
| Voxel-occupancy step skipped → phantom removals | Very High if skipped | Critical | Non-negotiable for iOS path |
| Scope creep to native Swift app | High | Very High | Written deferral; resist until v0 is proven |
| "My iPhone can do it all on-device" temptation | High | High | No. Process on laptop. On-device is v2+. |

---

## 12. v1+ Upgrades (Explicitly Deferred)

Worth listing so they don't quietly creep into v0:

- **Native Swift capture app** with ARKit + ARWorldMap re-localization — would give cross-session frame alignment for free without markers. ~4-6 weeks of Swift work for a Python dev.
- **RoomPlan integration** — gives a parametric room model (walls, doors, furniture-as-boxes); useful for room context but not object-level change detection.
- **On-device processing** via CoreML-converted models — feasible for Grounding DINO and SAM2 but a big optimization project.
- **Polycam / Scaniverse ingest adapters** — extend beyond 3D Scanner App. Each adapter ~1 week.
- **iCloud sync** for scans — useful when inspectors are in the field and processors are at a desk.
- **Multi-room support** — requires loop closure and possibly SLAM-grade trajectory, defer until real demand.

---

## 13. Success Criteria for v0

1. Two scans of an unchanged scene report **zero** definite changes (noise-floor calibration works).
2. Moving a known object by 5cm or rotating by 30° is correctly detected and classified. (Thresholds are higher than RealSense — this is the cost of the iOS path.)
3. Removing an object from a fully-scanned region is classified as "removed," not "unknown."
4. Incomplete session-2 coverage does NOT produce phantom removals.
5. Scan QA fails loudly when ArUco markers aren't captured.
6. End-to-end processing for a single-room pair: <15 minutes on a laptop (iOS path is slower due to more keyframes and more registration checks).
7. Tagging UI lets a user correct a 50-object scene in <15 minutes.

---

## 14. Changelog

- **v0.1** — Initial standalone iOS/iPad LiDAR plan. Ingests from 3D Scanner App Advanced Mode; mandatory ArUco fiducial registration; 8-week solo-dev schedule; native Swift app deferred to v1.
