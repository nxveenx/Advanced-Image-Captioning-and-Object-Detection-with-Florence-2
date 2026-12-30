# Image Captioning and Object Detection with Florence-2

A notebook that runs Microsoft's Florence-2 vision model on sample images. One model handles four tasks, and each task is chosen by a short prompt.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nxveenx/Advanced-Image-Captioning-and-Object-Detection-with-Florence-2/blob/main/Florence2.ipynb)

| Task | Output |
|---|---|
| **Captioning** | One sentence that describes the image |
| **Detailed description** | A full paragraph about the image |
| **Object detection** | Boxes and labels for the objects found |
| **Guided detection** | A box around the object you name, such as "cycle" |

## Run it

Open the notebook in Colab, upload your own images as `img-1.jpg`, `img-2.jpg` and `img-3.jpg`, and run all the cells. It uses the `Florence-2-base` model and runs on a CPU.

**Tools:** Python, Hugging Face Transformers, PyTorch, Matplotlib

## License

MIT. See [LICENSE](LICENSE).
