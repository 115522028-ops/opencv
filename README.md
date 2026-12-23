## OpenCV: Open Source Computer Vision Library


### Resources

* Homepage: <https://opencv.org>
  * Courses: <https://opencv.org/courses>
* Docs: <https://docs.opencv.org/5.x/>
* Q&A forum: <https://forum.opencv.org>
  * previous forum (read only): <http://answers.opencv.org>
* Issue tracking: <https://github.com/opencv/opencv/issues>
* Additional OpenCV functionality: <https://github.com/opencv/opencv_contrib>
* Donate to OpenCV: <https://opencv.org/support/>


### Contributing

Please read the [contribution guidelines](https://github.com/opencv/opencv/wiki/How_to_contribute) before starting work on a pull request.

#### Summary of the guidelines:

* One pull request per issue;
* Choose the right base branch: all work goes to `5.x`; `4.x` no longer accepts new patches ([announcement](https://github.com/opencv/opencv/issues/31466));
* Include tests and documentation;
* Clean up "oops" commits before submitting;
* Follow the [coding style guide](https://github.com/opencv/opencv/wiki/Coding_Style_Guide).

### Additional Resources

* [Submit your OpenCV-based project](https://form.jotform.com/233105358823151) for inclusion in Community Friday on opencv.org
* [Subscribe to the OpenCV YouTube Channel](https://youtube.com/@opencvofficial) featuring OpenCV Live, an hour-long streaming show
* [Follow OpenCV on LinkedIn](https://linkedin.com/company/opencv/) for daily posts showing the state-of-the-art in computer vision & AI
* [Apply to be an OpenCV Volunteer](https://form.jotform.com/232745316792159) to help organize events and online campaigns as well as amplify them
* [Follow OpenCV on Mastodon](https://mastodon.social/@opencv) in the Fediverse
* [Follow OpenCV on X](https://x.com/opencvofficial)
* [OpenCV.ai](https://opencv.ai): Computer Vision and AI development services from the OpenCV team.

## Quick Start: Running a DNN Classification Sample

You can test a pre-trained image classification model (such as GoogLeNet) using the Python sample script in `samples/dnn/classification.py`.

1. **Navigate to the DNN samples directory and configure paths (Linux/macOS):**
   ```bash
   cd samples/dnn
   export OPENCV_DOWNLOAD_CACHE_DIR=/path/to/model_cache
   export OPENCV_SAMPLES_DATA_PATH=/path/to/opencv/samples/data
   ```
   *(On Windows PowerShell, use `$env:OPENCV_DOWNLOAD_CACHE_DIR="..."` and `$env:OPENCV_SAMPLES_DATA_PATH="..."` instead.)*

2. **Download a pre-trained model:**
   ```bash
   python download_models.py googlenet
   ```

3. **Run image classification:**
   ```bash
   python classification.py googlenet --input=path/to/image
   ```
   * Omit `--input` to capture frames directly from a connected camera.
   * Use `--model` if you want to specify a local model file path directly.
   * Optional flags `--backend` (`default`, `openvino`, `opencv`, `vkcom`, `cuda`) and `--target` (`cpu`, `opencl`, `opencl_fp16`, `ncs2_vpu`, `hddl_vpu`, `vulkan`, `cuda`, `cuda_fp16`) let you choose the inference engine and hardware target.
   * Press `q` or `Esc` to close the output window.
