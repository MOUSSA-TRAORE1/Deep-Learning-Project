Urban Road Scene Segmentation on CamVid
This project compares compact U-Net and SegNet models on semantic segmentation. Each model takes a street image and predicts a class for every pixel, such as road, sky, building, car or pedestrian.

Open the completed Google Colab notebook to see the saved training logs, evaluation table and predicted masks.
Run the experiment
1. Download [camvid_segmentation.ipynb](./camvid_segmentation.ipynb) from this repository and open it in Google Colab using File → Upload notebook.
2. Select Runtime → Run all. The notebook downloads CamVid and trains both models on CPU for five epochs. Each training epoch prints its loss and validation mIoU.
3. Scroll to Held-out test results for the mIoU table and the side-by-side predictions. Checkpoints, learning curves and the comparison image are saved in the notebook runtime’s outputs/ folder.
Dataset and method
We used the CamVid files supplied with SegNet Tutorial and preserved the original splits of 367 training, 101 validation and 233 test frames.

Both models were trained from scratch at 256 × 192 pixels with Adam, a learning rate of 0.001 and a batch size of 4. U-Net uses skip connections to pass encoder features to the decoder. SegNet uses saved max-pooling indices during unpooling. Both predict 11 classes. Pixels marked void are excluded from the training loss and evaluation.
Recorded results
We selected each checkpoint by its validation mIoU and evaluated the selected checkpoints on the held-out test split. IoU measures overlap between predicted and reference regions for a class. mIoU averages those class scores.
Metric	U-Net	SegNet
Best validation mIoU	17.36%	16.98%
Test mIoU	17.82%	17.35%
Test sky IoU	81.54%	76.52%
Test building IoU	48.66%	48.43%
Test road IoU	65.85%	65.93%


U-Net led by 0.47 percentage points on test mIoU in this run. Both models captured the broad road and sky regions, while classes such as poles and cars had near-zero IoU. See the completed Colab notebook for the full per-class table and the example comparing the test image, ground truth and both model predictions.
