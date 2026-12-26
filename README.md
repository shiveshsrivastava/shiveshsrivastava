# Hi, I'm Shivesh

I'm an M.S. student in Electrical and Computer Engineering at the University of Washington and a former Senior Software Engineer at Nokia. I build software and machine learning systems, from production backends to real-time computer vision. I'm interested in edge AI and backend software.

**I'm looking for Summer 2027 machine learning and software engineering internships.** You can reach me on [LinkedIn](https://www.linkedin.com/in/shivesh-srivastava).

## Projects

### [DRGNFlyEngine](https://github.com/shiveshsrivastava/DRGNFlyEngine): lane detection on Android

A native C++ engine that finds lane lines in the live camera feed and draws them over the preview. It runs a pretrained Ultra Fast Lane Detection v2 model on the phone's GPU through LiteRT. Camera frames pass from Java to C++ without being copied. I wrote the camera pipeline, preprocessing, GPU inference and lane decoding.

Built with C++, Android, JNI, LiteRT, OpenCL and OpenCV.

<img src="assets/drgnflyengine.gif" alt="DRGNFlyEngine drawing lane lines over a live camera preview" width="560">

*The phone is filming a monitor that is playing dashcam footage.*

### [WalkWithMe](https://github.com/shiveshsrivastava/WalkWithMe): walk-signal assistant for visually impaired pedestrians

An offline pipeline that detects when you reach a crosswalk, finds the pedestrian signal and reads it as walk, don't walk or countdown. In a daytime test at one crossing kept out of training, it found all 16 walk signals with no false "walk" calls. On recorded video, a Pixel 9 Pro XL averages 53 fps overall and 34 fps near the curb. The public datasets I trained on overlapped between their training and test splits, so I grouped 7,570 images into 2,592 unique photos and split them again. Solo course project and research prototype.

Built with Python, PyTorch, YOLO26n, MobileNetV3 and LiteRT.

<img src="https://raw.githubusercontent.com/shiveshsrivastava/WalkWithMe/main/demo/demo_preview.jpg" alt="WalkWithMe on four frames: sidewalk, don't walk, walk and countdown" width="560">

### [CurbHawk](https://github.com/shiveshsrivastava/CurbHawk): pedestrian crossing prediction

Predicts from dashcam video which pedestrians are about to step into the road. It tracks each person, removes the car's own motion and forecasts their path for the next second. The two models are under 7 MB together, and an Android version runs at about 28 to 30 FPS on a Pixel 9 Pro XL. Solo course project.

Built with Python, PyTorch, YOLO26n, ByteTrack and OpenCV.

<img src="https://raw.githubusercontent.com/shiveshsrivastava/CurbHawk/master/assets/jaad_straight.gif" alt="CurbHawk marking crossing pedestrians in red and those on the sidewalk in green" width="560">

### [NoteCabinet](https://github.com/shiveshsrivastava/NoteCabinet): private question answering over your notes

Answers questions about markdown notes with a 4B-parameter model running on a laptop, and cites the passage behind each answer. On 41 answerable test questions, search with reranking found every needed fact for 33 (80%), and 27 answers (66%) were graded correct by an LLM judge. Question answering works from the command line and an HTTP API. More features are in progress.

Built with Python, llama.cpp, SQLite, LangChain and FastAPI.

### [EDA_Agent](https://github.com/ndremferraz/EDA_Agent): LLM agent for circuit schematics (team project)

Turns a written request into a KiCad circuit schematic. The agent controls KiCad through an MCP server: it looks up parts, places and wires them, then runs an electrical rules check to catch mistakes. We tested two approaches, ReAct and plan-and-replan, on a set of 50 tasks. A web UI shows each tool call live next to a preview of the schematic. Made with [@ndremferraz](https://github.com/ndremferraz), who hosts the repo.

Built with Python, MCP and KiCad.

## Experience

- **Nokia, Senior Software Engineer** (intern from July 2021, full-time from June 2022, left in 2026): built and tested production Java backend features for a large distributed system, worked on performance with Kubernetes and Prometheus, and trained interns and new engineers.
- **Nature Conservation Foundation, Machine Learning Intern**: detected tigers and leopards in camera trap images with YOLO and SIFT at 94% accuracy, fine-tuning from pretrained weights.

## Education

- M.S. in Electrical and Computer Engineering, University of Washington, graduating June 2028
- M.E. in Computer Science and Engineering, Thapar University (TIET), 2022
- B.E. in Computer Science and Engineering, NIE, Visvesvaraya Technological University, 2020

## Skills

- **Languages:** Python, C++, Java, SQL
- **ML and CV:** PyTorch, OpenCV, scikit-learn, YOLO, LiteRT, RAG, LangChain, llama.cpp
- **Backend and infrastructure:** Kafka, FastAPI, Docker, Kubernetes, Jenkins, Prometheus, JUnit
- **Systems:** Android, JNI, OpenCL, Linux
