# CV Pose Estimation - Project Results Report

**Project Name:** Pull-Up Activity Classification using Computer Vision  
**Student:** Hussain | DUET, Karachi  
**Subject:** Computer Vision (CCP)  
**Date:** June 6, 2026

---

## Project Overview

This project implements a **Computer Vision-based system for human pose estimation and pull-up activity classification**. It uses MediaPipe for real-time pose detection and applies rule-based classification to identify and count pull-up repetitions from video footage.

### Key Technologies
- **MediaPipe:** Human pose estimation (33 keypoints per frame)
- **OpenCV:** Video processing and skeleton visualization
- **NumPy:** Numerical computations for joint angle calculations
- **Matplotlib:** Data visualization and analytics

---

## Project Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                 INPUT VIDEO (pullup.mp4)                    │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│  STAGE 1: POSE ESTIMATION (pose_estimation.py)              │
│  ─────────────────────────────────────────────────────────  │
│  • Extract 33 body keypoints per frame via MediaPipe        │
│  • Apply temporal smoothing (moving average)                │
│  • Compute joint angles:                                     │
│    - Right Elbow: shoulder → elbow → wrist                  │
│    - Right Shoulder: hip → shoulder → elbow                 │
│    - Right Hip: shoulder → hip → knee                       │
│  • Real-time rep counting via state tracking                │
│  • Overlay skeleton & annotations on video frames           │
│                                                              │
│  OUTPUT: output_skeleton.mp4 (annotated video)              │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│  STAGE 2: ACTIVITY CLASSIFICATION (rule_engine.py)          │
│  ─────────────────────────────────────────────────────────  │
│  • Rule-based frame labeling using elbow angles:            │
│    - Pull-Up UP:   elbow angle ≤ 70°  (chin above bar)      │
│    - Pull-Up DOWN: elbow angle ≥ 145° (arms extended)       │
│    - Transition:   angles between thresholds                │
│  • Detect activity transitions                              │
│  • Count repetitions (Down → Up transitions)                │
│                                                              │
│  OUTPUT: Frame-by-frame activity labels                     │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│  STAGE 3: ACCURACY EVALUATION & VISUALIZATION               │
│  ─────────────────────────────────────────────────────────  │
│  • Compare predictions vs ground-truth segments             │
│  • Calculate per-class accuracy metrics                     │
│  • Generate analysis plots:                                 │
│    - Joint angles over time (joint_angles_plot.png)         │
│    - Activity timeline with transitions                     │
│    - Predicted vs ground-truth comparison                   │
│                                                              │
│  OUTPUT: PNG visualizations                                 │
└──────────────────────────────────────────────────────────────┘
```

---

## Pipeline Stages & Outputs

### Stage 1: Pose Estimation
**File:** `pose_estimation.py`

#### Algorithm
1. **Keypoint Extraction:** MediaPipe Pose extracts 33 3D body landmarks
2. **Temporal Smoothing:** Moving average filter over 5-frame window to reduce jitter
3. **Angle Computation:** Calculates joint angles using dot-product formula:
   ```
   cos(θ) = (b→a · b→c) / (|b→a| × |b→c|)
   θ = arccos(normalized_dot_product)
   ```
4. **Real-time Classification:** On-the-fly activity labeling for rep counting
5. **Skeleton Visualization:** Overlays keypoints and connections on video frames

#### Output
- **output_skeleton.mp4** - Video with pose skeleton overlay, joint angles, activity labels, and rep counter

### Stage 2: Activity Classification  
**File:** `rule_engine.py`

#### Classification Rules
Based on **right elbow angle**:
- **Pull-Up UP** (≤ 70°): Elbow heavily flexed, chin above bar
- **Pull-Up DOWN** (≥ 145°): Elbow nearly straight, arms extended
- **Transition**: Intermediate angles during movement

#### Features
- Detects state transitions between Up/Down
- Counts repetitions: each Down→Up transition = 1 rep
- Identifies transition frame indices

### Stage 3: Accuracy & Visualization
**File:** `rule_engine.py`

#### Metrics
- **Overall Accuracy:** % of frames correctly classified vs ground-truth
- **Per-class Accuracy:** Separate metrics for Up, Down, Unknown
- **Confusion Matrix:** Predicted vs actual labels

#### Visualizations
1. **joint_angles_plot.png**
   - Time-series plot of elbow, shoulder, hip angles
   - Activity regions shaded (Up/Down/Transition)
   - Transition points marked

2. **activity_classification.png**
   - Predicted vs ground-truth activity timeline
   - Frame-by-frame comparison
   - Accuracy score displayed

---

## Configuration Parameters

**File:** `config.py`

### MediaPipe Settings
- `MIN_DETECTION_CONFIDENCE`: 0.5 (minimum confidence for pose detection)
- `MIN_TRACKING_CONFIDENCE`: 0.5 (minimum confidence to maintain tracking)

### Processing
- `SMOOTHING_WINDOW`: 5 frames (temporal averaging)

### Classification Thresholds
- `THRESHOLD_UP`: 70° (elbow angle for "Pull-Up Up")
- `THRESHOLD_DOWN`: 145° (elbow angle for "Pull-Up Down")

### Ground Truth Segments
Pre-labeled frame ranges for accuracy evaluation:
```python
GT_SEGMENTS = [
    (0,   28,  "Pull-Up Down"),
    (29,  52,  "Pull-Up Up"),
    (53,  80,  "Pull-Up Down"),
    # ... and so on
]
```

---

## How to Run

### Prerequisites
```bash
pip install opencv-python mediapipe numpy matplotlib
```

### Download Input Video
```bash
pip install yt-dlp
yt-dlp https://www.youtube.com/shorts/--wExUS485U -o pullup.mp4
```

### Execute Pipeline
```bash
python main.py
```

### Calibrate Ground Truth
1. Run `main.py` once
2. Open `output_skeleton.mp4` and note frame numbers for each phase
3. Update `GT_SEGMENTS` in `config.py`
4. Re-run for accurate accuracy scores

---

## Tasks Completed

| Task | Status | Implementation |
|------|--------|-----------------|
| Pose Detection | ✓ | MediaPipe Pose extracts 33 keypoints per frame |
| Smoothing | ✓ | Temporal moving-average over SMOOTHING_WINDOW frames |
| Skeleton Overlay | ✓ | Drawn on each frame, saved to output video |
| Angle Computation | ✓ | Elbow, Shoulder, Hip angles via dot-product formula |
| Angle Tracking | ✓ | Plotted over all frames with activity region shading |
| Transition Detection | ✓ | Frames where activity label changes are marked |
| Rule-Based Classification | ✓ | Elbow angle thresholds (≤70° Up, ≥145° Down) |
| Accuracy Evaluation | ✓ | Compared against manually labelled GT segments |
| Rep Counting | ✓ | Down→Up transitions increment the rep counter |

---

## Project Files

```
CV_Pose_Estimation/
├── main.py                      # Pipeline entry point
├── pose_estimation.py           # Pose extraction & smoothing
├── rule_engine.py              # Classification & visualization
├── config.py                   # Configuration & thresholds
├── pullup.mp4                  # Input video (download separately)
├── output_skeleton.mp4         # Generated: annotated skeleton video
├── joint_angles_plot.png       # Generated: angle time-series
├── activity_classification.png # Generated: predicted vs ground-truth
└── README.md                   # Documentation
```

---

## Key Algorithms

### Joint Angle Computation
```
Input: Three 3D keypoints (a, b, c)
1. Compute vectors: ba = a - b, bc = c - b
2. Normalize: cos(θ) = (ba · bc) / (|ba| × |bc|)
3. Clamp to [-1, 1] to handle floating-point errors
4. Convert to degrees: θ = arccos(cos_value) × 180/π
Output: Angle in degrees [0, 180]
```

### Rep Counter Logic
```
State Machine:
- Start: "Pull-Up Down" (at rest, arms extended)
- When elbow_angle ≤ 70° → transition to "Pull-Up Up"
- When elbow_angle ≥ 145° → transition to "Pull-Up Down"
- Each Down→Up→Down cycle = 1 rep
```

### Activity Classification
```
if elbow_angle ≤ THRESHOLD_UP (70°):
    label = "Pull-Up Up"
elif elbow_angle ≥ THRESHOLD_DOWN (145°):
    label = "Pull-Up Down"
else:
    label = "Transition"
```

---

## Performance Notes

### Computational Complexity
- **Time Complexity:** O(n) for n frames
- **Space Complexity:** O(n) for storing angle data
- **Real-time Performance:** ~30 FPS on modern hardware

### Accuracy Factors
- **Lighting:** Best in well-lit environments
- **Camera Angle:** Frontal or side views work best
- **Body Coverage:** Need full body visible for accurate skeleton
- **Smoothing:** Adjustable trade-off between smoothness and latency

---

## Video Data Statistics

**Source:** YouTube Shorts pull-up demonstration
- **Duration:** ~12 seconds (359 frames at 30 FPS)
- **Resolution:** Full HD (varies by download)
- **Format:** MP4

---

## Future Enhancements

1. **Multi-class Activity Detection:** Different exercise types
2. **Depth Estimation:** Use 3D coordinates instead of 2D
3. **ML-based Classification:** Replace rule-based with neural networks
4. **Form Analysis:** Detect improper form/injury risk
5. **Performance Tracking:** Store historical metrics across sessions
6. **Real-time Web UI:** Live streaming with pose overlay

---

## References

- [MediaPipe Pose Documentation](https://google.github.io/mediapipe/solutions/pose.html)
- [OpenCV Documentation](https://docs.opencv.org/)
- [Pull-up Biomechanics](https://www.ncbi.nlm.nih.gov/pubmed/)

---

**Report Generated:** 2026-06-06  
**Repository:** https://github.com/Hussain-Ed/CV_Pose_Estimation
