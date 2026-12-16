# Semantic Segmentation with U-Net and SegNet

Two semantic segmentation models built with TensorFlow/Keras: a **U-Net with a ResNet34 backbone** for aerial drone scenes, and a **SegNet-style encoder-decoder** for pet images. Built as a B.Tech Computer Science & Engineering project at **IIIT Sonepat**.

> The two models were trained on **different datasets**, so their scores are not a head-to-head comparison.

## Results

| | U-Net (ResNet34) | SegNet-style |
| :--- | :--- | :--- |
| **Dataset** | Semantic Drone Dataset | Oxford-IIIT Pet |
| **Task** | Aerial scene segmentation | Pet / background / outline |
| **Classes** | 23 | 3 |
| **Training images** | 320 | 3,680 |
| **Validation images** | 80 | 3,669 |
| **Input size** | 128 × 128 | 256 × 256 |
| **Parameters** | 24.5M | 28.3M |
| **Training pixel accuracy** | 92.3% | 87.2% |
| **Validation pixel accuracy** | **79.8%** | **84.2%** |
| **Mean IoU** | Not measured | 0.54 |

The drone task is harder: it has 23 classes and far fewer training images.

## Models

### U-Net: [`u-net.ipynb`](u-net.ipynb)
- Encoder-decoder with skip connections, using a ResNet34 encoder pre-trained on ImageNet.
- Trained for 100 epochs with Adam and categorical cross-entropy on an 80/20 split.
- Two ways of handling the 6000 × 4000 drone photos:
  1. **Resizing** each full image to 128 × 128. The results above use this approach.
  2. **Patching** 100 images into 2,400 tiles of 1000 × 1000, each resized to 128 × 128. Validation accuracy was lower and less stable.

### SegNet-style: [`segnet.ipynb`](segnet.ipynb)
- Four encoder and four decoder stages with batch normalisation, trained from scratch.
- Uses standard `UpSampling2D` layers. The original SegNet reuses max-pooling indices instead.
- Trained with early stopping, learning-rate reduction and best-model checkpointing.

## Known limitations

- **U-Net overfitting:** training accuracy is about 12 points above validation accuracy.
- **U-Net metrics:** only pixel accuracy was measured, which can hide weak results on small classes.

## Next steps

- [ ] Train both models on the same dataset for a direct comparison
- [ ] Report mean IoU and per-class IoU for both models
- [ ] Add data augmentation and larger input sizes for the drone images

## Running the notebooks

```bash
git clone https://github.com/prashantdagar001/Vision-Architecture-Benchmarking.git
cd Vision-Architecture-Benchmarking
pip install tensorflow tensorflow-datasets segmentation-models opencv-python patchify scikit-learn pandas matplotlib seaborn tqdm pillow jupyter
jupyter notebook
```

- **`segnet.ipynb`** downloads the Oxford-IIIT Pet dataset automatically. A GPU is recommended.
- **`u-net.ipynb`** needs the [Semantic Drone Dataset](https://www.tugraz.at/index.php?id=22387) in `../data/semantic_drone_dataset/`. It was written for Python 3.8, and `segmentation-models` may need an older TensorFlow version.

Trained weights are not included in this repository.

## Tech stack

Python, TensorFlow, Keras, Segmentation Models, OpenCV, NumPy, Matplotlib

## References

- Ronneberger et al. (2015), *U-Net: Convolutional Networks for Biomedical Image Segmentation*
- Badrinarayanan et al. (2017), *SegNet: A Deep Convolutional Encoder-Decoder Architecture for Image Segmentation*

## Author

**Prashant Dagar** | [GitHub](https://github.com/prashantdagar001) | [LinkedIn](https://www.linkedin.com/in/prashant-dagar-ai-ml/)
