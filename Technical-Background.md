# Transform
For Transformations the external libraries https://github.com/dd-bim/egbt22trans and https://github.com/dd-bim/dbva are used and included in TRA.Tool. As only 2/3D-Coordinates can be transformed the remaining geometry parameters _length_, _heading_ and _radii_ have to be modified separately. Preserving a best-possible, valid overall geometry after transform, is one of the main functionalities of the TRA.Tool.
Scale and meridian convergence as additional output of the coordinate transforms are used for adapting the geometry parameters as follows:
### Scale
is applied:
- to the Length parameter as mean of Scale at elements start- & endpoint
- to r1 & r2 of a circle geometry as mean of Scale at elements start- & endpoint
- for Bloss & Klothoid r1 is multiplied by scale at element start and r2 is multiplied by scale at element end
### Meridian Convergence
before and after Transformation is subtracted as delta from original heading
```math
heading_{new} = heading - (γ_{EGBT22} - γ_{DBref}).
```
## Optimization
Using the previous described approach, still include deviations between geometry elements and systematic errors. ![SystematicErrors](https://github.com/dd-bim/TRA.Lib/blob/master/Documentation/images/SystematicDeviationsByHeading.png)
<img align="left" width="400" src="https://github.com/user-attachments/assets/fe65b3ad-f145-46c3-a7e9-3c3eedcbb97e" />
For better results the previous modified geometry parameters are optimized by a kind of _Helmert2D_ transform. This is enabled by default in the transform-container, but can be disabled separately for heading and length. First heading is fitted to align the current geometries end-point best with the successor elements start point by _∆T_. Second length parameter is scaled by the remaining deviation _∆L_. As this is done in two separate steps and the length parameter applied to the geometry changes the result again, this is done iterative (for most cases the default threshold 1E-04 is reached within the first iteration).
As result the deviations can be reduced significantly as shown in following image: ![Optimized](https://github.com/dd-bim/TRA.Lib/blob/master/Documentation/images/RecalculatedHeading.png)
# Deviation
Apart from the actual [transformation](Transform), it is important to be able to make a statement about the quality of the transformed geometry. By interpolating Points of the original geometry by using the [[How-To-Use#Interpolate]|Interpolation], these points are transformed along with the geometry. In the target coordinate system these points are projected to the new geometry and the remaining deviations can be used as quality indicator. Deviatons for each projected coordinate can be shown as arrow by enabling _Show Projections_ in the [[Plot-View]]. The mean deviation of each geometry element is shown in a new column to the data-table of the TRA-element.
# Export
the library allows export to .TRA/GRA and .csv. Scale as result of the transform can not be saved directly to TRA as there is no corresponding field in the file-standard, for different options are available when exporting to TRA :
- **Discard:** The scale is ignored, the length retains its original value. This leads to coordinate differences between the geometry elements. The condition _station value + L = subsequent element station_ value is satisfied.
- **Multiply:** The length is multiplied by scale. The station values of the elements are not adjusted. The condition _station value + L = subsequent element station value_ is **NOT** met.
- **Add KSprung:** The length is multiplied by the scale. To satisfy the condition _station value + L = subsequent element station value_, additional KSprung elements are added where necessary (this mostly results in a TRA-File having KSprung-elements between each geometry). Also a check for Removing KSprung-elements is done after transform, especially when transformig back to a previous coordinate-system this takes effect.

On a re-transform the added KSprung-elements are removed again as far as possible. Due to computational inaccuracies some of the added KSprung elements may exceed the [[Station-Mismatch-Tolerance]] by their length paramater and remain in the file.

Export to csv exports a list of all elements, properties and interpolation points.
# Tolerances 
## Station Mismatch Tolerance