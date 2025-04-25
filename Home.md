# TRA. Tool Manual
TRA. The tool allows the **import** & **export**, **visualization**, **validation** & **analysis** as well as the transformation of TRA and GRA files.
## Import
TRA and GRA files can be imported via drag and drop from the Explorer area. Individual files can be added to the corresponding fields of a Track-container. A Track-container is predefined as a combination of left and right path (L/R.TRA), the associated gradient (L/R.GRA) and a stationing axis (S.TRA). When loading a file, the remaining fields are filled in by auto-completion if possible. Alternatively, it is possible to import an entire folder, and the files contained in it are also combined in Track-containers using auto-completion.
![image](https://github.com/user-attachments/assets/85b05e1d-6675-4136-b8c5-ccf5efa576a0)
## Batch processing
TRA. Tool follows the concept of batch processing of the loaded files. Corresponding combinations allow different processing operations. As processing containers currently **Interpolation**, **Transformation** and **Transformation VA** are available. Executing a processing container applies to all previous Track-containers until the next occurrence of this type of processing container. This way multiple settings (for interpolation or transforms) can be applied to different subsets of Track-containers. Rearranging of containers is possible via drag&drop. 
![image](https://github.com/user-attachments/assets/3a48a00b-568b-4880-be81-2ee2f299e300)

