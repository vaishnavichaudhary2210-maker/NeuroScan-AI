What I learned building this Project

- A trained model is saved as a file (model.h5). The app only loads it, it does not train again.
- Large model files should not be pushed to GitHub. I hosted model.h5 in GitHub Releases and download it when the app starts.
- requirements.txt tells the server which libraries to install. If a library is missing there, the app crashes on deployment even if it works on my laptop.
- File paths that work on my computer may break on the server. The assets folder image failed once because of a wrong path.
- The uploaded image must be resized to 224x224 and normalized the same way as training, otherwise predictions become wrong.
