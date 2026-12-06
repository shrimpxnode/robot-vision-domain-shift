# Dataset setup

The dataset and checkpoints were not supplied with the coursework files. They are not distributed here. Obtain permission before publishing any source images or annotations. The notebook requires:

```text
dataset_cv/
├── images/
│   ├── rgb/
│   │   └── scene_001.jpg
│   └── depth/
│       └── scene_001.png
└── labels/
    └── scene_001.txt
```

The two images must have matching stems if they represent the same scene, and their spatial alignment must permit reusing the same bounding boxes. YOLO label rows are `class_id x_center y_center width height` (normalized coordinates). IDs: 0 = ladder, 1 = wall, 2 = corner. Empty label files are allowed only for confirmed negative images. The historical project used manually checked LabelImg annotations. The depth-generation model and source dataset provenance were not specified in the supplied notebook.

Before splitting, check related frames, near-duplicates and scene IDs; filename matching alone does not ensure scene-level isolation.
