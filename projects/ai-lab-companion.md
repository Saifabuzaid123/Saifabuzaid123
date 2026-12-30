[← Back to my profile](../README.md)

# AI Lab Companion

**Computer vision for an electronics workbench** · Abu Dhabi University team capstone

A student can swap a resistor on the bench while the camera is still recording. If the software processes every image in order, it can report the value of a resistor that is no longer there. That made the age of a camera frame an important design consideration alongside model accuracy.

## My contribution

I built the Python vision service for our team's lab system. I prepared the image datasets, evaluated models, implemented the inference pipeline and exposed the results to the rest of the system through local Flask APIs.

## How a frame becomes a result

1. **Select a frame.** When the inference worker is ready, it takes the newest available frame. This lets the system skip outdated images when processing falls behind.
2. **Recognize components.** The detector locates components in the scene. For resistor recognition, a separate classifier distinguishes ten resistor values from cropped images. I batched inference to process multiple inputs together.
3. **Return the results.** Local Flask endpoints provide detections and classifications as JSON. I checked API responses, service health and exported model outputs during integration.

I also implemented optical LED monitoring and experimented with reading text on integrated circuits. I ran OCR in the background to keep it out of the main detection loop. IC text recognition remains experimental.

## Model evaluation

I reviewed **1,685 component images** and **851 resistor photos**, checked for duplicates and audited labels across training, validation and test splits. I compared YOLO, EfficientNet and MobileNet models across the detection and classification tasks, considering both recognition errors and CPU inference time.

| Task | Evaluation input | Metric | Result |
| --- | --- | --- | --- |
| Component detection | 327 test photos | Mean average precision at 0.50 IoU | 94.40% |
| Resistor classification | 474 test crops | Classification accuracy | 99.37% |

The detector must locate and identify components in a full image. The classifier receives a crop and predicts its value. The second score therefore measures performance on cropped inputs. It does not measure how often the complete camera system finds a resistor and reads its value correctly.

## What I would measure next

I would timestamp each frame at capture and again when its result reaches the interface. Comparing those intervals under different workloads would show how long a user waits for a current reading. I would also test resistor swaps end to end, counting missed detections as well as incorrect values.
