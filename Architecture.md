# Architecture

MatrixLifeLogger/
├── App/                       # App life-cycle & immersion
├── Models/                    # SwiftData entities (e.g. JournalEntry)
├── Views/                     # 2-D windows, 3-D volumes, immersive spaces
├── Spatial/                   # RealityKit entities & systems
├── Services/                  # Data, visualization & mapping services
└── DataImporter/              # SQLite + legacy converters

### Key Modules
| Module | Purpose |
|--------|---------|
| **JournalEntry** | Mood, activity, location & SIMD3 spatial coords |
| **TimelineRiverSystem** | Generates flowing particle river |
| **GestureInteractionSystem** | Tap / drag / pinch mapping |
| **LocationGalaxySystem** | (Planned) star-map of visited places |
| **DataService** | Loads SwiftData, injects sample or imported data |

### Technology Stack
| Layer | Tech |
|-------|------|
| UI | SwiftUI + RealityKit |
| Persistence | SwiftData (+ SQLite) |
| Spatial | ARKit anchors, RealityKit entities |
| Optional Sync | CloudKit (future) |