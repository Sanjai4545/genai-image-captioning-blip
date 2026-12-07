## Prototype Development for Image Captioning Using the BLIP Model and Gradio Framework

### AIM:
To design and deploy a prototype application for image captioning by utilizing the BLIP image-captioning model and integrating it with the Gradio UI framework for user interaction and evaluation.

### PROBLEM STATEMENT:
Develop an interactive image-captioning application that accepts an image as input, processes it using the pretrained BLIP model, and generates a meaningful textual description of the image. The application should provide a simple user interface using Gradio for easy interaction and evaluation.

### DESIGN STEPS:
#### STEP 1: Install and import the required libraries

Install the necessary Python packages such as transformers, torch, Pillow, and gradio. Import the BLIP processor and model from the Transformers library.

#### STEP 2: Load the pretrained BLIP model

Load the pretrained BLIP image-captioning model and its processor. The uploaded image is converted into the required format and passed to the BLIP model for caption generation.

#### STEP 3: Develop and launch the Gradio application

Create a Gradio interface with an image-upload component and a text output component. When the user uploads an image, the BLIP model generates a caption, which is displayed in the output box.

### PROGRAM:
```
!pip install -q gradio google-genai pillow
```
```
import os
from PIL import Image
import gradio as gr
from google import genai

```

```
api_key = "ur_api_key"

client = genai.Client(api_key=api_key)

```
```
def captioner(image):
    if image is None:
        return "Please upload an image."

    try:
        prompt = "Write a short, descriptive caption for this image."

        response = client.models.generate_content(
            model="gemini-3.6-flash",
            contents=[image, prompt]
        )


        return response.text

    except Exception as e:
        return f"Error: {str(e)}"

```

```
gr.close_all()

demo = gr.Interface(
    fn=captioner,
    inputs=gr.Image(
        label="Upload image",
        type="pil"
    ),
    outputs=gr.Textbox(
        label="Caption",
        lines=3
    ),
    title="Image Captioning with Gemini",
    description="Upload an image to generate a descriptive caption using Gemini 2.5 Flash.",
    flagging_mode="never"
)
```
```
demo.launch()
```

### OUTPUT:
<img width="1026" height="616" alt="image" src="https://github.com/user-attachments/assets/5bbf8e92-59f8-4e70-8cf7-ffbb919d4886" />



### RESULT:
The prototype image-captioning application was successfully developed using the BLIP pretrained model and Gradio framework. The application accepts an image through the Gradio interface and automatically generates a meaningful textual caption. Thus, the proposed system provides a simple and interactive solution for demonstrating AI-based image captioning.



