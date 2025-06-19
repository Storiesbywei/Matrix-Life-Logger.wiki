# FAQ

**Q:** Build fails with “No such module RealityKit”.  
**A:** Ensure visionOS SDK installed (Xcode 15.2 → Preferences → Platforms).

**Q:** Simulator can’t find “Apple Vision Pro”.  
**A:** Use destination `"Apple Vision Pro 4K"` as shown in Quick-Start.  [oai_citation:14‡README.md](file-service://file-5bi22hStt6DvQ2Z3UchmPs)

**Q:** App stutters in immersive mode.  
**A:** Reduce `particleCount` in Settings or enable LOD; see Performance page.

**Q:** How do I import Wei’s old Life Logger DB?  
**A:** Place the SQLite file in `~/Documents/MatrixLifeLogger/Import/` and use **Settings → Import Data**. See Data Import page.

**Q:** Where is my data stored?  
**A:** `~/Library/Containers/com.yourorg.MatrixLifeLogger/Data/` encrypted SwiftData store.
