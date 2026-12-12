<!-- page 1 -->
Photogrammetry in Archaeological Applications

Introduction to Digital Photogrammetry for Cultural Heritage

This course module introduces the fundamental principles and practical applications of photogrammetry in archaeological research and cultural heritage documentation. Photogrammetry has become an essential tool for creating accurate 3D models of archaeological artifacts, features, and landscapes, enabling documentation, analysis, and visualization that support research, education, and preservation goals.

1 | Principles of Photogrammetry

Photogrammetry is the science of making measurements from photographs. The basic principle involves triangulation: by capturing multiple overlapping photographs of an object or scene from different positions, and knowing the camera parameters and the positions from which photos were taken, it is possible to reconstruct the 3D geometry of the subject.

Key concepts include:
- Image overlap: Photos must have sufficient overlap (typically 60-80% forward and 30-50% side overlap) to allow matching of common points across images.
- Camera calibration: Understanding internal parameters (focal length, principal point, lens distortion) and external parameters (position and orientation of the camera when each photo was taken).
- Feature matching: Identifying the same points (features) across multiple images to establish connections between them.
- Dense reconstruction: Computing a dense point cloud, mesh, and texture from the matched features.
- Georeferencing: Positioning the 3D model in a real-world coordinate system, often using GPS control points.

2 | Photogrammetry Workflow

The standard photogrammetry workflow for archaeological applications typically follows these steps:

Step 1: Image Acquisition
- Plan the photo shoot based on the subject size, shape, and desired detail level
- Use appropriate camera settings (high resolution, low ISO, optimal aperture)
- Ensure consistent lighting conditions; avoid harsh shadows and specular reflections
- Use scale bars or known measurements when metric accuracy is required
- Capture images from multiple angles, including top-down and oblique views
- For drone photogrammetry: plan flight paths with adequate overlap

Step 2: Image Processing
- Import photos into photogrammetry software (e.g., Agisoft Metashape, RealityCapture, COLMAP)
- Align images using automatic feature matching
- Optimize camera positions and remove poorly aligned images
- Build dense point cloud, selecting appropriate point density based on required detail
- Generate mesh (topology options: planar, smooth, sharp-creased)
- Apply texture from the source photographs
- Filter and clean the model (remove noise, holes, unwanted geometry)

Step 3: Quality Assurance and Output
- Verify model accuracy using scale bars or known measurements
- Export in appropriate formats (.obj, .fbx, .ply, .dae for visualization; .las/.e57 for geospatial)
- Create derivatives: orthomosaics, digital elevation models (DEMs), cross-sections, line drawings
- Document the workflow: camera settings, number of images, processing parameters, control points used

3 | Applications in Archaeology

Photogrammetry serves numerous research and documentation purposes in archaeology:

- Artifact documentation: High-resolution 3D models of ceramics, tools, weapons, and other portable finds
- Feature recording: 3D models of architectural features, walls, floors, and excavation contexts
- Landscape documentation: Large-scale models of excavation sites, topography, and landscape features
- Rock art and inscription documentation: 3D models of petroglyphs, pictographs, and inscribed stones
- Bioarchaeology: 3D models of bone fragments, teeth, and other small biological remains
- Heritage at risk: Documentation of threatened sites, structures, and artifacts before deterioration or destruction
- Museum displays and virtual exhibitions: Interactive 3D content for public engagement
- Reconstruction and restoration: Basis for virtual restoration of damaged or destroyed heritage
- Spatial analysis: Measurement of volumes, areas, angles, and deformation over time

4 | Accuracy and Considerations

Achieving archaeologically meaningful accuracy in photogrammetric models requires attention to several factors:

- Image quality: Resolution, focus, and lighting significantly affect point cloud density and accuracy
- Control points: Ground control points with known coordinates improve georeferencing accuracy
- Software parameters: Dense cloud depth, mesh resolution, and filtering options affect final model quality
- Post-processing: Manual cleanup and validation are often necessary to remove artifacts and ensure quality
- Purpose-specific accuracy: The required accuracy depends on the intended use (e.g., 1-2 mm for artifact study, 5-10 cm for landscape documentation, 20-50 cm for regional modeling)

5 | Software Tools

Common photogrammetry software used in archaeology includes:
- Agisoft Metashape Professional (formerly Photoscan) - widely used, comprehensive features
- RealityCapture - fast processing, good for large datasets
- COLMAP - open-source, scriptable, integrates with RTI pipelines
- MeshLab - mesh processing, cleaning, and editing
- CloudCompare - point cloud comparison and analysis
- Blender - 3D modeling and visualization with good rendering capabilities

6 | Best Practices for Archaeological Photogrammetry

- Always include a scale reference (scale bar, known object) when metric accuracy is needed
- Capture images under consistent lighting; use polarizing filters to reduce glare
- Take overlapping photos from multiple perspectives (at least 60% forward overlap, 30% side overlap)
- Photograph the subject from a grid pattern to ensure comprehensive coverage
- Record camera settings (make, model, focal length, aperture, ISO, shutter speed)
- Take reference photos of a color chart (X-Rite ColorChecker) for color accuracy
- Document the context: location, date, researcher, purpose of the documentation
- Keep original, unprocessed photos and project files for future re-processing as software improves
- Consider the principle of minimum necessary documentation: capture what is needed for the research question, not more

<!-- page 2 -->
... (continuation of references, case studies, and practical exercises)