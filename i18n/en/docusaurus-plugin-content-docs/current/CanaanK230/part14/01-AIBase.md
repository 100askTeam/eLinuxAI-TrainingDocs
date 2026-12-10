---
sidebar_position: 1
---
# AI demo development framework

To help users simplify the development of AI parts, CanMV officially built a dedicated AI visual development framework based on K230. The framework structure is shown in the following diagram:

![image-20250422185247779](../../../../../../docs/CanaanK230/part14/${images}/image-20250422185247779.png)

By default, the Camera outputs two images: one in YUV420SP (Sensor.YUV420SP) format, which is directly provided to the Display; and the other in RGBP888 (Sensor.RGBP888) format, which is used for processing by the AI part. AI is mainly responsible for the preprocessing, inference, and postprocessing processes of the task. After processing is completed, the results are plotted on the OSD image instance and sent to the Display for overlay display.

Users can inherit AIBase by writing task classes according to specific AI scenarios, and tasks can be divided into four categories: single model tasks, multimodel tasks, custom preprocessing tasks, and no preprocessing tasks. Different tasks require different code implementations, as shown in the following figure:

![image-20250422185446995](../../../../../../docs/CanaanK230/part14/${images}/image-20250422185446995.png)

Introduction to different mandates:

| Type of mission         | Description of the mission                                                     | Code explanation                                                     |
| ---------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Single model task       | The task has only one model, and only needs to focus on the preprocessing, inference, postprocessing process of the model, the preprocessing of such tasks using Ai2d implementation, may use one Ai2d instance, or may use multiple Ai2d instances, postprocessing based on scenario customization. | The custom task class is written with config_preprocess, postprocess, and other methods needed for the task, such as draw_result. If the task contains multiple Ai2d instances, preprocess must be rewritten to set the preprocessing stages in the order of preprocessing. |
| Customize preprocessing tasks | The task has only one model, and only needs to focus on the preprocessing, inference, and postprocessing process of the model. The preprocessing of such tasks does not use Ai2d implementation, can be customized using ulab.numpy, and postprocessing is customised based on the scenario. | Prepare custom task classes, focusing on the preprocess, postprocess, and other methods needed by the task, such as draw_result |
| No preprocessing tasks     | The task has only one model and does not require preprocessing, focusing only on the inference and postprocessing processes of the model. Such tasks are usually part of multimodel tasks, directly input inference to the output of the previous model, with postprocessing customised based on needs. | Prepare custom task classes, focusing on the run (the whole process of model inference, including preprocess, inference, all or some steps in postprocess), postprocess, and other methods needed for the task, such as draw_results |
| Multi-model mission       | The task includes several models, possibly in series or in other combinations. For each model essentially belonging to one of the first three models, the above model subtasks are finally unified through a complete task class. | Prepare multiple submodel task classes, with different submodel tasks referring to the first three task definitions. Different tasks focus on different approaches. Prepare multimodel task classes, which unify the submodel task classes together to realize the entire scenario. |

