## Research-Thesis-TADS-Net
# Online Leaf Disease Detection by Creating Lightweight Texture-Aware Dual-Stream (TADS) CNN with Attention Mechanism.

Leaf spot diseases can have serious impacts on both yield and quality of onions.
Effective and rapid automatic plant disease detection is therefore highly desirable.
Deep learning has proven to be highly effective in detecting plant diseases. How
ever, standard convolutional neural networks often utilise non- explicit models for
extracting features and may thus fail to recognise slight morphological changes. In
addition, more complex network designs are not well suited to areas with limited
computational resources. This paper introduces a novel, computationally economi
cal texture-aware attention based model (referred to as TADS-Net), for the detection
of onion leaf diseases. It comprises two streams; a light-weight RGB feature extrac
tion stream and a texture stream which utilises user defined Sobel edge detection
filters. By placing focus on luminance gradients, edges and textural irregularities,
the structural stream adds a domain specific prior to the standard RGB feature
extraction. Alongside this, an attention module refines the combined feature space
and selectively assigns greater importance to more relevant features.
A bespoke dataset, containing 4,874 images of onion leaves, was labelled for four
different diseases; Alternaria, Fusarium, Stemphylium leaf spot and ‘healthy’. Re
sults show that the optimal TADS-Net model obtained an accuracy, precision, recall
and F1 score of 87.57%, 87.58%, 87.57% and 87.49% respectively, surpassing that
of MobileNetV2, MobileNetV3, EfficientNetB0, ShuffleNetV2 and ResNet50. Fur
ther, the squeeze and excitation variant of TADS-Net had a low computational cost
(65.99 MFLOPs) and parameter count ( 2.83 million) and so represented an 83.17%
decrease in complexity relative to DenseNet121. Moreover, it was shown that use of
user defined Sobel filters can provide added value relative to standard Sobel filters.
Despite obtaining greater accuracy than TADS-Net, DenseNet121 does not provide
the optimal balance between model performance and efficiency and so TADS-Net
presents a good compromise.
This work demonstrates that effectively combining a domain specific prior with
attention assisted bi-modal feature learning can successfully enable effective, eco
nomical plant disease detection. The introduced methodology is a valuable stepping
stone towards enabling economical, on-site, plant health surveillance and for imple
menting precision agriculture.

