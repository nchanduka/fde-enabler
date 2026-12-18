# Vision Analytics Demo on HPE Private Cloud AI

This project demonstrates a powerful, interactive application to analyse images, videos, and real-time video streams using a Vision Language Model (VLM). The application is built with Gradio, containerized with Docker, and designed for seamless deployment on **HPE Private Cloud AI (PCAI)** using a reusable Helm chart.

Users can analyse an image, video clip, or connect a live rtsp stream with a  deployed VLM with a custom prompt to extract structured information.

---

### Context on Customer and Use Case

This demo is ideal for customers looking to analyse images, video, or live streams to automate manual visual inspection.

### Solution Overview and Demo Video

![Solution Overview](images/SolutionOverview.png)

▶️ [Demo Video](https://storage.googleapis.com/ai-solution-engineering-videos/public/vision_analytics_pcai.mp4)

---

### Key Features
*   **VLM Configuration:** Configure the VLM's API endpoint and key directly within the Gradio UI, allowing for easy switching between different models or environments.
*   **Image Analysis Tab :** Upload an image and enter prompt to extract visual insights from image.
*   **Video Understanding Tab :** Upload an video and enter prompt to extract visual insights from image. Vision understanding is configure to select number of frame, framerate, and the amount of duration to analyse
*   **On-Demand Live RTSP Steam Analysis:** Capture a single frame from any live stream and send it to a Vision Language Model for analysis.
*   **Structured Data Extraction:** The VLM prompt in RSTP Stream Tab, its configurable to return structured data (e.g., vehicle type, colour, status), which the application parses into a clean JSON object.
*   **Data Export:** Download the parsed JSON data for any analysis with a single click.
*   **HPE PCAI Optimized:** Packaged as a Helm chart that integrates with PCAI's Istio gateway and "Tools & Frameworks" deployment model.

---

## Prerequisites

### 1. Model Deployment in HPE PCAI

This application requires a Vision Language Model to be deployed and running within the HPE Machine Learning Inference Software Tool.

```yaml
required_models:
  - number: 1
    role: large_language_model
    name: mistralai/Ministral-3-14B-Reasoning-2512
    source:
      provider: Hugging Face
      url: https://huggingface.co/mistralai/Ministral-3-14B-Reasoning-2512
```

### 2: Deploy via HPE Private Cloud AI (Manual)

1.  Log in to your **HPE Private Cloud AI** console.
2.  Navigate to **Tools & Frameworks** from the side menu.
3.  Click **Import Framework**.

    *   **Step 1: Framework Details**
        *   **Framework Name:** `vision-analytics-chart`
        *   **Description:** `An interactive UI to analyse frames from MJPEG streams with a Vision Language Model.`
        *   Optionally, upload a logo.
        *   Click **Next**.

    *   **Step 2: Upload Package**
        *   Upload the `vision-analytics-0.1.6.tgz` file.
        *   Choose a **Namespace** to deploy into - **vision-analytics**.
        *   Click **Next**.

    *   **Step 3: Review & Deploy**
        *   The UI will display the contents of the `values.yaml` file.
        *   **IMPORTANT:** You must configure the ingress endpoint. Locate the `ezua.virtualService.endpoint` key and update its value to match your PCAI environment's domain. For example:
          `endpoint: "vision-app.${DOMAIN_NAME}"` To something like this:  `endpoint: "vision.my-namespace.ingress.pcai-cluster.hpecolo.net"`
        *   Review other values if needed (e.g., `replicaCount`, `resources`).
        *   Click **Deploy**.

---

## Using the Application

1.  Once the deployment is complete, navigate to **Imported Frameworks > Data Science** in PCAI to find and launch the application.
2.  The application will open in a new tab.

### Initial Configuration

Before you can analyse frames, you must configure the VLM endpoint:

1.  Click on the sub-section **Settings**.
2.  Select the **API Base URL** fromthe drop down, it will lsit the URLs of all running models.
3.  Get the **API Key** from **GenAI >> Model Endpoints >> Click on Model Name >> Generate API Token**, copy it here.
4.  Click **Apply Configuration**. A status message will confirm if the connection was successful.

### Analyse an Image

1.  Select the **Image Understanding** tab.
2.  Upload an image file, and  configure the prompt to specify what you want the vision language model to do
    * default prompt: `Describe this image in detail. Include key objects, colours, text, and notable actions.`
    * The best prompt to use for this [image](assets/wildfire2.png) is: `Describe the scene in the photo.`
5.  When the model completes its analysis, it will send its response to the **LLM Response** field

### Analyse an video

1.  Select the **Video Understanding** tab.
2.  Upload a video file, and  configure the prompt to specify what you want the vision language model to do
    * default prompt: `Did a car run a redlight in this video?`
    * The best prompt to use for [video](assets/fmv_clip.mp4) is: `Describe the vehicles in this video.`
3.  (Optional) Set **num_frames**, **fps** and **max_duration**. The app samples the video with ffmpeg to these settings before sending it, so they work with vLLM servers that reject per-request `media_io_kwargs` (recent releases such as vLLM 0.31, unless started with `--trust-request-mm-kwargs`). The model server may still sample fewer frames under its own limits.
5.  When the model completes its analysis, it will send its response to the **LLM Response** field

### Analyzing a Stream

1.  Select the **RTSP Stream** tab.
2.  Enter an MJPEG stream URL and click **Start Stream**.
3.  Once the video is playing, you can click **Analyse Current Frame**.
4.  The application will capture the latest frame, send it to the VLM, and display the raw text output and the parsed JSON object below.
5.  Click **Save Parsed JSON** to download the results.



