# Antonio le Brésilien · Parc de Bercy, Paris

**Jiurui GUO · Computer Graphics**  
I photographed one of Rachid Khimoune’s bronzes in [Les Enfants du Monde](https://www.rachidkhimoune.com/projects-6) and compared two photogrammetry workflows using the same 138 photographs from a Samsung Galaxy S24+.

[**Download the full submission**](https://github.com/Tims-ansu/bercy-antonio-3d/releases/download/v1.0.0/Jiurui_GUO.zip) · [Read the five-page report](Jiurui_GUO.pdf) · [View all downloads](https://github.com/Tims-ansu/bercy-antonio-3d/releases/tag/v1.0.0)

| Front | Back |
|:---:|:---:|
| ![Front view showing the patterned shirt and tambourine](previews/Front.jpg) | ![Back view showing the hollow shell and internal ribs](previews/Back.jpg) |

## Files

| Download | Contents |
|---|---|
| [Jiurui_GUO.zip](https://github.com/Tims-ansu/bercy-antonio-3d/releases/download/v1.0.0/Jiurui_GUO.zip) · 701 MB | 138 original photographs, PDF report, full Metashape and COLMAP models, camera positions and scale notes |
| [Antonio.glb](https://github.com/Tims-ansu/bercy-antonio-3d/releases/download/v1.0.0/Antonio.glb) · 22 MB | The cleaned Metashape model with 643,028 triangles and an embedded 4096 × 4096 texture. Open in a glTF viewer or import in Blender and select Material Preview. |
| [Metashape_project.zip](https://github.com/Tims-ansu/bercy-antonio-3d/releases/download/v1.0.0/Metashape_project.zip) · 289 MB | Editable project with 138 camera poses, 145,721 tie points, 138 depth maps and the textured mesh. Original photographs are in the full submission. |

To open the editable project, extract both ZIPs into the same folder. Keep `Antonio_Metashape.psx`, `Antonio_Metashape.files` and `Images` together. Open the PSX file in Agisoft Metashape Professional 2.3.2.

## Comparing the workflows

Download [Compare.html](https://github.com/Tims-ansu/bercy-antonio-3d/raw/refs/heads/main/Compare.html) and open it locally for an offline comparison with Chinese controls. Switch between the front, back, hair and shirt views or compare the textured results.

At 128,000 triangles, the Metashape reconstruction retained the raised circles and the figure on the tambourine more clearly. The COLMAP and Blender model has a smoother face and hair. The workflows used different depth resolutions and surface processing, so this comparison measures their combined effect. Both methods registered all 138 photographs.

## Scale and limitations

The cleaned model stands approximately **2.17 m** tall. The [Paris council document](https://belairsud.blogspirit.com/files/2022%20DAC%20679.pdf#page=1) gives a nominal height of 2.20 m for the series. I used that estimate to scale the COLMAP reconstruction and fitted a similarity transform to transfer the scale to Metashape. No physical measurement was available for independent validation. The feet include interpolated geometry.

[Scale calculation](Scale.txt) · [Paired camera centers](image_manifest.csv)

This noncommercial software evaluation used Agisoft Metashape Professional 2.3.2 (trial), COLMAP 4.2.1 and Blender 5.2.2. Sculpture by Rachid Khimoune. Photographs and reconstruction by Jiurui GUO.
