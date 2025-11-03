<h2>TensorFlow-FlexUNet-Image-Segmentation-Pothole (2025/11/03)</h2>
<!--
Toshiyuki Arai<br>
Software Laboratory antillia.com<br>
 -->
This is the first experiment of Image Segmentation for <b>Pothole Singleclass</b> based on 
our <a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet</a>
 (<b>TensorFlow Flexible UNet Image Segmentation Model for Multiclass</b>)
, and a 512x512 pixels dataset 
<a href="https://drive.google.com/file/d/1CLiip7mNc_WZi1YB2KhG_mmuF0XL4vkD/view?usp=sharing">
<b>Augmented-Pothole-ImageMask-Dataset.zip (3GB)</b></a>
which was derived by us from 
<a href="https://www.kaggle.com/datasets/rangerfan/pothole-600/data">
<b>Pothole-600</b>
</a>
<br><br>
<b>Data Augmentation Strategy</b><br>
To address the limited size of <b>Pothole-600</b>, which contains 600 images and labels respectively in total,
we used our offline augmentation tools <a href="https://github.com/sarah-antillia/Image-Distortion-Tool"> 
Image-Distortion-Tool</a>
and
<a href="https://github.com/sarah-antillia/Barrel-Image-Distortion-Tool">Barrel-Image-Distortion-Tool</a> 
 to augment the original dataset.
<br><br>
<hr>
<b>Actual Image Segmentation for Images of 512x512 pixels</b><br>
As shown below, the inferred masks predicted by our segmentation model trained on the 
Augmented dataset appear similar to the ground truth masks.<br>
<br>
<table>
<tr>
<th>Input: image</th>
<th>Mask (ground_truth)</th>
<th>Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test/images/3.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test/masks/3.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test_output/3.png" width="320" height="auto"></td>
</tr>
</tr>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test/images/52.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test/masks/52.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test_output/52.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test/images/173.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test/masks/173.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test_output/173.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>
1 Dataset Citation
</h3>
The dataset used here was obtained from 
<br><br>
<a href="https://www.kaggle.com/datasets/rangerfan/pothole-600/data">
<b>Pothole-600</b>
</a>
<br>
<br>
<b>About Dataset</b><br>
This dataset was collected using a ZED stereo camera. The road disparity images were estimated using PT-SRP [1]; the disparity transformation algorithm was first introduced in [2], and an advanced version was presented later on in [3].
<br>
<br>
If you use our dataset for research purposes, please also consider citing the following works:
<br>
[1] Fan, R., Ai, X. and Dahnoun, N., 2018. Road surface 3D reconstruction based on dense subpixel disparity map estimation. IEEE Transactions on Image Processing, 27(6), pp.3025-3035.
<br>
[2] Fan, R., Ozgunalp, U., Hosking, B., Liu, M. and Pitas, I., 2019. Pothole detection based on disparity transformation and road surface modeling. IEEE Transactions on Image Processing, 29, pp.897-908.
<br>
[3] Fan, R. and Liu, M., 2019. Road damage detection based on unsupervised disparity map segmentation. IEEE Transactions on Intelligent Transportation Systems.

<br>
<br>
<b>LICENSE</b><br>
<a href="https://opensource.org/license/mit">MIT</a>
<br>
<br>

<h3>
2 Pothole ImageMask Dataset
</h3>
 If you would like to train this Pothole Segmentation model by yourself,
 please download <a href="https://drive.google.com/file/d/1CLiip7mNc_WZi1YB2KhG_mmuF0XL4vkD/view?usp=sharing">
 <b>Augmented-Pothole-ImageMask-Dataset.zip (3GB)</b></a>
on the google drive, expand the downloaded, and put it under dataset folder to be:
<pre>
./dataset
└─Pothole
    ├─test
    │  ├─images
    │  └─masks
    ├─train
    │  ├─images
    │  └─masks
    └─valid
        ├─images
        └─masks
</pre>
<b>Pothole Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/Pothole/Pothole_Statistics.png" width="512" height="auto"><br>
<br>
As shown above, the number of images of train and valid datasets is large enough to use for a training set of our segmentation model.
<br><br>
<b>Train_images_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/Pothole/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_masks_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/Pothole/asset/train_masks_sample.png" width="1024" height="auto">
<br>
<br>
<h3>
3 Train TensorFlowUNet Model
</h3>
 We trained Pothole TensorFlowFlexUNet Model by using the following
<a href="./projects/TensorFlowFlexUNet/Pothole/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/Pothole and, and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
, which simply runs the following command.<br>
<pre>
>python ../../../src/TensorFlowFlexUNetTrainer.py ./train_eval_infer.config
</pre>
<hr>

<b>Model parameters</b><br>
Defined a small <b>base_filters = 16</b> and large <b>base_kernels = (9,9)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet.py</a> 
and a large num_layers (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
image_width    = 512
image_height   = 512
image_channels = 3

num_classes    = 2

base_filters   = 16
base_kernels   = (9,9)
num_layers     = 8
dropout_rate   = 0.05
dilation       = (1,1)

</pre>

<b>Learning rate</b><br>
Defined a very small learning rate.  
<pre>
[model]
learning_rate  = 0.00007
</pre>

<b>Online augmentation</b><br>
Disabled our online augmentation.  
<pre>
[model]
model         = "TensorFlowFlexUNet"
generator     = False
</pre>

<b>Loss and metrics functions</b><br>
Specified "categorical_crossentropy" and <a href="./src/dice_coef_multiclass.py">"dice_coef_multiclass"</a>.<br>
You may specify other loss and metrics function names.<br>
<pre>
[model]
loss           = "categorical_crossentropy"
metrics        = ["dice_coef_multiclass"]
</pre>
<b>Learning rate reducer callback</b><br>
Enabled learing_rate_reducer callback, and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.5
reducer_patience   = 4
</pre>

<b>Early stopping callback</b><br>
Enabled early stopping callback with patience parameter.
<pre>
[train]
patience      = 10
</pre>

<b>RGB Color map</b><br>
rgb color map dict for Pothole 1+1 classes.
<pre>
[mask]
mask_datatype    = "categorized"
mask_file_format = ".png"
;                    Pothole:white
rgb_map = {(0,0,0):0,(255,255,255):1,}
</pre>

<b>Epoch change inference callback</b><br>
Enabled <a href="./src/EpochChangeInferencer.py">epoch_change_infer callback (EpochChangeInferencer.py)</a></b>.<br>
<pre>
[train]
epoch_change_infer       = True
epoch_change_infer_dir   =  "./epoch_change_infer"
num_infer_images         = 6
</pre>

By using this callback, on every epoch_change, the inference procedure can be called
 for 6 images in <b>mini_test</b> folder. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> <br> 

<b>Epoch_change_inference output at starting (epoch 1,2,3)</b><br>
<img src="./projects/TensorFlowFlexUNet/Pothole/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at middlepoint (epoch 23,24,25)</b><br>
<img src="./projects/TensorFlowFlexUNet/Pothole/asset/epoch_change_infer_at_middlepoint.png" width="1024" height="auto"><br>
<br>

<b>Epoch_change_inference output at ending (epoch 48,49,50)</b><br>
<img src="./projects/TensorFlowFlexUNet/Pothole/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>
<br>


In this experiment, the training process was terminated at epoch 50.<br><br>
<img src="./projects/TensorFlowFlexUNet/Pothole/asset/train_console_output_at_epoch50.png" width="720" height="auto"><br>
<br>

<a href="./projects/TensorFlowFlexUNet/Pothole/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Pothole/eval/train_metrics.png" width="520" height="auto"><br>

<br>
<a href="./projects/TensorFlowFlexUNet/Pothole/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Pothole/eval/train_losses.png" width="520" height="auto"><br>

<br>

<h3>
4 Evaluation
</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/Pothole</b> folder,<br>
and run the following bat file to evaluate TensorFlowUNet model for Pothole.<br>
<pre>
./2.evaluate.bat
</pre>
This bat file simply runs the following command.
<pre>
python ../../../src/TensorFlowFlexUNetEvaluator.py ./train_eval_infer.config
</pre>

Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/Pothole/asset/evaluate_console_output_at_epoch50.png" width="720" height="auto">
<br><br>Image-Segmentation-Pothole

<a href="./projects/TensorFlowFlexUNet/Pothole/evaluation.csv">evaluation.csv</a><br>

The loss (categorical_crossentropy) to this Pothole/test was low, and dice_coef_multiclass high as shown below.
<br>
<pre>
categorical_crossentropy,0.0091
dice_coef_multiclass,0.9951
</pre>
<br>
<h3>
5 Inference
</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/Pothole</b> folder<br>
,and run the following bat file to infer segmentation regions for images by the Trained-TensorFlowFlexUNet model for Pothole.<br>
<pre>
./3.infer.bat
</pre>
This simply runs the following command.
<pre>
python ../../../src/TensorFlowFlexUNetInferencer.py ./train_eval_infer.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Pothole/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/Pothole/asset/mini_test_masks.png" width="1024" height="auto"><br>

<hr>
<b>Inferred test masks</b><br>
 
<img src="./projects/TensorFlowFlexUNet/Pothole/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks for Images of 512x512 pixels </b><br>

<table>
<tr>

<th>Image</th>
<th>Mask (ground_truth)</th>
<th>Inferred-mask</th>
</tr>

<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test/images/15.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test/masks/15.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test_output/15.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test/images/57.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test/masks/57.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test_output/57.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test/images/92.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test/masks/92.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test_output/92.png" width="320" height="auto"></td>
</tr>


<tr>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test/images/130.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test/masks/130.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test_output/130.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test/images/338.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test/masks/338.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test_output/338.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test/images/367.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test/masks/367.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Pothole/mini_test_output/367.png" width="320" height="auto"></td>
</tr>


</table>
<hr>
<br>

<h3>
References
</h3>
<b>1. We Learn Better Road Pothole Detection:<br>
from Attention Aggregation to Adversarial Domain Adaptation</b><br>
Rui Fan1, Hengli Wang, Mohammud J. Bocus, and Ming Liu<br>
<a href="https://arxiv.org/pdf/2008.06840">https://arxiv.org/pdf/2008.06840</a>
<br>
<br>
<b>2. Deep transformer networks for precise pothole segmentation tasks</b><br>
Iason Katsamenis, Athanasios Sakelliou, Nikolaos Bakalos, Eftychios Protopapadakis, Christos Klaridopoulos,<br>
Nikolaos Frangakis, Matthaios Bimpas, Dimitris Kalogeras<br>
<a href="https://dl.acm.org/doi/fullHtml/10.1145/3594806.3596560">https://dl.acm.org/doi/fullHtml/10.1145/3594806.3596560</a>
<br>
<br>
<b>3. TensorFlow-FlexUNet-Image-Segmentation-Model</b><br>
Toshiyuki Arai antillia.com <br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model
</a>
<br>
<br>

