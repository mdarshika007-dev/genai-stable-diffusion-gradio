## Prototype Development for Image Generation Using the Stable Diffusion Model and Gradio Framework

### AIM:
To design and deploy a prototype application for image generation utilizing the Stable Diffusion model, integrated with the Gradio UI framework for interactive user engagement and evaluation.

### PROBLEM STATEMENT:

To develop an AI-based application that generates images automatically from user-provided text prompts using the Stable Diffusion model. The application should provide a simple and interactive interface using Gradio, allowing users to enter prompts and view the generated images.

### DESIGN STEPS:

#### STEP 1:Import the required Python libraries such as Gradio, Requests, PIL, and Base64. Load the Hugging Face API key and configure the API URL.

#### STEP 2:Create a Python function to accept a text prompt from the user. Send the prompt to the Stable Diffusion API and receive the generated image in Base64 format. Decode the image and convert it into a displayable format using PIL.

#### STEP 3:Create an interactive Gradio interface with a text input box, Submit button, and image output component. Launch the application to generate images based on user prompts.

### PROGRAM:
```
import os
import requests
import gradio as gr
import io
from PIL import Image
from dotenv import load_dotenv

print("All libraries imported successfully!")
```
```
load_dotenv()

HF_API_KEY = os.getenv("HF_API_KEY")

if not HF_API_KEY:
    raise ValueError("API key not found. Check your .env file.")

print("Hugging Face API key loaded successfully!")
```
```
API_URL = "http://jupyter-api-proxy.internal.dlai/rev-proxy/huggingface/tti"

headers = {
    "Authorization": "Bearer " + HF_API_KEY,
    "Content-Type": "application/json"
}

print("Stable Diffusion API configured successfully!")
```
```
print("API URL:", API_URL)
print("API key loaded:", bool(HF_API_KEY))
print("Authorization header:", headers["Authorization"][:10] + "********")
```
```
import base64
import io
import time
import json
import requests
import gradio as gr
from PIL import Image

# Image generation function

def generate_image(prompt):

    if not prompt.strip():
        raise gr.Error("Please enter a prompt.")

    for attempt in range(3):

        response = requests.post(
            API_URL,
            headers=headers,
            json={"inputs": prompt},
            timeout=180
        )

        print("Attempt:", attempt + 1)
        print("Status:", response.status_code)

        # Retry temporary server errors
        if response.status_code >= 500:
            if attempt < 2:
                time.sleep(3)
                continue

            raise gr.Error("Server error. Please try again later.")

        if response.status_code != 200:
            raise gr.Error(response.text[:500])

        # Read response
        content_type = response.headers.get("content-type", "")

        if "image/" in content_type:
            image_bytes = response.content

        else:
            response_text = response.content.decode("utf-8").strip()

            try:
                data = json.loads(response_text)
            except ValueError:
                data = response_text

            if isinstance(data, dict):

                if "error" in data:
                    raise gr.Error(str(data["error"]))

                image_data = data.get(
                    "generated_image",
                    data.get("image")
                )

                if not image_data:
                    raise gr.Error("Image data not found.")

            elif isinstance(data, str):
                image_data = data

            else:
                raise gr.Error("Invalid API response.")

            # Remove Base64 prefix
            if image_data.startswith("data:"):
                image_data = image_data.split(",", 1)[1]

            # Decode Base64 image
            image_bytes = base64.b64decode(image_data)

        # Convert bytes into image
        try:
            image = Image.open(
                io.BytesIO(image_bytes)
            ).convert("RGB")

            return image

        except Exception as e:
            raise gr.Error("Image conversion failed: " + str(e))

    raise gr.Error("Image generation failed.")


print("Image generation function created successfully!")
```
```
prompt = "A beautiful pink butterfly in 3D, with sparkling wings in a magical garden"

result = generate_image(prompt)

display(result)
```

### OUTPUT:
<img width="1351" height="142" alt="Screenshot 2026-12-02 154325" src="https://github.com/user-attachments/assets/03b4cb67-ef32-4a41-991e-9c98845f3982" />

<img width="685" height="655" alt="Screenshot 2026-12-02 154315" src="https://github.com/user-attachments/assets/0bbfd267-ed98-4428-931b-3dd3b69264d6" />

<img width="1375" height="852" alt="Screenshot 2026-12-02 154105" src="https://github.com/user-attachments/assets/5637e6cf-43cb-4e6b-9fa5-23caed696950" />

<img width="507" height="106" alt="Screenshot 2026-12-02 154526" src="https://github.com/user-attachments/assets/fc176aad-ce4b-4ae7-8bd9-69d4c86e423c" />

### RESULT:
Thus, the prototype application for AI image generation using the Stable Diffusion model and Gradio framework was successfully designed and deployed. The application accepts text prompts from users and generates corresponding images through the API, providing an interactive user experience.
